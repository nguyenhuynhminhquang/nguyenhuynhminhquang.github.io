---
title : "Bật chế độ edge (CloudFront và WAF)"
date : 2024-01-01
weight : 3
chapter : false
pre : " <b> 5.3.3 </b> "
---

Bây giờ bạn đặt CloudFront và AWS WAF phía trước máy chủ web, để các IP bị khóa bị chặn trước khi chúng tới được EC2.

1. Triển khai lại với các flag edge:

```bash
cdk deploy --all \
  -c admin_cidr=<YOUR_IP>/32 \
  -c alert_email=<YOUR_EMAIL> \
  -c enable_edge=true \
  -c static_ip=true \
  -c chat_model=<OPENAI_MODEL>
```

{{% notice warning %}}
Từ giờ trở đi, **mọi** lần `cdk deploy` đều phải lặp lại đủ các flag này. Nếu bỏ `-c enable_edge=true -c static_ip=true`, CDK sẽ chuyển stack về chế độ trực tiếp: xóa CloudFront distribution và giải phóng Elastic IP.
{{% /notice %}}

Lần triển khai này thêm:

+ Một **AWS WAF web ACL** và **IP set** ở `us-east-1` (AWS yêu cầu với CloudFront).
+ Một **CloudFront distribution** có origin là **Elastic IP** của máy.
+ Hàm Lambda **WafSync** và một rule **EventBridge** chạy hàm này mỗi phút.
+ Một rule security group chỉ cho phép lưu lượng vào từ CloudFront managed prefix list.

{{% notice note %}}
Việc tạo CloudFront distribution thường mất 5–15 phút. Hãy chờ đến khi trạng thái là *Enabled* và *Last modified* hiển thị ngày thay vì *Deploying*.
{{% /notice %}}

2. Sao chép URL CloudFront (`https://dxxxxxxxxxxxx.cloudfront.net`) từ Outputs của stack và mở trên trình duyệt. Bạn sẽ thấy website mẫu.

![CloudFront distribution](/images/5-Workshop/5.3-Deploy-infrastructure/cloudfront-distribution.png)

#### Kiểm tra cấu hình WAF

1. Mở **AWS WAF console** và chuyển ô chọn Region sang **Global (CloudFront)**.
2. Chọn web ACL của LogSentinel và kiểm tra:
   + **Associated AWS resources** có liệt kê CloudFront distribution.
   + **Rules** có 5 rule: một rule chặn IP set của LogSentinel, hai rule giới hạn tốc độ (trang đăng nhập: 100 request / 5 phút / IP; mọi đường dẫn: 2.000 request / 5 phút / IP), và hai rule group do AWS quản lý (*Amazon IP reputation list* và *Known bad inputs*). Nếu bạn triển khai với `-c console_cidrs=...`, sẽ có thêm rule thứ sáu chỉ cho các dải đó mở Console.
3. Mở **IP sets**. IP set của LogSentinel hiện đang trống.

![Các rule WAF](/images/5-Workshop/5.3-Deploy-infrastructure/waf-rules.png)

![Rule EventBridge cho WafSync](/images/5-Workshop/5.3-Deploy-infrastructure/eventbridge-rule.png)

#### Kiểm tra không gọi thẳng được vào origin

Thử truy cập máy mà không đi qua CloudFront:

```bash
curl -m 10 -I http://<ELASTIC_IP>/
```

Request phải bị hết thời gian chờ (bị security group chặn). Kể cả từ một địa chỉ được phép, request không có header bí mật của CloudFront cũng bị Nginx từ chối. Nhờ vậy, mọi request đều phải đi qua WAF.

{{% notice tip %}}
Nhờ có Elastic IP, bạn có thể tắt máy vào ban đêm và bật lại vào buổi sáng. Các dịch vụ hoạt động trở lại sau 1–2 phút, dữ liệu và khóa 2FA được giữ nguyên, và CloudFront kết nối lại trong khoảng 10 giây.
{{% /notice %}}

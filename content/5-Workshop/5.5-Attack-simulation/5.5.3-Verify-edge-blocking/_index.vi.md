---
title : "Kiểm chứng chặn ở biên với AWS WAF"
date : 2024-01-01
weight : 3
chapter : false
pre : " <b> 5.5.3 </b> "
---

Ứng dụng web đã trả 403 cho kẻ tấn công, nhưng request vẫn tới được EC2. Lớp cuối cùng đưa việc chặn ra biên mạng, để lưu lượng của kẻ tấn công không bao giờ tới được máy chủ.

#### 1. Quan sát WafSync chạy

1. Mở **Amazon EventBridge console → Rules** (`ap-southeast-1`). Rule của WafSync có lịch `rate(1 minute)`.
2. Mở **CloudWatch → Log groups → `/aws/lambda/<WafSyncFunctionName>`** và xem log stream mới nhất. Mỗi lần chạy, WafSync đọc các IP bị khóa từ DynamoDB và cập nhật WAF IP set.

#### 2. Kiểm tra WAF IP set

1. Mở **AWS WAF console**, Region **Global (CloudFront)**, **→ IP sets**.
2. Chọn IP set của LogSentinel. Trong khoảng một phút sau khi tấn công, IP set chứa IP của kẻ tấn công dưới dạng `<ip>/32`.

![WAF IP set](/images/5-Workshop/5.5-Attack-simulation/waf-ipset.png)

Hoặc dùng AWS CLI (tài nguyên WAF có scope CloudFront luôn được quản lý ở `us-east-1`):

```bash
aws wafv2 list-ip-sets --scope CLOUDFRONT --region us-east-1
aws wafv2 get-ip-set --scope CLOUDFRONT --region us-east-1 \
  --name <IP_SET_NAME> --id <IP_SET_ID> --query "IPSet.Addresses"
```

#### 3. Xác nhận việc chặn diễn ra tại CloudFront

Từ máy tấn công:

```bash
curl -s -I https://<CLOUDFRONT_DOMAIN>/ | head -n 5
```

Phản hồi giờ là **403** và do CloudFront/WAF tạo ra (tìm header `x-cache: Error from cloudfront`) chứ không phải do ứng dụng web.

Trong **AWS WAF console → Web ACLs →** web ACL của LogSentinel **→ Overview**, biểu đồ **Blocked requests** hiển thị các request của kẻ tấn công.

#### 4. (Tùy chọn) Thử giới hạn tốc độ

Trang đăng nhập bị giới hạn 100 request / 5 phút / IP. WAF đánh giá rule giới hạn tốc độ trên một cửa sổ trượt, nên có thể mất một đến hai phút sau khi vượt ngưỡng thì request mới bắt đầu bị chặn.

#### 5. Gỡ khóa IP

Bạn sẽ gỡ khóa IP từ SOC Console ở phần tiếp theo. Khi item `BLOCKED_IP#` bị xóa (bằng tay hoặc do TTL 24 giờ), lần chạy WafSync kế tiếp sẽ xóa IP khỏi WAF IP set.

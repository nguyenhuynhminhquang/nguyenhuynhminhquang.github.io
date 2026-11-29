---
title : "Dọn dẹp tài nguyên"
date : 2024-01-01
weight : 9
chapter : false
pre : " <b> 5.9. </b> "
---

#### Chúc mừng!

Bạn đã triển khai và kiểm thử một pipeline SIEM và SOAR hoàn chỉnh trên AWS:

+ Log từ ứng dụng web và tài khoản AWS được đưa vào CloudWatch Logs và được Detector kiểm tra trong vài giây.
+ IP tấn công bị khóa tự động trong ứng dụng web, trong Detector và ở biên mạng với AWS WAF.
+ Quản trị viên được cảnh báo qua email, Telegram và SOC Console, và có thể điều tra bằng Athena và trợ lý AI chỉ đọc.
+ Hệ thống tự giám sát tình trạng và chi phí của chính nó.

#### Dọn dẹp

Để tránh phát sinh chi phí, hãy xóa mọi thứ bạn đã tạo.

1. **Xóa IAM user thử nghiệm** nếu bạn đã bỏ qua bước dọn dẹp ở mục 5.5.2:

```bash
aws iam list-access-keys --user-name logsentinel-test-user
# delete each key, detach the policy, then:
aws iam delete-user --user-name logsentinel-test-user
```

2. **Xóa các stack CDK.** Dùng đúng các context flag bạn đã dùng khi triển khai, để CDK tìm được mọi stack (kể cả stack WAF ở `us-east-1`):

```bash
cdk destroy --all \
  -c admin_cidr=<YOUR_IP>/32 \
  -c alert_email=<YOUR_EMAIL> \
  -c enable_edge=true \
  -c static_ip=true \
  -c chat_model=<OPENAI_MODEL>
```

Gõ `y` để xác nhận từng stack. Việc xóa CloudFront distribution có thể mất tới 15 phút.

3. **Kiểm tra các tài nguyên được giữ lại.** Một số tài nguyên có thể được cố ý giữ lại để bảo vệ dữ liệu (ví dụ bucket S3 lưu log, KMS key hoặc log group). Trong từng console, hãy tìm mọi thứ có tên `logsentinel`:

| Console | Việc cần làm |
|---|---|
| **S3** | Làm trống bucket lưu trữ, rồi xóa bucket. |
| **CloudWatch → Log groups** | Xóa các log group `/logsentinel/*` và `/aws/lambda/LogSentinel*`. |
| **KMS → Customer managed keys** | Lên lịch xóa KMS key của LogSentinel (thời gian chờ 7–30 ngày). |
| **Secrets Manager** | Xóa các secret của LogSentinel nếu vẫn còn. |
| **EC2 → Elastic IPs** | Giải phóng mọi Elastic IP chưa gắn với máy nào (địa chỉ IPv4 công khai không dùng vẫn bị tính phí). |
| **CloudTrail → Trails** | Xác nhận trail của LogSentinel đã bị xóa. |
| **AWS WAF (Global)** | Xác nhận web ACL và IP set đã bị xóa. |

4. **Thu hồi thông tin xác thực bên ngoài.**
   + Trong Telegram, gửi `/revoke` hoặc `/deletebot` cho **@BotFather** với bot của LogSentinel.
   + Trên trang quản lý OpenAI, xóa API key bạn đã tạo cho workshop này.

5. **(Tùy chọn) Xóa các stack bootstrap của CDK.** Nếu bạn không dùng CDK cho việc gì khác, hãy xóa stack `CDKToolkit` ở cả `ap-southeast-1` và `us-east-1` trong CloudFormation console, rồi làm trống và xóa các bucket staging của nó.

{{% notice tip %}}
Một hai ngày sau khi dọn dẹp, hãy kiểm tra **Billing and Cost Management → Bills** để chắc chắn không còn khoản phí nào của LogSentinel tiếp tục phát sinh.
{{% /notice %}}

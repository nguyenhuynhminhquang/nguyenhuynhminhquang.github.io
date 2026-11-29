---
title : "Mô phỏng tấn công và kiểm chứng phát hiện"
date : 2024-01-01
weight : 5
chapter : false
pre : " <b> 5.5. </b> "
---

Trong phần này, bạn tấn công chính hệ thống mình vừa triển khai và kiểm chứng rằng LogSentinel phát hiện, chặn và cảnh báo đúng như thiết kế.

{{% notice warning %}}
Chỉ tấn công tài nguyên của chính bạn. Hãy chạy các tấn công web từ một địa chỉ IP **nằm ngoài** `admin_cidr` (ví dụ điểm phát Wi-Fi từ điện thoại), vì IP quản trị của bạn không bao giờ bị khóa.
{{% /notice %}}

Toàn bộ luồng bạn sẽ quan sát:

1. Tấn công nhắm vào ứng dụng web (hoặc AWS API).
2. Log tới CloudWatch Logs và subscription filter gọi Detector.
3. Detector ghi sự cố và `BLOCKED_IP#<ip>` vào DynamoDB, gửi email qua SNS và gửi tin nhắn Telegram.
4. Ứng dụng web trả 403 cho IP bị khóa.
5. Trong khoảng một phút, WafSync thêm IP vào WAF IP set và CloudFront chặn IP ngay tại biên.

#### Nội dung

- [Tấn công ứng dụng web](5.5.1-web-attacks/)
- [Tấn công tài khoản AWS (CloudTrail)](5.5.2-aws-account-attacks/)
- [Kiểm chứng chặn ở biên với AWS WAF](5.5.3-verify-edge-blocking/)

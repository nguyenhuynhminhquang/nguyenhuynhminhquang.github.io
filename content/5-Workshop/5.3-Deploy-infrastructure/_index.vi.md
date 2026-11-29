---
title : "Triển khai hạ tầng"
date : 2024-01-01
weight : 3
chapter : false
pre : " <b> 5.3. </b> "
---

Trong phần này, bạn triển khai LogSentinel bằng AWS CDK qua hai lượt:

1. **Chế độ trực tiếp** trước: máy chủ web, pipeline log, Detector, DynamoDB, SNS, CloudTrail, Cognito và Lambda Governance. Ở chế độ này, người dùng truy cập thẳng vào máy EC2.
2. **Chế độ edge** sau đó: CloudFront, AWS WAF (`us-east-1`), Lambda WafSync và Elastic IP được thêm vào bằng context flag.

Triển khai qua hai lượt giúp xử lý sự cố dễ hơn: bạn xác nhận pipeline phát hiện hoạt động trước khi thêm lớp biên.

| Context flag | Tác dụng |
|---|---|
| `-c admin_cidr=<ip>/32` | Dải IP của bạn, không bao giờ bị khóa |
| `-c alert_email=<email>` | Địa chỉ nhận cảnh báo sự cố qua SNS và cảnh báo ngân sách |
| `-c enable_edge=true` | Thêm CloudFront, AWS WAF (`us-east-1`) và WafSync |
| `-c static_ip=true` | Gắn Elastic IP để địa chỉ origin giữ nguyên sau khi Stop/Start |
| `-c chat_model=<model>` | Mô hình OpenAI mà trợ lý AI sử dụng |
| `-c console_cidrs=<cidr,...>` | Rule WAF tùy chọn: chỉ các dải này được mở Console |
| `-c monthly_budget_usd=<n>` | Số tiền ngân sách (mặc định 20; đặt 0 để tắt) |
| `-c detector_max_concurrency=<n>` | Giới hạn reserved concurrency của Detector (tùy chọn) |

#### Nội dung

- [Triển khai stack chính](5.3.1-deploy-core-stack/)
- [Cấu hình secret và cảnh báo email](5.3.2-configure-secrets/)
- [Bật chế độ edge (CloudFront và WAF)](5.3.3-enable-edge-mode/)

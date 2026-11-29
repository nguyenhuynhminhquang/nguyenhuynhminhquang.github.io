---
title: "Worklog Tuần 12"
date: 2024-01-01
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12:

* Hoàn thiện, gia cố bảo mật và kiểm chứng dự án cuối kỳ **LogSentinel** (SIEM + SOAR trên AWS).
* Viết tài liệu proposal và workshop, ước tính chi phí và trình bày kết quả.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Hoàn thiện và triển khai LogSentinel bằng AWS CDK ở chế độ edge: <br> &emsp; + CloudFront + AWS WAF web ACL (`us-east-1`) <br> &emsp; + Lambda WafSync chạy mỗi phút bằng EventBridge <br> &emsp; + Elastic IP cho origin EC2 <br> - Kiểm tra pipeline: CloudWatch Logs → Lambda Detector → DynamoDB, SNS, Telegram | 30/11/2026 | 01/12/2026 | <https://docs.aws.amazon.com/cdk/v2/guide/home.html> |
| 3 | - Kiểm thử đầu-cuối: <br> &emsp; + Chạy toàn bộ test (873 test, trong đó 197 kịch bản red-team) <br> &emsp; + Giả lập tấn công bằng `attack_sim.py` (brute force, SQL injection, MFA bypass) và leo thang quyền IAM qua CloudTrail <br> - Rà soát bảo mật: <br> &emsp; + IAM least privilege cho từng Lambda và EC2 <br> &emsp; + Security group chỉ nhận CloudFront prefix list + secret header <br> &emsp; + IMDSv2, mã hóa KMS, Secrets Manager | 02/12/2026 | 03/12/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html> |
| 4 | - **Thực hành:** <br> &emsp; + Thiết lập Athena workgroup (giới hạn 1 GB mỗi query), bảng Glue và các saved query cho log CloudTrail trên S3 <br> &emsp; + Tạo CloudWatch alarm: lỗi Detector, lỗi WafSync, CloudTrail bị can thiệp, sự cố web nghiêm trọng <br> &emsp; + Cấu hình cảnh báo AWS Budgets (80% thực tế, 100% dự báo) | 04/12/2026 | 08/12/2026 | <https://docs.aws.amazon.com/athena/> |
| 5 | - Viết proposal và hướng dẫn workshop <br> - Vẽ sơ đồ kiến trúc và đánh giá theo AWS Well-Architected Framework <br> - Ước tính chi phí cho chế độ direct và edge <br> - Chụp ảnh minh họa cho workshop và dọn dẹp tài nguyên không sử dụng | 09/12/2026 | 11/12/2026 | <https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html> |
| 6 | - Thuyết trình LogSentinel với mentor (demo trực tiếp) <br> - Tổng kết và nhìn lại quá trình thực tập | 14/12/2026 | 14/12/2026 |  |


### Kết quả đạt được tuần 12:

* Hoàn thành và triển khai LogSentinel ở chế độ edge, tích hợp:
  * EC2 (Nginx + Flask), CloudFront, AWS WAF, Elastic IP
  * CloudWatch Logs, CloudTrail, Lambda (Detector, WafSync, Governance)
  * DynamoDB, SNS, EventBridge, Cognito
  * S3, Athena, Glue Data Catalog
  * KMS, Secrets Manager, Systems Manager Session Manager

* Kiểm chứng phát hiện và phản ứng tự động đầu-cuối: tấn công được phát hiện, IP kẻ tấn công bị chặn tại AWS WAF trong khoảng một phút, cảnh báo đến Telegram và email.

* Gia cố hệ thống theo best practice bảo mật của AWS và vượt qua toàn bộ test tự động trước lần triển khai cuối.

* Bổ sung tự giám sát và kiểm soát chi phí bằng CloudWatch alarm, AWS Budgets và giới hạn query Athena.

* Hoàn thành proposal, hướng dẫn workshop, sơ đồ kiến trúc và ước tính chi phí (khoảng 28–30 USD/tháng ở chế độ edge); dọn dẹp tài nguyên để tránh phát sinh chi phí.

* Thuyết trình dự án và nhận góp ý từ mentor; tổng kết 12 tuần học tập trên AWS.

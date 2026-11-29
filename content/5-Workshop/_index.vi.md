---
title: "Workshop"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# SIEM và SOAR serverless trên AWS với LogSentinel

#### Tổng quan

**LogSentinel** là hệ thống giám sát bảo mật (SIEM) và phản ứng tự động (SOAR) xây dựng trên AWS. Hệ thống giúp doanh nghiệp vừa và nhỏ không có Trung tâm điều hành an ninh (SOC) phát hiện tấn công trong vài giây và phản ứng tự động, không cần chờ con người.

Trong bài lab này, bạn sẽ học cách triển khai LogSentinel bằng **AWS CDK (Python)**, cấu hình các dịch vụ AWS mà hệ thống sử dụng, rồi tự tấn công hệ thống để kiểm chứng rằng nó phát hiện được tấn công, chặn kẻ tấn công và cảnh báo cho quản trị viên.

Bạn sẽ bảo vệ hai loại mục tiêu, mỗi loại được theo dõi qua một nguồn log riêng. Cùng nhau, chúng bao phủ cả ứng dụng chạy trên cloud lẫn tài khoản AWS chứa ứng dụng đó.

+ **Ứng dụng web** - CloudWatch Agent trên Amazon EC2 gửi log ứng dụng web về Amazon CloudWatch Logs. Lambda Detector phát hiện dò mật khẩu, SQL injection, nhập sai mã 2FA nhiều lần và quét đường dẫn, rồi khóa IP của kẻ tấn công trong 24 giờ, kể cả ở biên mạng với AWS WAF trên Amazon CloudFront.
+ **Tài khoản AWS** - AWS CloudTrail ghi lại mọi lệnh gọi API trong tài khoản. Cùng Detector đó phát hiện đăng nhập root, giả mạo CloudTrail hoặc KMS và leo thang đặc quyền IAM, rồi cảnh báo quản trị viên qua email Amazon SNS và Telegram.

#### Demo

+ **Video demo:** [LogSentinel demo](https://youtu.be/5wFSa2Bll0U)
+ **Mã nguồn:** [github.com/roseisred0-cell/log-sentinel](https://github.com/roseisred0-cell/log-sentinel)

#### Nội dung

1. [Tổng quan workshop](5.1-workshop-overview/)
2. [Chuẩn bị](5.2-prerequiste/)
3. [Triển khai hạ tầng](5.3-deploy-infrastructure/)
4. [Đăng nhập, 2FA và quản trị vai trò](5.4-identity-and-roles/)
5. [Mô phỏng tấn công và kiểm chứng phát hiện](5.5-attack-simulation/)
6. [SOC Console và trợ lý AI](5.6-soc-console-and-ai/)
7. [Điều tra với Amazon Athena](5.7-investigate-with-athena/)
8. [Tự giám sát và kiểm soát chi phí](5.8-monitoring-and-cost/)
9. [Dọn dẹp tài nguyên](5.9-cleanup/)

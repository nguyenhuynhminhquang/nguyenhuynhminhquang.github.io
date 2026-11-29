---
title: "Worklog Tuần 8"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Triển khai xác thực và phân quyền người dùng với Amazon Cognito.
* Bảo vệ API trên API Gateway bằng Cognito.
* Ôn tập kiến thức nửa đầu kỳ thực tập và lên kế hoạch cho dự án cuối kỳ.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu Amazon Cognito: <br> &emsp; + User Pool <br> &emsp; + Identity Pool <br> &emsp; + Token: ID, Access, Refresh (JWT) <br> &emsp; + Các luồng OAuth 2.0 / OIDC | 02/11/2026 | 02/11/2026 | <https://docs.aws.amazon.com/cognito/> |
| 3 | - **Thực hành:** <br> &emsp; + Tạo User Pool và App client <br> &emsp; + Cấu hình đăng ký / đăng nhập, xác minh email, password policy, MFA <br> &emsp; + Sử dụng Managed Login (Hosted UI) | 03/11/2026 | 03/11/2026 | <https://docs.aws.amazon.com/cognito/> |
| 4 | - **Thực hành:** <br> &emsp; + Tạo Cognito Authorizer cho API Gateway <br> &emsp; + Gọi API bằng JWT token <br> &emsp; + Phân quyền bằng OAuth scope và Cognito group | 04/11/2026 | 04/11/2026 | <https://docs.aws.amazon.com/cognito/> |
| 5 | - Tìm hiểu & thực hành Identity Pool: <br> &emsp; + Đổi token lấy AWS credential tạm thời <br> &emsp; + IAM role cho người dùng đã xác thực / khách <br> &emsp; + Cho phép mỗi user upload vào prefix S3 riêng | 05/11/2026 | 06/11/2026 | <https://docs.aws.amazon.com/cognito/> |
| 6 | - Ôn tập giữa kỳ: <br> &emsp; + Ôn lại IAM, VPC, EC2, S3, CloudWatch, Systems Manager, DynamoDB, API Gateway, Cognito <br> &emsp; + Phác thảo kiến trúc cho dự án cuối kỳ <br> &emsp; + Trao đổi và nhận góp ý từ mentor | 06/11/2026 | 06/11/2026 | <https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html> |


### Kết quả đạt được tuần 8:

* Hiểu vai trò của User Pool (xác thực) và Identity Pool (cấp quyền AWS).

* Xây dựng hoàn chỉnh luồng đăng ký / đăng nhập có xác minh email và MFA trên Cognito.

* Bảo vệ endpoint API Gateway bằng Cognito Authorizer:
  * Xác thực JWT token
  * Giới hạn truy cập theo scope và group

* Cấp quyền AWS tạm thời, chi tiết cho người dùng cuối qua Identity Pool.

* Củng cố kiến thức nửa đầu kỳ và phác thảo kiến trúc dự án cuối kỳ cùng góp ý của mentor.

---
title: "Worklog Tuần 7"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Xây dựng, triển khai và quản lý API với Amazon API Gateway.
* Tích hợp API Gateway với các dịch vụ backend (DynamoDB, EC2) và giám sát API.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu Amazon API Gateway: <br> &emsp; + REST API, HTTP API và WebSocket API <br> &emsp; + Resource, Method, Stage <br> &emsp; + Các kiểu integration (AWS service, HTTP, Mock, VPC Link) | 26/10/2026 | 26/10/2026 | <https://docs.aws.amazon.com/apigateway/> |
| 3 | - Tìm hiểu tính năng API Gateway: <br> &emsp; + Mapping template cho request / response <br> &emsp; + CORS <br> &emsp; + Throttling, Usage plan & API Key <br> &emsp; + Caching | 27/10/2026 | 27/10/2026 | <https://docs.aws.amazon.com/apigateway/> |
| 4 | - **Thực hành:** <br> &emsp; + Tạo REST API tích hợp trực tiếp với DynamoDB (PutItem / Query) <br> &emsp; + Tạo IAM Role cho API Gateway <br> &emsp; + Kiểm thử API bằng Postman / curl | 28/10/2026 | 28/10/2026 | <https://docs.aws.amazon.com/apigateway/> |
| 5 | - **Thực hành:** <br> &emsp; + Tạo HTTP API kết nối backend trên EC2 private qua VPC Link <br> &emsp; + Deploy ra stage dev & prod <br> &emsp; + Sử dụng stage variable | 29/10/2026 | 30/10/2026 | <https://docs.aws.amazon.com/apigateway/> |
| 6 | - **Thực hành:** <br> &emsp; + Bật access log & execution log về CloudWatch <br> &emsp; + Phân tích latency và metric 4XX / 5XX <br> &emsp; + Cấu hình throttling và usage plan với API Key | 30/10/2026 | 30/10/2026 | <https://docs.aws.amazon.com/apigateway/> |


### Kết quả đạt được tuần 7:

* Hiểu sự khác biệt giữa REST, HTTP và WebSocket API và khi nào dùng loại nào.

* Xây dựng API ghi/đọc DynamoDB trực tiếp qua service integration của API Gateway.

* Public backend trên EC2 private một cách an toàn qua VPC Link mà không cần public instance.

* Quản lý vòng đời API bằng stage và stage variable (dev / prod).

* Bảo vệ và giám sát API:
  * Throttling & usage plan
  * Cấu hình CORS
  * Access log và metric trên CloudWatch

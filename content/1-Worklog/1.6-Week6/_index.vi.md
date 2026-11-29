---
title: "Worklog Tuần 6"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Hiểu về NoSQL và Amazon DynamoDB.
* Thiết kế bảng DynamoDB theo access pattern và thao tác qua Console & CLI.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu Amazon DynamoDB: <br> &emsp; + Table, Item, Attribute <br> &emsp; + Partition key & Sort key <br> &emsp; + Kiểu dữ liệu <br> &emsp; + So sánh SQL và NoSQL | 19/10/2026 | 19/10/2026 | <https://docs.aws.amazon.com/dynamodb/> |
| 3 | - Tìm hiểu capacity & index: <br> &emsp; + On-demand và Provisioned, RCU / WCU <br> &emsp; + Auto scaling <br> &emsp; + Local Secondary Index (LSI) <br> &emsp; + Global Secondary Index (GSI) | 20/10/2026 | 20/10/2026 | <https://docs.aws.amazon.com/dynamodb/> |
| 4 | - **Thực hành:** <br> &emsp; + Tạo bảng bằng Console và AWS CLI <br> &emsp; + PutItem, GetItem, UpdateItem, DeleteItem <br> &emsp; + Query và Scan <br> &emsp; + Condition & filter expression | 21/10/2026 | 21/10/2026 | <https://docs.aws.amazon.com/dynamodb/> |
| 5 | - Tìm hiểu tính năng nâng cao của DynamoDB: <br> &emsp; + Time To Live (TTL) <br> &emsp; + DynamoDB Streams <br> &emsp; + Backup & Point-in-time recovery (PITR) <br> &emsp; + Single-table design | 22/10/2026 | 23/10/2026 | <https://docs.aws.amazon.com/dynamodb/> |
| 6 | - **Thực hành:** <br> &emsp; + Thiết kế bảng cho ứng dụng chat (user – session – message) có GSI <br> &emsp; + Bật TTL và PITR <br> &emsp; + Truy cập DynamoDB từ EC2 qua IAM Role & VPC Gateway Endpoint <br> &emsp; + Giám sát throttling & consumed capacity trên CloudWatch | 23/10/2026 | 23/10/2026 | <https://docs.aws.amazon.com/dynamodb/> |


### Kết quả đạt được tuần 6:

* Hiểu cách DynamoDB lưu trữ, phân vùng dữ liệu và khi nào nên chọn NoSQL.

* Chọn đúng capacity mode và thiết kế key/index để tránh hot partition.

* Thực hiện thành thạo CRUD, Query và Scan bằng Console và AWS CLI.

* Thiết kế mô hình dữ liệu dựa trên access pattern cho ứng dụng thực tế:
  * Thiết kế partition / sort key
  * GSI cho các access pattern bổ sung
  * TTL để tự động xóa dữ liệu cũ

* Bảo vệ dữ liệu bằng PITR và giám sát bảng qua CloudWatch metric.

---
title: "Worklog Tuần 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Triển khai và vận hành ứng dụng trên EC2 trong VPC tự tạo.
* Sử dụng IAM Role để các dịch vụ truy cập lẫn nhau mà không cần key dài hạn.
* Tìm hiểu các tính năng VPC nâng cao: VPC Endpoint và VPC Flow Logs.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu EC2 nâng cao: <br> &emsp; + User Data <br> &emsp; + Instance Metadata Service (IMDSv2) <br> &emsp; + Launch Template <br> &emsp; + EBS Snapshot & custom AMI | 28/09/2026 | 28/09/2026 | <https://docs.aws.amazon.com/ec2/> |
| 3 | - **Thực hành:** <br> &emsp; + Tạo Launch Template có User Data cài Nginx <br> &emsp; + Tạo custom AMI từ instance đã cấu hình <br> &emsp; + Tạo EBS snapshot và khôi phục ra volume mới | 29/09/2026 | 29/09/2026 | <https://docs.aws.amazon.com/ec2/> |
| 4 | - Tìm hiểu IAM Role cho EC2: <br> &emsp; + Instance Profile <br> &emsp; + Trust policy & AssumeRole (STS) <br> - **Thực hành:** <br> &emsp; + Gán IAM Role cho EC2 để gọi AWS API mà không cần Access Key | 30/09/2026 | 30/09/2026 | <https://docs.aws.amazon.com/iam/> |
| 5 | - Tìm hiểu VPC Endpoint: <br> &emsp; + Gateway Endpoint <br> &emsp; + Interface Endpoint (AWS PrivateLink) <br> - Tìm hiểu VPC Flow Logs và nơi lưu log | 01/10/2026 | 02/10/2026 | <https://docs.aws.amazon.com/vpc/> |
| 6 | - **Thực hành:** <br> &emsp; + Tạo Gateway Endpoint để private subnet truy cập dịch vụ AWS không qua NAT <br> &emsp; + Bật VPC Flow Logs và đẩy về CloudWatch Logs <br> &emsp; + Đọc Flow Logs để phân tích lưu lượng ACCEPT / REJECT | 02/10/2026 | 02/10/2026 | <https://docs.aws.amazon.com/vpc/> |


### Kết quả đạt được tuần 3:

* Tự động hóa cấu hình EC2 bằng User Data và Launch Template.

* Tạo được custom AMI và EBS snapshot phục vụ backup và triển khai lại nhanh.

* Hiểu cách IAM Role, Instance Profile và STS cấp credential tạm thời:
  * Không còn hard-code Access Key trên server
  * Credential tự động xoay vòng qua IMDSv2

* Cấu hình VPC Endpoint để lưu lượng tới dịch vụ AWS đi trong mạng AWS và giảm chi phí NAT.

* Bật và phân tích VPC Flow Logs để xử lý sự cố Security Group / NACL.

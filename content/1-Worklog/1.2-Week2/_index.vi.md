---
title: "Worklog Tuần 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* Hiểu cách quản lý danh tính và phân quyền trên AWS với IAM.
* Nắm các khái niệm mạng cốt lõi và tự xây dựng mạng riêng với Amazon VPC.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu AWS IAM: <br> &emsp; + Users & Groups <br> &emsp; + Roles <br> &emsp; + Policies (AWS managed, customer managed, inline) <br> &emsp; + Nguyên tắc least privilege | 21/09/2026 | 21/09/2026 | <https://docs.aws.amazon.com/iam/> |
| 3 | - **Thực hành:** <br> &emsp; + Tạo IAM user & group, gán policy <br> &emsp; + Bật MFA cho root và IAM user <br> &emsp; + Viết custom policy dạng JSON (Effect, Action, Resource, Condition) <br> &emsp; + Tạo Access Key cho IAM user để dùng AWS CLI thay cho root | 22/09/2026 | 22/09/2026 | <https://docs.aws.amazon.com/iam/> |
| 4 | - Tìm hiểu Amazon VPC: <br> &emsp; + CIDR & Subnet (public / private) <br> &emsp; + Route Table <br> &emsp; + Internet Gateway <br> &emsp; + NAT Gateway | 23/09/2026 | 23/09/2026 | <https://docs.aws.amazon.com/vpc/> |
| 5 | - So sánh Security Group (stateful) và Network ACL (stateless) <br> - Tổng quan VPC Peering, Transit Gateway và VPC Endpoint <br> - Tìm hiểu Bastion Host | 24/09/2026 | 25/09/2026 | <https://docs.aws.amazon.com/vpc/> |
| 6 | - **Thực hành:** <br> &emsp; + Tạo VPC riêng gồm 2 public & 2 private subnet trên 2 AZ <br> &emsp; + Cấu hình Internet Gateway, NAT Gateway và route table <br> &emsp; + Tạo EC2 ở public và private subnet, kết nối qua Bastion Host | 25/09/2026 | 25/09/2026 | <https://docs.aws.amazon.com/vpc/> |


### Kết quả đạt được tuần 2:

* Hiểu các thành phần chính của IAM và cách AWS đánh giá quyền:
  * Users, Groups, Roles
  * Identity-based và resource-based policy
  * Explicit Deny > Allow > implicit Deny

* Bảo mật tài khoản AWS: bật MFA, không dùng access key của root, dùng IAM user cho công việc hằng ngày.

* Viết và gán được custom IAM policy theo nguyên tắc least privilege.

* Thiết kế và xây dựng VPC riêng bao gồm:
  * Public / private subnet trên nhiều AZ
  * Internet Gateway & NAT Gateway
  * Route table cho từng loại subnet

* Phân biệt rõ Security Group và Network ACL, áp dụng để kiểm soát lưu lượng.

* Kết nối thành công vào EC2 ở private subnet thông qua Bastion Host.

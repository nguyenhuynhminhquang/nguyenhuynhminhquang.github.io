---
title: "Worklog Tuần 5"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Giám sát tài nguyên và ứng dụng AWS với Amazon CloudWatch.
* Quản lý EC2 an toàn bằng AWS Systems Manager mà không cần mở SSH.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu Amazon CloudWatch: <br> &emsp; + Metrics & Namespace <br> &emsp; + Alarms <br> &emsp; + Dashboards <br> &emsp; + Logs (Log group, Log stream, retention) | 12/10/2026 | 12/10/2026 | <https://docs.aws.amazon.com/cloudwatch/> |
| 3 | - **Thực hành:** <br> &emsp; + Cài CloudWatch Agent trên EC2 để thu thập metric memory / disk và log Nginx <br> &emsp; + Tạo alarm CPU <br> &emsp; + Xây dựng dashboard giám sát <br> &emsp; + Truy vấn log bằng CloudWatch Logs Insights | 13/10/2026 | 13/10/2026 | <https://docs.aws.amazon.com/cloudwatch/> |
| 4 | - Tìm hiểu AWS Systems Manager: <br> &emsp; + SSM Agent & Managed node <br> &emsp; + Session Manager <br> &emsp; + Run Command <br> &emsp; + Parameter Store | 14/10/2026 | 14/10/2026 | <https://docs.aws.amazon.com/systems-manager/> |
| 5 | - **Thực hành:** <br> &emsp; + Kết nối EC2 private qua Session Manager (không Bastion, không mở port 22) <br> &emsp; + Dùng Run Command cập nhật package trên nhiều instance <br> &emsp; + Lưu cấu hình và secret trong Parameter Store (SecureString) | 15/10/2026 | 16/10/2026 | <https://docs.aws.amazon.com/systems-manager/> |
| 6 | - Tổng quan Patch Manager, State Manager và Automation <br> - **Thực hành:** <br> &emsp; + Đẩy log phiên Session Manager về CloudWatch Logs <br> &emsp; + Dọn dẹp tài nguyên và kiểm tra hóa đơn | 16/10/2026 | 16/10/2026 | <https://docs.aws.amazon.com/systems-manager/> |


### Kết quả đạt được tuần 5:

* Hiểu các tính năng chính của CloudWatch và dùng để giám sát EC2:
  * Metric mặc định & custom metric (CloudWatch Agent)
  * Alarm theo ngưỡng
  * Dashboard
  * Tập trung log & truy vấn Logs Insights

* Quản lý EC2 bằng Systems Manager thay cho SSH, không cần Bastion Host.

* Thực thi lệnh trên nhiều instance cùng lúc với Run Command.

* Lưu trữ tập trung cấu hình và secret của ứng dụng bằng Parameter Store.

* Kiểm tra (audit) các phiên Session Manager qua CloudWatch Logs.

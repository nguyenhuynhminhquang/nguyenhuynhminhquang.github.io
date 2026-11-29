---
title: "Worklog Tuần 9"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Xây dựng kiến trúc hướng sự kiện với Amazon EventBridge.
* Bảo vệ ứng dụng web và API với AWS WAF & AWS Shield.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu Amazon EventBridge: <br> &emsp; + Event bus (default, custom) <br> &emsp; + Rule & event pattern <br> &emsp; + Target <br> &emsp; + EventBridge Scheduler | 09/11/2026 | 09/11/2026 | <https://docs.aws.amazon.com/eventbridge/> |
| 3 | - **Thực hành:** <br> &emsp; + Tạo rule bắt sự kiện thay đổi trạng thái EC2 và ghi vào CloudWatch Logs <br> &emsp; + Dùng EventBridge Scheduler tắt / bật EC2 ngoài giờ làm việc qua Systems Manager Automation | 10/11/2026 | 10/11/2026 | <https://docs.aws.amazon.com/eventbridge/> |
| 4 | - **Thực hành:** <br> &emsp; + Tạo custom event bus và gửi sự kiện bằng PutEvents từ AWS CLI <br> &emsp; + Sử dụng input transformer <br> &emsp; + Archive & replay sự kiện <br> &emsp; + Tích hợp API Gateway → EventBridge | 11/11/2026 | 11/11/2026 | <https://docs.aws.amazon.com/eventbridge/> |
| 5 | - Tìm hiểu AWS WAF & Shield: <br> &emsp; + Web ACL, rule, rule group <br> &emsp; + AWS Managed Rules (Core rule set, SQLi, Known bad inputs) <br> &emsp; + Rate-based rule <br> &emsp; + Shield Standard và Shield Advanced | 12/11/2026 | 13/11/2026 | <https://docs.aws.amazon.com/waf/> |
| 6 | - **Thực hành:** <br> &emsp; + Tạo Web ACL và gắn vào stage API Gateway <br> &emsp; + Cấu hình rate limit và chặn theo quốc gia <br> &emsp; + Kiểm thử bằng request độc hại / gửi dồn dập <br> &emsp; + Đẩy log WAF về CloudWatch Logs | 13/11/2026 | 13/11/2026 | <https://docs.aws.amazon.com/waf/> |


### Kết quả đạt được tuần 9:

* Hiểu kiến trúc hướng sự kiện và vai trò của EventBridge trong việc tách rời các dịch vụ.

* Tự động hóa vận hành với EventBridge:
  * Phản ứng với thay đổi trạng thái EC2
  * Lên lịch tắt/bật EC2 để tiết kiệm chi phí
  * Sự kiện tùy chỉnh từ ứng dụng và API Gateway

* Dùng archive & replay và input transformer để debug và định dạng lại sự kiện.

* Bảo vệ API bằng AWS WAF:
  * AWS Managed Rules chống các tấn công phổ biến (SQLi, XSS...)
  * Rate-based rule chống gửi request dồn dập
  * Chặn theo quốc gia

* Hiểu các mức bảo vệ DDoS của Shield Standard và Shield Advanced.

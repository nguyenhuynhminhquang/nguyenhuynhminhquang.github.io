---
title : "Tự giám sát và kiểm soát chi phí"
date : 2024-01-01
weight : 8
chapter : false
pre : " <b> 5.8. </b> "
---

Một hệ thống bảo mật hỏng trong im lặng là rất nguy hiểm: bạn sẽ tin mình đang được bảo vệ trong khi thực tế thì không. Vì vậy, LogSentinel tự giám sát chính nó và chi phí của nó.

#### 1. CloudWatch Alarms

Mở **CloudWatch console → Alarms → All alarms** (`ap-southeast-1`). Stack tạo các alarm sau, tất cả đều gửi email cho quản trị viên qua SNS:

| Alarm | Kích hoạt khi |
|---|---|
| Lỗi Detector | Hàm Lambda Detector báo lỗi, nghĩa là có thể bỏ sót sự cố. |
| Sự cố web nghiêm trọng | Phát hiện một sự cố CRITICAL trên ứng dụng web. |
| Giả mạo CloudTrail | Có người dừng hoặc xóa trail. |
| Lỗi WafSync | Hàm Lambda WafSync thất bại, nên danh sách chặn ở biên có thể bị cũ. |

![Các alarm](/images/5-Workshop/5.8-Monitoring-and-cost/alarms.png)

![CloudWatch dashboard](/images/5-Workshop/5.8-Monitoring-and-cost/dashboard.png)

Sau các tấn công ở mục 5.5, alarm **Sự cố web nghiêm trọng** sẽ chuyển sang *In alarm* rồi trở về *OK*. Mở alarm đó và xem tab **History**.

#### 2. AWS Budgets

Mở **Billing and Cost Management console → Budgets**. Ngân sách của LogSentinel gửi email cho quản trị viên khi:

+ chi phí **thực tế** đạt **80%** ngân sách, hoặc
+ chi phí **dự báo** được dự đoán vượt **100%** ngân sách.

![Ngân sách](/images/5-Workshop/5.8-Monitoring-and-cost/budget.png)

#### 3. Rào chắn chi phí chống "Denial of Wallet"

Kẻ tấn công có thể cố gây thiệt hại tài chính bằng cách bắt hệ thống làm những việc tốn kém. LogSentinel giới hạn từng yếu tố chi phí:

| Yếu tố chi phí | Rào chắn |
|---|---|
| Lưu lượng dồn dập (nhận log CloudWatch ≈ 0,7 USD/GB, Lambda, ghi DynamoDB) | Giới hạn tốc độ ở Nginx và AWS WAF; giới hạn concurrency của Detector, tùy chọn (`-c detector_max_concurrency=<n>`) |
| Đọc DynamoDB khi một IP gửi request dồn dập | Bộ nhớ đệm danh sách chặn: khoảng một lần đọc mỗi IP mỗi 5 giây cho mỗi worker (2 worker Gunicorn) với IP sạch, và mỗi 60 giây với IP đang bị khóa. Xoay vòng IP chỉ bị giới hạn về bộ nhớ (10.000 mục trong cache) và được chặn bởi giới hạn tốc độ của Nginx và WAF |
| Quét Athena (5 USD/TB) | Giới hạn 1 GB mỗi truy vấn trong workgroup |
| Token OpenAI | 30 câu hỏi mỗi người mỗi ngày (bộ đếm DynamoDB) |
| Tổng chi tiêu | AWS Budgets cảnh báo ở mức 80% thực tế và 100% dự báo |

#### 4. Chi phí ước tính hằng tháng

| Chế độ | USD/tháng |
|---|---|
| Chế độ trực tiếp, máy chạy 24/7 | khoảng 17 |
| Chế độ trực tiếp, máy chạy 8 giờ/ngày | khoảng 7–8 |
| Chế độ edge (CloudFront và WAF) | khoảng 28–30 |

Chi tiết cho chế độ edge (bảng giá Singapore `ap-southeast-1` tháng 11/2026, lưu lượng doanh nghiệp nhỏ, đã làm tròn và chưa gồm thuế):

| Dịch vụ | Cấu hình | USD/tháng |
|---|---|---|
| Amazon EC2 | 1 × `t3.micro`, chạy 24/7 | ~9,6 |
| Public IPv4 (Elastic IP) | 1 địa chỉ × 730 giờ | ~3,7 |
| Amazon EBS | 8 GB gp3, mã hóa | ~0,8 |
| AWS WAF | 1 web ACL + 5 rule (danh sách chặn, 2 rule giới hạn tốc độ, 2 rule group do AWS quản lý) + request | ~11 |
| AWS KMS | 1 customer managed key | ~1 |
| AWS Secrets Manager | 3 secret (Telegram, OpenAI, header CloudFront) | ~1,2 |
| Amazon CloudWatch | Nhận log, lưu 30 ngày, alarm, dashboard | ~1–2 |
| AWS CloudTrail | Trail management events đầu tiên | 0 |
| CloudFront, Lambda, DynamoDB, SNS, Cognito, EventBridge, Athena, S3 | Lưu lượng thấp | ~0 (trong free tier) |
| **Tổng** | | **~28–30** |

Phần lớn chi phí đến từ AWS WAF (khoảng 11 USD) và EC2 cùng địa chỉ IPv4 công khai (khoảng 13 USD). Lambda, DynamoDB, SNS, Cognito và Athena gần như hoàn toàn nằm trong free tier ở mức lưu lượng của doanh nghiệp nhỏ. Chi phí OpenAI được OpenAI tính riêng theo token và bị giới hạn ở 30 câu hỏi mỗi người mỗi ngày.

#### 5. Tối ưu chi phí

Thiết kế giữ chi phí cố định hằng tháng ở mức thấp và giới hạn mọi chi phí biến đổi:

| Lựa chọn | Tiết kiệm |
|---|---|
| Lớp xử lý serverless (Lambda, DynamoDB, SNS, EventBridge) | Trả tiền theo mức dùng thay vì chạy thêm máy chủ; free tier đủ cho lưu lượng thấp. |
| Không dùng NAT Gateway | Máy chủ nằm trong public subnet và chỉ đi ra qua cổng 443, tránh phí theo giờ và phí xử lý dữ liệu của NAT Gateway. |
| Chế độ trực tiếp và chế độ edge | Dùng chế độ trực tiếp (khoảng 7–17 USD/tháng) khi phát triển, và chỉ bật CloudFront và WAF (`-c enable_edge=true`) khi cần chặn ở biên. |
| Tắt EC2 ngoài giờ làm việc | Chế độ trực tiếp giảm còn khoảng 7–8 USD/tháng nếu chạy 8 giờ/ngày. Phát hiện, cảnh báo và alarm serverless vẫn tiếp tục chạy. |
| Giữ dữ liệu 30 ngày | DynamoDB TTL và lifecycle rule của S3 tự xóa dữ liệu cũ, nên chi phí lưu trữ không tăng mãi. |
| Giới hạn truy vấn và mức dùng AI | 1 GB mỗi truy vấn Athena và 30 câu hỏi AI mỗi người mỗi ngày. |
| Cảnh báo ngân sách | AWS Budgets cảnh báo khi chi phí thực tế đạt 80% và khi dự báo vượt 100%. |

{{% notice tip %}}
Để tiết kiệm trong lúc phát triển, hãy tắt máy EC2 khi không dùng: **EC2 → Instances → chọn máy → Instance state → Stop instance**. Nhờ có Elastic IP, CloudFront tự kết nối lại sau khi bạn bật máy lên.
{{% /notice %}}

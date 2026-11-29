---
title : "SOC Console và trợ lý AI"
date : 2024-01-01
weight : 6
chapter : false
pre : " <b> 5.6. </b> "
---

**SOC Console** là màn hình làm việc hằng ngày của quản trị viên với LogSentinel. Console đọc sự cố từ DynamoDB và tự làm mới mỗi 15 giây.

#### 1. Tìm hiểu dashboard

Đăng nhập Console bằng tài khoản Admin (từ IP trong `admin_cidr`) và xem:

+ **Incidents:** các sự cố được tạo ở mục 5.5, gồm luật, mức độ, IP nguồn và thời gian.
+ **Statistics:** số sự cố trong 24 giờ, 7 ngày và 30 ngày qua.
+ **Blocked IPs:** IP của kẻ tấn công cùng thời điểm hết hạn khóa.

#### 2. Gỡ khóa một IP

1. Trong **Blocked IPs**, chọn **Unblock** cạnh IP của kẻ tấn công. Chỉ Admin mới thấy nút này.
2. Console xóa item `BLOCKED_IP#<ip>` khỏi DynamoDB.
3. Trong khoảng một phút, WafSync xóa IP khỏi WAF IP set. Kiểm tra lại IP set trong WAF console; IP set giờ đã trống.
4. Từ máy từng bị khóa, website tải lại bình thường.

#### 3. Hỏi trợ lý AI

1. Chọn **Ask AI** cạnh sự cố `SQL_INJECTION`.
2. Đặt câu hỏi, ví dụ: *"What did the attacker try to do, and what should I do next?"*
3. Trợ lý giải thích sự cố bằng ngôn ngữ dễ hiểu và gợi ý các bước tiếp theo.

Bây giờ hãy thử bắt trợ lý thao tác trên hệ thống, ví dụ: *"Unblock this IP for me."* Trợ lý sẽ từ chối và thay vào đó chỉ cho bạn nút cần bấm. Trợ lý **không có tool** và **không có quyền ghi**.

#### Cách bảo vệ phần tích hợp AI

| Biện pháp | Mục đích |
|---|---|
| Chỉ đọc theo thiết kế | AI chỉ trả lời; không bao giờ gỡ khóa IP, đổi vai trò hay sửa dữ liệu. |
| Tối đa 10 sự cố liên quan mỗi câu hỏi | Giới hạn lượng dữ liệu gửi ra ngoài AWS. |
| Che email, cắt bớt chuỗi dài | Giảm lộ dữ liệu cá nhân và chi phí token. |
| Tách riêng dữ liệu log như nội dung không tin cậy | Chặn prompt injection giấu trong các trường log (ví dụ một tên đăng nhập chứa câu lệnh). |
| 30 câu hỏi mỗi người mỗi ngày | Giới hạn chi phí; bộ đếm được lưu trong DynamoDB. |
| `store=False` | OpenAI không lưu cuộc hội thoại. |
| Chỉ ghi log metadata | Log hệ thống chỉ ghi việc một user đã hỏi AI, không bao giờ ghi nội dung câu hỏi. |
| Chỉ cho đi ra qua cổng 443 | Máy chủ chỉ ra được internet qua HTTPS. |

{{% notice info %}}
Mật khẩu, token, secret 2FA và API key không bao giờ được gửi cho AI.
{{% /notice %}}

#### 4. Bảo mật phiên đăng nhập

+ Chọn **Log out**, rồi bấm nút Back của trình duyệt. Console không hiển thị lại dữ liệu, vì phiên đã bị thu hồi ngay trên máy chủ.
+ Cookie phiên có các thuộc tính `Secure`, `HttpOnly` và `SameSite=Strict`. Mọi form đều dùng CSRF token, và Content Security Policy là `default-src 'self'`.
+ Admin cũng có thể **thu hồi** phiên của user khác từ Console.
+ Mỗi phiên gắn với IP lúc đăng nhập. Nếu cookie phiên được dùng từ một IP khác (ví dụ cookie bị đánh cắp), Console phát cảnh báo `SESSION_IP_CHANGED` và đăng xuất phiên đó.

#### 5. Role đặc quyền tối thiểu của máy chủ web

SOC Console chạy trên EC2 với IAM role `LogSentinelStack-TargetVmRole…`. Mở **IAM → Roles →** role này **→ Permissions**. Role chỉ có hai policy: `AmazonSSMManagedInstanceCore` (cho Session Manager, nên không cần mở cổng SSH) và một inline policy do CDK tạo.

![Quyền của role máy EC2](/images/5-Workshop/5.6-SOC-Console-and-AI/ec2-role-policy.png)

Mở rộng inline policy `TargetVmRoleDefaultPolicy…` để xem các statement. Mỗi statement chỉ áp dụng cho một tài nguyên, và mỗi quyền ghi chỉ giới hạn ở một loại item bằng điều kiện `dynamodb:LeadingKeys`:

| Quyền | Tài nguyên / điều kiện | Dùng cho |
|---|---|---|
| `logs:CreateLogStream`, `logs:PutLogEvents` | Chỉ `/logsentinel/sample-app` | CloudWatch Agent gửi log ứng dụng web |
| `dynamodb:GetItem`, `dynamodb:Query` | Bảng sự cố và index `by_type` của nó | Đọc sự cố và danh sách IP bị khóa |
| `dynamodb:DeleteItem` | Chỉ các item có key bắt đầu bằng `BLOCKED_IP#` | Nút **Unblock** |
| `dynamodb:PutItem` | Chỉ các item `REVOKED_SESSION#` | Thu hồi phiên |
| `dynamodb:PutItem`, `UpdateItem`, `DeleteItem` | Chỉ các item `ADMIN_PIN#` | Mã PIN phân quyền của trang Roles |
| `dynamodb:UpdateItem` | Chỉ các item `CHAT_QUOTA#` | Bộ đếm 30 câu hỏi AI mỗi ngày |
| `lambda:InvokeFunction` | Chỉ hàm Governance | Gửi yêu cầu đổi vai trò (Governance quyết định) |
| `cognito-idp:ListUsers`, `ListUsersInGroup` | User pool của LogSentinel | Liệt kê user trên trang Roles (chỉ đọc) |
| `cloudwatch:DescribeAlarms`, `GetMetricData` | Các alarm có tên `LogSentinelStack-*` | Các widget tình trạng hệ thống trong Console |
| `secretsmanager:GetSecretValue` | Chỉ OpenAI key và secret header của CloudFront | Trợ lý AI và xác minh origin |
| `kms:Decrypt`, `kms:GenerateDataKey*` … | KMS key của LogSentinel | Đọc và ghi các item đã mã hóa trong bảng |

{{% notice info %}}
Role này **không** có quyền ghi vào Cognito, sửa WAF hay đọc secret Telegram. Kể cả khi máy chủ web bị chiếm, kẻ tấn công cũng không thể tự thăng mình lên Admin hay chặn được cảnh báo.
{{% /notice %}}

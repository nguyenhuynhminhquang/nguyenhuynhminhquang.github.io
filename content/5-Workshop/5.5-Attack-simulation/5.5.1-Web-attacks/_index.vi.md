---
title : "Tấn công ứng dụng web"
date : 2024-01-01
weight : 1
chapter : false
pre : " <b> 5.5.1 </b> "
---

Repository có sẵn script `attack_sim.py` với hai chế độ:

| Chế độ | Việc nó làm | Luật được kích hoạt | Chạy ở đâu |
|---|---|---|---|
| `http` | Gửi 6 mật khẩu sai tới `/login` qua CloudFront, rồi kiểm tra `/health` trả về **403** | `BRUTE_FORCE_DETECTED` | Một máy **nằm ngoài** `admin_cidr` (ví dụ điểm phát Wi-Fi từ điện thoại) |
| `logs` | Ghi sự kiện thử thẳng vào log group `/logsentinel/sample-app` với IP dùng cho tài liệu `198.51.100.23` | `BRUTE_FORCE_DETECTED`, `SQL_INJECTION`, `MFA_BYPASS_ATTEMPT` | Bất kỳ máy nào có thông tin xác thực AWS của bạn (không cần mạng thứ hai) |

Ở cả hai chế độ, phần còn lại của pipeline đều là thật: subscription filter gọi Detector, Detector ghi vào DynamoDB, cảnh báo qua email và Telegram, và WafSync sao chép IP bị khóa lên AWS WAF.

Để tham khảo, dưới đây là cả 7 luật cho ứng dụng web. Bài lab này kích hoạt trực tiếp ba luật đầu; các luật còn lại dùng cùng pipeline với ngưỡng khác.

| Luật | Mức độ | Điều kiện | Hành động |
|---|---|---|---|
| `BRUTE_FORCE_DETECTED` | HIGH | 5 lần đăng nhập sai từ một IP trong 60 giây | Cảnh báo + khóa |
| `SQL_INJECTION` | CRITICAL | Ứng dụng web phát hiện payload SQL injection hoặc path traversal | Cảnh báo + khóa |
| `MFA_BYPASS_ATTEMPT` | CRITICAL | 5 lần nhập sai mã TOTP sau khi đúng mật khẩu, trong 60 giây | Cảnh báo + khóa |
| `SLOW_BRUTE_FORCE` | HIGH | 20 lần đăng nhập sai từ một IP trong 1 giờ | Cảnh báo + khóa |
| `SCAN_DETECTED` | HIGH | 30 request tới đường dẫn không tồn tại từ một IP trong 60 giây | Cảnh báo + khóa |
| `ACCOUNT_UNDER_ATTACK` | HIGH | 10 lần đăng nhập sai vào một tài khoản trong 5 phút, từ bất kỳ số IP nào | Chỉ cảnh báo |
| `LOGIN_FAILURE_SPIKE` | HIGH | Hơn 50 lần đăng nhập sai trên toàn hệ thống trong 5 phút | Chỉ cảnh báo |

#### 1. Chạy mô phỏng tấn công

**Tấn công đầu cuối** từ một máy **nằm ngoài** `admin_cidr`:

```bash
python attack_sim.py http --target https://<CLOUDFRONT_DOMAIN>
```

Script in ra mã HTTP của từng lần thử và kết thúc bằng `[OK] HTTP 403 - Access Denied by SOAR Active Defense` khi IP đã bị khóa.

**Thử mọi luật web** từ máy của bạn (đã kích hoạt môi trường ảo):

```bash
python attack_sim.py logs
```

Kết quả mong đợi: một `BRUTE_FORCE_DETECTED`, một `SQL_INJECTION`, một `MFA_BYPASS_ATTEMPT`, và item `BLOCKED_IP#198.51.100.23` (sort key `ACTIVE`, `status` = `ENFORCED`, `ttl` sau 24 giờ). Dùng `--ip <address>` để chọn IP thử khác.

{{% notice tip %}}
Chạy `python attack_sim.py http --help` hoặc `python attack_sim.py logs --help` để xem các tùy chọn của từng chế độ.
{{% /notice %}}

Bạn cũng có thể tự tái hiện tấn công brute force bằng tay: trên trang đăng nhập, nhập sai mật khẩu **5 lần trong 60 giây** từ cùng một IP.

#### 2. Kiểm tra cảnh báo Telegram

Trong vài giây, bot Telegram sẽ gửi một tin nhắn cho mỗi luật được kích hoạt: `BRUTE_FORCE_DETECTED` (cả hai chế độ), cùng `SQL_INJECTION` và `MFA_BYPASS_ATTEMPT` (chế độ `logs`). Mỗi tin là một tin nhắn HTML ngắn gồm mức độ, luật, IP nguồn, tài khoản bị nhắm tới và thời gian theo UTC+7.

{{% notice info %}}
Mỗi sự cố chỉ được báo một lần, kể cả khi kẻ tấn công tiếp tục. Mọi giá trị do kẻ tấn công nhập (tên đăng nhập, chuỗi tìm kiếm) đều được escape HTML trước khi gửi, nên một payload như `<script>` không thể làm hỏng hay giả mạo tin nhắn.
{{% /notice %}}

#### 3. Kiểm tra email cảnh báo

Mở hộp thư nhận cảnh báo. Bạn sẽ thấy email từ **LogSentinel Alerts** (Amazon SNS) với cùng các sự cố, kèm nhiều chi tiết hơn.

#### 4. Kiểm tra bản ghi sự cố trong DynamoDB

1. Mở **DynamoDB console → Tables →** bảng sự cố **→ Explore table items**.
2. Bạn sẽ thấy một item cho mỗi sự cố (luật, mức độ, IP nguồn, thời điểm) và một item `BLOCKED_IP#<attacker-ip>`.
3. Mở item `BLOCKED_IP#...` và kiểm tra thuộc tính `ttl`. Giá trị này được đặt sau 24 giờ, nên DynamoDB sẽ tự gỡ khóa.

![Các item trong DynamoDB](/images/5-Workshop/5.5-Attack-simulation/dynamodb-items.png)

#### 5. Xác nhận ứng dụng web chặn kẻ tấn công

Từ máy tấn công, mở bất kỳ trang nào của website. Ứng dụng web giờ trả về **HTTP 403**:

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://<CLOUDFRONT_DOMAIN>/
# 403
```

Ứng dụng web giữ danh sách chặn trong bộ nhớ đệm, nên việc chặn một loạt request dồn dập không tạo ra một loạt lần đọc DynamoDB.

#### 6. (Tùy chọn) Xem log của Detector

Mở **CloudWatch → Log groups →** log group của hàm Detector (`/aws/lambda/<DetectorFunctionName>`) để xem từng lần gọi và luật đã khớp.

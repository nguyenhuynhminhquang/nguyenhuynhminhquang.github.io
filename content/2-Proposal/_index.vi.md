---
title: "Bản đề xuất"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# LogSentinel
## Hệ thống giám sát log tập trung (SIEM) và phản ứng tự động (SOAR) trên AWS cho doanh nghiệp vừa và nhỏ

### 1. Tóm tắt điều hành

**LogSentinel** là hệ thống giám sát log tập trung (SIEM) và phản ứng tự động (SOAR) chạy trên AWS, dành cho doanh nghiệp vừa và nhỏ không có Trung tâm điều hành an ninh (SOC) riêng. LogSentinel đọc hai nguồn log: log của ứng dụng web và log hoạt động của tài khoản AWS (CloudTrail). Từ đó, hệ thống phát hiện tấn công, tự động khóa địa chỉ IP của kẻ tấn công và báo cho quản trị viên qua email, Telegram và trang quản trị web (**SOC Console**).

Việc phát hiện dựa trên **20 luật cố định** (7 luật cho log ứng dụng web, 13 luật cho CloudTrail) cùng **7 cảnh báo quản trị** (6 cảnh báo phân quyền và 1 cảnh báo phiên đăng nhập). IP tấn công bị khóa 24 giờ ở ba lớp: trong ứng dụng web, trong Lambda Detector và tại AWS WAF. Cảnh báo ngắn gọn, dễ đọc, hiển thị theo giờ Việt Nam (UTC+7) và tới điện thoại quản trị viên trong vài giây. Một **trợ lý AI chỉ đọc** (OpenAI) giúp người không chuyên hiểu từng sự cố. AI không thể thay đổi bất cứ thứ gì trong hệ thống.

Toàn bộ hạ tầng được định nghĩa bằng **AWS CDK (Python)** và triển khai tại Region Singapore (`ap-southeast-1`). Ở chế độ edge (CloudFront và WAF), chi phí ước tính khoảng **28–30 USD mỗi tháng**.

### 2. Tuyên bố vấn đề

#### Vấn đề là gì?

Doanh nghiệp nhỏ thường chỉ biết mình bị tấn công khi thiệt hại đã xảy ra. Log luôn có sẵn, nhưng đó là văn bản thô không ai đọc hằng ngày. Các dịch vụ bảo mật chuyên dụng như Amazon GuardDuty và AWS Security Hub rất mạnh, nhưng cần nhân sự có chuyên môn để cấu hình và diễn giải, và chi phí là gánh nặng với công ty nhỏ.

Trong khi đó, các kiểu tấn công phổ biến nhất đều để lại dấu vết rõ ràng, dễ nhận ra trong hai nguồn log:

| Mục tiêu | Tấn công | Dấu vết trong log |
|---|---|---|
| Ứng dụng web | Dò mật khẩu (nhanh, chậm, phân tán qua nhiều IP) | Nhiều sự kiện `FAILED_LOGIN` lặp lại |
| | Vượt 2FA | Đúng mật khẩu, nhập sai mã TOTP nhiều lần |
| | SQL injection, path traversal | Payload độc hại trong query string hoặc trường form |
| | Quét đường dẫn (`/.env`, `/wp-admin`...) | Nhiều phản hồi 404 từ một IP |
| Tài khoản AWS | Đăng nhập root, dò mật khẩu console, đăng nhập không có MFA | Sự kiện CloudTrail `ConsoleLogin` |
| | Vô hiệu hóa lớp phòng thủ | `StopLogging`, `DeleteTrail`, `DeactivateMFADevice`, `ScheduleKeyDeletion`, `DisableKey` |
| | Leo thang đặc quyền IAM | `AttachUserPolicy` với `AdministratorAccess`, `CreateAccessKey`, `UpdateAssumeRolePolicy`... |

**Yêu cầu.** Giải pháp phải:

1. Phát hiện các tấn công này trong vài giây, không cần người ngồi đọc log.
2. Phản ứng tự động, kể cả ban đêm, bằng cách chặn kẻ tấn công trước khi tới máy chủ.
3. Cảnh báo quản trị viên trên điện thoại, ở dạng người không chuyên cũng đọc được.
4. Cho phép analyst điều tra toàn bộ lịch sử sau đó.
5. Giữ chi phí hằng tháng thấp, dễ dự đoán, và giới hạn chi phí mà kẻ tấn công có thể đẩy lên ("Denial of Wallet").
6. Giữ việc phát hiện và khóa IP có tính tất định: AI chỉ được giải thích sự cố, không bao giờ được hành động.

#### Giải pháp

LogSentinel tự động hóa toàn bộ chuỗi **thu thập → phát hiện → phản ứng → cảnh báo → điều tra**:

- **Thu thập:** CloudWatch Agent gửi log ứng dụng web về CloudWatch Logs. CloudTrail (đa Region, mã hóa KMS, có kiểm tra toàn vẹn file log) đẩy hoạt động tài khoản về CloudWatch Logs và lưu file gốc trên S3.
- **Phát hiện:** subscription filter chuyển log tới Lambda Detector ngay khi log đến. Detector chạy 20 luật phát hiện.
- **Phản ứng:** sự cố được ghi vào DynamoDB, IP tấn công bị khóa 24 giờ. Lambda WafSync đồng bộ danh sách chặn lên AWS WAF mỗi phút, nên IP bị khóa bị chặn ngay tại CloudFront.
- **Cảnh báo:** email qua Amazon SNS, tin nhắn qua bot Telegram, và SOC Console tự làm mới mỗi 15 giây.
- **Điều tra:** Amazon Athena chạy SQL trực tiếp trên log CloudTrail trong S3, và trợ lý AI giải thích sự cố bằng ngôn ngữ dễ hiểu.

Việc phát hiện và khóa IP hoàn toàn dựa trên luật cố định, không phụ thuộc AI. AI chỉ đọc dữ liệu và hướng dẫn người dùng tự thao tác.

#### Lợi ích và hiệu quả đầu tư

- **Phát hiện sớm:** quản trị viên được báo trong vài giây, thay vì phát hiện tấn công sau nhiều ngày hay nhiều tuần.
- **Phản ứng không cần người trực:** IP tấn công bị chặn tự động ở biên mạng, kể cả lúc nửa đêm.
- **Chi phí thấp, dễ dự đoán:** khoảng 28–30 USD/tháng ở chế độ edge và 7–17 USD/tháng ở chế độ trực tiếp. Con số này thấp hơn nhiều so với thuê nhân sự SOC hoặc khắc phục một vụ rò rỉ dữ liệu.
- **Người không chuyên dùng được:** cảnh báo ngắn gọn, dễ đọc theo giờ địa phương, kèm trợ lý AI giải thích từng sự cố bằng ngôn ngữ dễ hiểu.
- **Tái sử dụng được:** vì hạ tầng viết bằng CDK, có thể triển khai lại sang tài khoản AWS khác chỉ với một lệnh `cdk deploy`.

### 3. Kiến trúc giải pháp

LogSentinel kết hợp một máy EC2 chạy ứng dụng web (Nginx + Flask) với lớp xử lý serverless (CloudWatch Logs, Lambda, DynamoDB, SNS, EventBridge). Lớp biên gồm CloudFront và AWS WAF. Lớp điều tra gồm S3, Athena và Glue Data Catalog. Các số trên sơ đồ khớp với các bước trong phần *Luồng hoạt động* bên dưới.

![LogSentinel Architecture](/images/2-Proposal/logsentinel-architecture.png)

#### Các dịch vụ AWS sử dụng

| Nhóm | Dịch vụ | Vai trò |
|---|---|---|
| Biên | **Amazon CloudFront** | Điểm vào HTTPS duy nhất cho người dùng. |
| | **AWS WAF** (`us-east-1`) | Web ACL `LogSentinel-Edge` gồm 5 rule: chặn IP set của LogSentinel, giới hạn tốc độ theo từng IP (trang đăng nhập: 100 request / 5 phút; mọi đường dẫn: 2.000 request / 5 phút), và hai rule group do AWS quản lý (Amazon IP reputation list, Known bad inputs). Rule thứ sáu tùy chọn (`console_cidrs`) chỉ cho các dải IP được liệt kê mở Console. |
| Tính toán | **Amazon EC2** + Elastic IP | Chạy Nginx và Flask (ứng dụng web mẫu và SOC Console) trong public subnet của VPC mặc định. |
| | **AWS Lambda** | Detector (chạy 20 luật), WafSync (đồng bộ danh sách chặn), Governance (đổi vai trò người dùng). |
| Danh tính | **Amazon Cognito** | Đăng ký, xác minh email, đặt lại mật khẩu, 2FA TOTP, ba vai trò. |
| | **AWS IAM** | Mỗi hàm Lambda và máy EC2 có role riêng theo nguyên tắc đặc quyền tối thiểu. |
| Thu thập log | **Amazon CloudWatch Logs** + CloudWatch Agent | Nhận log ứng dụng web và CloudTrail, có subscription filter tới Detector. |
| | **AWS CloudTrail** | Ghi lại mọi hoạt động quản trị trong tài khoản AWS (đa Region, KMS, kiểm tra toàn vẹn file). |
| Lưu trữ | **Amazon DynamoDB** | Bảng sự cố (KMS, TTL 30 ngày), danh sách IP bị khóa, phiếu bầu đổi vai trò, bộ đếm câu hỏi AI. |
| | **Amazon S3** | Lưu log CloudTrail gốc (lifecycle 30 ngày) và kết quả Athena. |
| Điều tra | **Amazon Athena** + **AWS Glue Data Catalog** | Truy vấn SQL trên log CloudTrail, giới hạn quét 1 GB mỗi truy vấn. |
| Điều phối | **Amazon EventBridge** | Kích hoạt WafSync mỗi phút. |
| Thông báo | **Amazon SNS** | Gửi email cảnh báo sự cố và cảnh báo vận hành. |
| Giám sát | **Amazon CloudWatch Alarms**, **CloudWatch Dashboard**, **AWS Budgets** | 4 alarm (lỗi Detector, lỗi WafSync, giả mạo CloudTrail, sự cố web nghiêm trọng); dashboard `LogSentinel-Overview` (sự cố theo mức độ, trạng thái alarm, sự cố mới nhất, số lần gọi và lỗi của Lambda); cảnh báo ngân sách hằng tháng. |
| Bảo mật | **AWS KMS**, **AWS Secrets Manager**, **AWS Systems Manager Session Manager** | Mã hóa dữ liệu, lưu token và API key, quản trị máy chủ mà không cần mở cổng 22. |
| Hạ tầng dưới dạng mã | **AWS CDK (Python)** | Định nghĩa và triển khai mọi tài nguyên. |

Dịch vụ bên ngoài: **Telegram Bot API** (cảnh báo) và **OpenAI API** (trợ lý giải thích sự cố, `store=False`).

#### Thiết kế thành phần

- **Lớp biên (CloudFront + WAF):** chặn IP bị khóa và giới hạn tốc độ trước khi request tới máy chủ. Hai rule group do AWS quản lý bổ sung lớp bảo vệ không cần bảo trì: Amazon IP reputation list (IP đã biết là bot hoặc nguồn tấn công) và Known bad inputs (ví dụ payload khai thác Log4j/JNDI). Security group của EC2 chỉ nhận request từ CloudFront managed prefix list, và request phải mang một header bí mật, nhờ đó không ai gọi thẳng vào IP của máy được.
- **Ứng dụng web và SOC Console (EC2):** Nginx đứng trước Flask. Console hiển thị sự cố, thống kê 24 giờ / 7 ngày / 30 ngày và danh sách IP bị khóa (quản trị viên có nút gỡ khóa). Console trả HTTP 403 cho mọi IP đang bị khóa. Ứng dụng web khóa IP tấn công ngay tại chỗ (khóa tạm 60 giây), sau đó Detector xác nhận khóa 24 giờ. Mỗi phiên gắn với IP lúc đăng nhập: nếu cookie phiên được dùng từ IP khác, Console phát cảnh báo `SESSION_IP_CHANGED` và đăng xuất phiên đó.
- **Danh tính và phân quyền (Cognito + Lambda Governance):** ba vai trò Pending, Viewer và Admin. Admin bắt buộc bật 2FA. Mọi thay đổi vai trò đều chạy trong Lambda Governance; máy EC2 không có quyền ghi vào Cognito, nên máy chủ web bị chiếm cũng không tự thăng mình lên Admin được. Trang Roles yêu cầu mã PIN riêng 6 chữ số; nhập sai 5 lần sẽ bị khóa 15 phút. Thăng hoặc giáng chức Admin cần đa số Admin bỏ phiếu (ít nhất 2 phiếu), vô hiệu hóa tài khoản cần hai người duyệt, và hệ thống luôn giữ ít nhất hai Admin.
- **Detector (Lambda):** 7 luật cho ứng dụng web và 13 luật cho CloudTrail, liệt kê đầy đủ ở phần *Luật phát hiện* bên dưới. Dải IP của quản trị viên (`admin_cidr`) không bao giờ bị khóa, nên quản trị viên không tự khóa mình được.
- **Đồng bộ chặn ở biên (EventBridge + Lambda WafSync):** mỗi phút đọc các item `BLOCKED_IP#<ip>` trong DynamoDB và cập nhật WAF IP set.
- **Cảnh báo (SNS + Telegram):** email chi tiết và tin nhắn HTML ngắn. Mọi giá trị do kẻ tấn công nhập vào đều được escape, và mỗi sự cố chỉ báo một lần.
- **Trợ lý AI (OpenAI, chỉ đọc):** gửi câu hỏi kèm tối đa 10 sự cố liên quan. Email được che, chuỗi dài bị cắt bớt, và dữ liệu log được tách riêng để chặn prompt injection giấu trong log. Mỗi người dùng hỏi tối đa 30 câu mỗi ngày.
- **Điều tra (S3 + Athena + Glue):** 5 truy vấn mẫu chỉ đọc. Athena ghi kết quả vào prefix `athena-results/` trong cùng bucket.

#### Luật phát hiện

**Luật cho ứng dụng web (7).** IP tấn công bị khóa 24 giờ, trừ khi có ghi chú khác.

| Luật | Mức độ | Điều kiện | Hành động |
|---|---|---|---|
| `BRUTE_FORCE_DETECTED` | HIGH | 5 lần đăng nhập sai từ một IP trong 60 giây | Cảnh báo + khóa |
| `SLOW_BRUTE_FORCE` | HIGH | 20 lần đăng nhập sai từ một IP trong 1 giờ (né cửa sổ 60 giây) | Cảnh báo + khóa |
| `ACCOUNT_UNDER_ATTACK` | HIGH | 10 lần đăng nhập sai vào một tài khoản trong 5 phút, từ bất kỳ số IP nào | Chỉ cảnh báo (không có một IP cụ thể để chặn) |
| `LOGIN_FAILURE_SPIKE` | HIGH | Hơn 50 lần đăng nhập sai trên toàn hệ thống trong 5 phút (credential stuffing) | Chỉ cảnh báo |
| `SQL_INJECTION` | CRITICAL | Ứng dụng web phát hiện payload SQL injection hoặc path traversal | Cảnh báo + khóa |
| `MFA_BYPASS_ATTEMPT` | CRITICAL | 5 lần nhập sai mã TOTP sau khi đúng mật khẩu, trong 60 giây | Cảnh báo + khóa |
| `SCAN_DETECTED` | HIGH | 30 request tới đường dẫn không tồn tại từ một IP trong 60 giây | Cảnh báo + khóa |

**Luật cho CloudTrail (13).** Chỉ cảnh báo: IP nguồn trong CloudTrail có thể là endpoint dịch vụ AWS, nên hệ thống không khóa theo các IP này.

| Luật | Mức độ | Kích hoạt khi |
|---|---|---|
| `ROOT_ACCOUNT_LOGIN` | CRITICAL | Bất kỳ lần đăng nhập console bằng root nào, thành công hay không (CIS AWS 1.7) |
| `CONSOLE_BRUTE_FORCE` | HIGH | 5 lần đăng nhập console thất bại từ một IP trong 5 phút |
| `CONSOLE_LOGIN_NO_MFA` | HIGH | Đăng nhập console thành công mà không có MFA |
| `MFA_TAMPERING` | CRITICAL | `DeactivateMFADevice`, `DeleteVirtualMFADevice` |
| `CLOUDTRAIL_TAMPERING` | CRITICAL | `StopLogging`, `DeleteTrail` |
| `KMS_KEY_TAMPERING` | CRITICAL | `ScheduleKeyDeletion`, `DisableKey` (sẽ làm "mù" bảng sự cố và trail đã mã hóa) |
| `IAM_ACCESS_KEY_CREATED` | HIGH | `CreateAccessKey` |
| `IAM_POLICY_ATTACHED` | HIGH / CRITICAL | `Attach{User,Role,Group}Policy`; CRITICAL khi policy là `AdministratorAccess` |
| `IAM_INLINE_POLICY_PUT` | HIGH | `Put{User,Role,Group}Policy` |
| `IAM_POLICY_VERSION_CREATED` | HIGH | `CreatePolicyVersion` (viết lại một policy đang được gắn) |
| `IAM_TRUST_POLICY_CHANGED` | HIGH | `UpdateAssumeRolePolicy` (cho principal bên ngoài assume role) |
| `IAM_LOGIN_PROFILE_CHANGED` | HIGH | `CreateLoginProfile`, `UpdateLoginProfile` |
| `IAM_USER_ADDED_TO_GROUP` | HIGH | `AddUserToGroup` |

**Cảnh báo quản trị (7, HIGH, không bao giờ khóa).** Sáu sự kiện phân quyền là `ADMIN_ROLE_CHANGED`, `USER_DISABLED`, `ADMIN_PIN_LOCKED`, `ADMIN_PIN_RESET`, `ROLE_REQUEST_CREATED` và `ROLE_CHANGE_FAILED`. Cảnh báo thứ bảy, `SESSION_IP_CHANGED`, kích hoạt khi cookie phiên được dùng từ IP khác IP lúc đăng nhập; Console sẽ đăng xuất phiên đó.

Bộ đếm dùng atomic conditional update của DynamoDB, nên vẫn đúng khi nhiều lần gọi Detector chạy song song. Mỗi ngưỡng chỉ kích hoạt đúng một lần trong mỗi cửa sổ thời gian, nên một đợt tấn công dài chỉ tạo một cảnh báo thay vì hàng trăm.

#### Luồng hoạt động

1. **Truy cập:** người dùng vào ứng dụng web qua CloudFront bằng HTTPS. AWS WAF gắn với CloudFront chặn IP bị khóa, lưu lượng dồn dập và các đầu vào độc hại đã biết trước khi chúng tới máy chủ.
2. **Tới máy chủ:** CloudFront chuyển các request hợp lệ qua Internet Gateway tới Elastic IP của máy EC2 (public subnet của VPC mặc định, `ap-southeast-1a`). Security group chỉ nhận CloudFront, và Nginx kiểm tra header bí mật trước khi chuyển request cho Flask, nơi phục vụ ứng dụng web mẫu và SOC Console.
3. **Đăng nhập và phân quyền:** ứng dụng web đăng nhập người dùng bằng Cognito (2FA TOTP). Yêu cầu đổi vai trò được gửi tới Lambda Governance, Lambda này cập nhật Cognito và lưu phiếu bầu trong DynamoDB; bản thân máy EC2 không ghi được vào Cognito.
4. **Thu thập log:** ứng dụng web ghi một dòng JSON cho mỗi sự kiện bảo mật (`FAILED_LOGIN`, `MFA_FAILED`, `SQL_INJECTION`, `NOT_FOUND`, sự kiện phân quyền...), và CloudWatch Agent trên EC2 gửi chúng về `/logsentinel/sample-app`. CloudTrail ghi mọi lệnh gọi API quản trị và đẩy về `/logsentinel/cloudtrail` (cả hai nằm trong ô *Monitoring and Cost*).
5. **Phát hiện:** subscription filter gọi Lambda Detector cho mỗi lô sự kiện log mới. Detector phân tích từng sự kiện, cập nhật bộ đếm theo cửa sổ thời gian và áp dụng 20 luật.
6. **Ghi sự cố và khóa IP:** Detector ghi sự cố vào DynamoDB (KMS, TTL 30 ngày) và, với tấn công web, ghi thêm item `BLOCKED_IP#<ip>` với TTL 24 giờ. Ở request tiếp theo từ IP đó, ứng dụng web kiểm tra danh sách chặn (bộ nhớ đệm, kiểm tra lại mỗi 60 giây) và trả HTTP 403 `Access Denied by SOAR Active Defense`. IP sạch chỉ được lưu trong cache 5 giây, nên một IP vừa bị Detector khóa sẽ bị ứng dụng web chặn trong tối đa khoảng 5 giây.
7. **Cảnh báo email:** Detector gửi cảnh báo lên Amazon SNS, SNS gửi email cho quản trị viên.
8. **Cảnh báo Telegram:** Detector gửi tin nhắn HTML ngắn (mức độ, luật, IP, tài khoản, thời gian theo UTC+7) cho quản trị viên qua Telegram Bot API.
9. **Đồng bộ chặn ở biên:** EventBridge kích hoạt Lambda WafSync mỗi phút. WafSync đọc danh sách IP bị khóa trong DynamoDB và cập nhật WAF IP set, nên IP bị khóa bị chặn ngay tại CloudFront.
10. **SOC Console:** ứng dụng web đọc sự cố, thống kê và danh sách IP bị khóa từ DynamoDB, và chỉ ghi một số item cụ thể (gỡ khóa IP, thu hồi phiên, đếm câu hỏi AI). Khi Admin gỡ khóa một IP, lần chạy WafSync kế tiếp sẽ xóa IP đó khỏi WAF.
11. **Trợ lý AI:** nút "Ask AI" cạnh mỗi sự cố gửi câu hỏi kèm tối đa 10 sự cố liên quan tới OpenAI qua HTTPS thông qua Internet Gateway; lưu lượng đi ra chỉ qua cổng 443. Trợ lý giải thích và gợi ý các bước, nhưng không thể hành động.
12. **Lưu trữ:** CloudTrail ghi file log gốc vào S3 với lifecycle 30 ngày.
13. **Điều tra:** analyst truy vấn log CloudTrail trong S3 bằng Athena trong workgroup `logsentinel` (giới hạn quét 1 GB); Glue Data Catalog chỉ giữ định nghĩa bảng.

**Tự giám sát** (không đánh số trên sơ đồ): CloudWatch Alarms (lỗi Detector, lỗi WafSync, giả mạo CloudTrail, sự cố web nghiêm trọng) và AWS Budgets (80% thực tế, 100% dự báo) gửi email cho quản trị viên qua SNS khi chính hệ thống gặp lỗi hoặc chi phí tăng, và dashboard `LogSentinel-Overview` cho thấy tình trạng của cả pipeline trong một màn hình.

**Ví dụ: một đợt brute force từ đầu đến cuối**

| Thời điểm | Sự kiện |
|---|---|
| t = 0 s | Kẻ tấn công gửi 5 mật khẩu sai tới `/login` trong vài giây |
| ≈ 0 s | Ứng dụng web ghi 5 sự kiện `FAILED_LOGIN` và khóa IP tại chỗ (tạm thời) |
| ≈ 2–5 s | Detector chạm ngưỡng → `BRUTE_FORCE_DETECTED`, `BLOCKED_IP#<ip>`, email SNS, tin nhắn Telegram |
| request kế tiếp | Ứng dụng web trả HTTP 403 |
| ≤ 60 s | WafSync thêm `<ip>/32` vào WAF IP set; từ đây CloudFront chặn IP trước khi tới EC2 |
| 24 h | DynamoDB TTL làm hết hạn khóa; lần chạy WafSync kế tiếp xóa IP khỏi WAF |

### 4. Đánh giá theo AWS Well-Architected

Phần này đánh giá kiến trúc theo các trụ cột của AWS Well-Architected Framework. Với mỗi trụ cột, phần này liệt kê các quyết định thiết kế đã triển khai và các điểm còn thiếu, kèm cách xử lý.

#### 4.1 Vận hành xuất sắc (Operational Excellence)

| Quyết định thiết kế | Triển khai |
|---|---|
| Hạ tầng dưới dạng mã | Mọi tài nguyên định nghĩa bằng AWS CDK (Python). Có thể triển khai lại toàn bộ hệ thống sang tài khoản khác bằng `cdk deploy`, và gỡ bằng `cdk destroy`. |
| Chế độ triển khai cấu hình được | Context flag (ví dụ `enable_edge`, `static_ip`, `admin_cidr`, `chat_model`; danh sách đầy đủ ở mục 5) chuyển giữa chế độ trực tiếp và chế độ edge mà không cần sửa mã. |
| Kiểm thử trước mỗi lần triển khai | 873 test tự động (197 test là kịch bản red-team) chạy trước mỗi lần triển khai. Luật phát hiện được viết theo hướng test trước (TDD). |
| Quan sát chính hệ thống | Bốn CloudWatch Alarm kích hoạt khi Detector hoặc WafSync lỗi, khi CloudTrail bị giả mạo, hoặc khi có sự cố web nghiêm trọng. Detector đẩy số liệu sự cố (định dạng CloudWatch embedded metric), hiển thị cùng trạng thái alarm và các sự cố mới nhất trên dashboard `LogSentinel-Overview`. Log của Lambda được giữ trong CloudWatch Logs. |
| Hợp đồng định dạng log cố định | Ứng dụng web và Detector dùng chung một định dạng log đã định nghĩa, nên thay đổi trong ứng dụng không âm thầm làm hỏng việc phát hiện. |
| Quản trị máy chủ an toàn | Session Manager thay cho SSH; không mở cổng 22, không phải quản lý key pair. |
| Quy trình được ghi lại | Kế hoạch dự phòng (mục 8) mô tả cách xử lý khi EC2, WAF/CloudFront hoặc OpenAI gặp sự cố, hoặc khi chi phí vượt ngân sách. Các điểm yếu đã biết được ghi lại bằng test `xfail`. |

#### 4.2 Bảo mật (Security)

| Lớp | Triển khai |
|---|---|
| Danh tính | Cognito với xác minh email và 2FA TOTP (bắt buộc với Admin). Ba vai trò (Pending, Viewer, Admin). Thay đổi vai trò đi qua Lambda Governance với bỏ phiếu đa số, hai người duyệt khi vô hiệu hóa tài khoản, và luôn giữ ít nhất hai Admin. |
| Đặc quyền tối thiểu | Mỗi hàm Lambda và máy EC2 có IAM role riêng. EC2 chỉ ghi được vào DynamoDB qua điều kiện `dynamodb:LeadingKeys` (xóa `BLOCKED_IP#`, `REVOKED_SESSION#`, `ADMIN_PIN#`, `CHAT_QUOTA#`), và không có quyền ghi Cognito, sửa WAF hay đọc secret Telegram. Mỗi role chỉ đọc được secret nó cần. |
| Phát hiện lạm dụng tài khoản | CloudTrail đa Region, mã hóa KMS, có kiểm tra toàn vẹn file log. 13 luật CloudTrail phát hiện đăng nhập root, dò mật khẩu console, đăng nhập không MFA, giả mạo CloudTrail và KMS, gỡ MFA và leo thang đặc quyền IAM. |
| Bảo vệ mạng | CloudFront là điểm vào duy nhất. WAF chặn IP bị khóa, giới hạn tốc độ trang đăng nhập và mọi đường dẫn, và áp dụng các rule group IP reputation và known bad inputs do AWS quản lý; rule tùy chọn `console_cidrs` chỉ cho các dải IP được liệt kê mở Console. Security group chỉ nhận CloudFront managed prefix list, và Nginx yêu cầu header bí mật. Lưu lượng đi ra chỉ qua cổng 443. |
| Bảo vệ máy chủ | Bắt buộc IMDSv2, ổ EBS mã hóa, sandbox systemd, tự động cài bản vá bảo mật. |
| Bảo vệ dữ liệu | DynamoDB và CloudTrail mã hóa bằng customer managed KMS key. Token và API key lưu trong Secrets Manager, không bao giờ nằm trong mã nguồn. |
| Bảo mật ứng dụng | Cookie `Secure`/`HttpOnly`/`SameSite=Strict`, CSRF token, CSP `default-src 'self'`, thu hồi phiên phía máy chủ khi đăng xuất, phiên gắn với IP lúc đăng nhập, PIN 6 chữ số riêng cho trang Roles (sai 5 lần khóa 15 phút), escape HTML các giá trị do kẻ tấn công nhập trong cảnh báo. |
| An toàn AI | Trợ lý chỉ đọc, không có tool, nhận tối đa 10 sự cố với email đã được che và chuỗi đã cắt bớt, coi dữ liệu log là nội dung không tin cậy, giới hạn 30 câu hỏi mỗi người mỗi ngày, và dùng `store=False`. Log hệ thống chỉ ghi việc có câu hỏi, không bao giờ ghi nội dung câu hỏi. |
| **Điểm còn thiếu** | Chặng CloudFront → EC2 dùng HTTP vì chưa có tên miền riêng. Rủi ro được giảm nhờ prefix list và header bí mật; hướng khắc phục là dùng tên miền riêng có chứng chỉ để mã hóa HTTPS đầu cuối. |

#### 4.3 Độ tin cậy (Reliability)

| Quyết định thiết kế | Triển khai |
|---|---|
| Việc phát hiện không phụ thuộc máy chủ web | CloudWatch Logs, Lambda, DynamoDB, SNS và EventBridge là dịch vụ được quản lý, serverless và Multi-AZ sẵn. Phát hiện và cảnh báo CloudTrail vẫn chạy khi EC2 bị tắt. |
| Dữ liệu bền vững | Sự cố lưu trong DynamoDB, log CloudTrail gốc lưu trong S3. Mất máy EC2 không làm mất dữ liệu sự cố. |
| Tự phục hồi trên máy chủ | `systemd` tự khởi động lại Nginx, Flask và CloudWatch Agent nếu bị dừng. Elastic IP giữ nguyên địa chỉ origin sau khi Stop/Start, nên CloudFront kết nối lại trong khoảng 10 giây. |
| Phát hiện lỗi | CloudWatch Alarms báo quản trị viên khi Detector hoặc WafSync gặp lỗi, nên lỗi không xảy ra trong im lặng. |
| Danh sách chặn tự sửa | Khóa tự hết hạn sau 24 giờ nhờ DynamoDB TTL; WafSync dựng lại WAF IP set từ DynamoDB mỗi phút, nên một lần chạy bị lỡ sẽ được lần sau sửa lại. |
| Dựng lại nhanh | Hạ tầng là mã; máy hỏng được thay bằng cách chạy lại `cdk deploy`. |
| **Điểm còn thiếu** | Ứng dụng web và SOC Console chạy trên một máy EC2 duy nhất ở một AZ (`ap-southeast-1a`), là điểm lỗi đơn của lớp web. Đây là đánh đổi chấp nhận được để giữ chi phí (khoảng 28–30 USD/tháng). Hướng nâng cấp là ALB với Auto Scaling group trên 2 AZ (khoảng 70 USD/tháng, mục 7). |

#### 4.4 Hiệu năng (Performance Efficiency)

| Quyết định thiết kế | Triển khai |
|---|---|
| Tài nguyên tính toán vừa đủ | Một máy `t3.micro` (burstable) đủ cho lưu lượng của doanh nghiệp nhỏ. Việc nặng (phát hiện, cảnh báo, đồng bộ chặn) chạy trên Lambda, không chạy trên máy chủ. |
| Hướng sự kiện, gần thời gian thực | Subscription filter đẩy từng sự kiện log tới Detector ngay khi đến, thay vì quét định kỳ. Lambda tự mở rộng theo số sự kiện log. |
| Chặn ở biên | WAF chặn IP bị khóa và lưu lượng dồn dập tại CloudFront, nên lưu lượng bị chặn không tiêu tốn tài nguyên EC2. |
| Bộ nhớ đệm | Ứng dụng web giữ danh sách chặn trong bộ nhớ đệm, nên kiểm tra mỗi request không cần đọc DynamoDB. |
| Truy vấn khi cần | Athena truy vấn log CloudTrail trực tiếp trên S3, không cần chạy hay nạp dữ liệu vào cơ sở dữ liệu. |
| Hướng mở rộng | Khi lưu lượng tăng, lớp web chuyển sang ALB với Auto Scaling; lớp serverless đã tự mở rộng mà không cần thay đổi. |

#### 4.5 Tối ưu chi phí (Cost Optimization)

| Quyết định thiết kế | Tác dụng |
|---|---|
| Serverless cho lớp xử lý | Lambda, DynamoDB, SNS, EventBridge, Cognito và Athena tính tiền theo mức dùng và nằm trong free tier khi lưu lượng thấp. |
| Không dùng NAT Gateway | Máy chủ nằm trong public subnet với lưu lượng đi ra chỉ qua cổng 443, tránh phí cố định theo giờ của NAT Gateway. |
| Hai chế độ triển khai | Chế độ trực tiếp khoảng 7–17 USD/tháng; chế độ edge (CloudFront và WAF) khoảng 28–30 USD/tháng và chỉ bật khi cần. |
| Tắt EC2 khi không dùng | Chạy máy 8 giờ/ngày giảm chế độ trực tiếp xuống khoảng 7–8 USD/tháng, trong khi phát hiện serverless vẫn chạy. |
| Vòng đời dữ liệu | Item DynamoDB hết hạn sau 30 ngày (TTL) và file CloudTrail trên S3 sau 30 ngày (lifecycle rule), nên dung lượng lưu trữ không tăng mãi. |
| Giới hạn chi phí biến đổi | Giới hạn quét 1 GB mỗi truy vấn Athena, 30 câu hỏi AI mỗi người mỗi ngày, giới hạn tốc độ ở Nginx và WAF. |
| Theo dõi chi phí | AWS Budgets gửi email khi chi phí thực tế đạt 80% và khi chi phí dự báo vượt 100% ngân sách. |

Bảng chi phí đầy đủ ở mục 7.

#### 4.6 Bền vững (Sustainability)

Trụ cột bền vững được ghi lại cho đầy đủ. Thiết kế dùng dịch vụ được quản lý và serverless chỉ chạy khi có việc, một máy chủ vừa đủ có thể tắt ngoài giờ làm việc, tự động xóa dữ liệu sau 30 ngày, và chặn lưu lượng độc hại ở biên trước khi nó tiêu tốn tài nguyên tính toán.

### 5. Triển khai kỹ thuật

#### Các giai đoạn triển khai

1. **Nghiên cứu và thiết kế kiến trúc:** tìm hiểu các kiểu tấn công phổ biến và cách chúng xuất hiện trong log, định nghĩa hợp đồng định dạng log giữa ứng dụng web và Detector, và vẽ sơ đồ kiến trúc.
2. **Ước tính chi phí và kiểm tra tính khả thi:** ước tính chi phí theo bảng giá Singapore, so sánh chế độ trực tiếp và chế độ edge, và chọn các phương án tiết kiệm (ví dụ không dùng NAT Gateway, chỉ chạy EC2 khi cần).
3. **Pipeline phát hiện cốt lõi:** CDK cho VPC, EC2, CloudWatch Logs, CloudTrail, Lambda Detector, DynamoDB, SNS và KMS. Luật phát hiện được viết theo hướng test trước (TDD).
4. **Phản ứng tự động và cảnh báo:** khóa IP 24 giờ, cảnh báo Telegram, Lambda WafSync, CloudFront và WAF.
5. **SOC Console, danh tính và trợ lý AI:** Cognito, Lambda Governance, Console và tích hợp OpenAI có kiểm soát.
6. **Điều tra, giám sát và gia cố:** Athena, CloudWatch Alarms, AWS Budgets, rà soát bảo mật, kiểm thử red-team và viết tài liệu.

#### Yêu cầu kỹ thuật

- **Hạ tầng:** AWS CDK v2 (Python), Region `ap-southeast-1`. AWS yêu cầu web ACL của WAF cho CloudFront phải tạo ở `us-east-1`. Hành vi được đặt bằng context flag lúc triển khai: `-c admin_cidr=<ip>/32` (dải IP quản trị, không bao giờ bị khóa), `-c alert_email=...` (cảnh báo SNS và ngân sách), `-c enable_edge=true` (CloudFront và WAF), `-c static_ip=true` (Elastic IP), `-c chat_model=...` (mô hình của trợ lý AI), `-c console_cidrs=<cidr,...>` (rule WAF tùy chọn: chỉ các dải này được mở Console), `-c monthly_budget_usd=...` (số tiền ngân sách, mặc định 20; đặt 0 để tắt), và `-c detector_max_concurrency=<n>` (giới hạn reserved concurrency của Detector, tùy chọn).
- **Máy chủ:** Amazon Linux 2023, Nginx, Flask, CloudWatch Agent. Bắt buộc IMDSv2 và mã hóa ổ EBS. Các dịch vụ chạy trong sandbox systemd, tự cài bản vá bảo mật, và chỉ được kết nối ra ngoài qua cổng 443.
- **Ứng dụng web:** cookie `Secure` / `HttpOnly` / `SameSite=Strict`, CSRF token, CSP `default-src 'self'`, và thu hồi phiên ngay khi đăng xuất.
- **Dữ liệu:** bảng DynamoDB mã hóa KMS và item hết hạn sau 30 ngày. Token Telegram, OpenAI API key và header bí mật của CloudFront lưu trong Secrets Manager.
- **Kiểm thử:** 873 test tự động (197 test là kịch bản red-team), chạy bằng `pytest` trước mỗi lần triển khai. Script `attack_sim.py` mô phỏng tấn công ở hai chế độ: `http` gửi lưu lượng brute force thật qua CloudFront, còn `logs` ghi sự kiện thử cho mọi luật web vào CloudWatch Logs. Bộ lọc SQL injection đã được thử với 41 kỹ thuật né tránh (0 lần lọt) và 28 truy vấn tìm kiếm bình thường (0 lần báo nhầm).
- **Mã nguồn:** [github.com/roseisred0-cell/log-sentinel](https://github.com/roseisred0-cell/log-sentinel)

| Đường dẫn | Nội dung |
|---|---|
| `app.py`, `log_sentinel/` | Ứng dụng CDK: stack chính, stack edge (`us-east-1`), CloudTrail + Athena |
| `lambda_src/` | Mã Lambda Detector và WafSync |
| `sample_app/` | Ứng dụng web Flask, SOC Console, Lambda Governance, trợ lý AI, cấu hình Nginx/systemd/CloudWatch Agent |
| `tests/unit/` | Bộ test, gồm cả các kịch bản red-team |
| `attack_sim.py`, `iam_tamper.py` | Script mô phỏng tấn công (web và tài khoản AWS) |
| `docs/` | `USER_GUIDE.md`, `LOG_CONVENTION.md` (hợp đồng log giữa ứng dụng web và Detector), `SECURITY_REVIEW.md` |

### 6. Tiến độ và cột mốc

Kỳ thực tập kéo dài 12 tuần, từ 14/09/2026 đến 14/12/2026. Dự án được làm song song với kế hoạch học hằng tuần ghi trong Worklog: nửa đầu tập trung học các dịch vụ AWS, kiến trúc được phác thảo ở buổi đánh giá giữa kỳ tuần 8, hệ thống được xây dựng trong tuần 9–11 và hoàn thiện ở tuần 12.

| Giai đoạn | Thời gian | Nội dung học (Worklog) | Cột mốc dự án |
|---|---|---|---|
| Nền tảng AWS | Tuần 1–4 | IAM, VPC, EC2, S3 | Làm quen với AWS Console, CLI và các dịch vụ cốt lõi. |
| Giám sát và dịch vụ dữ liệu | Tuần 5–7 | CloudWatch, Systems Manager, DynamoDB, API Gateway | Tìm ý tưởng dự án: các kiểu tấn công phổ biến và cách chúng xuất hiện trong log. |
| Thiết kế và ước tính | Tuần 8 | Cognito, đánh giá giữa kỳ | Phác thảo kiến trúc theo góp ý của mentor; định nghĩa quy ước log; ước tính chi phí lần đầu. |
| Phát hiện cốt lõi và phản ứng tự động | Tuần 9–10 | EventBridge, AWS WAF & Shield, Amazon Bedrock | Detector chạy luật web và CloudTrail; cảnh báo email và Telegram; khóa IP ba lớp với CloudFront + WAF và WafSync. |
| Console, danh tính, AI | Tuần 10–11 | Bedrock AgentCore | Đăng nhập Cognito và 2FA, Lambda Governance, SOC Console, trợ lý AI chỉ đọc. |
| Gia cố và báo cáo | Tuần 12 | Dự án cuối kỳ | Athena, CloudWatch Alarms, Budgets, kiểm thử red-team, đánh giá Well-Architected, tài liệu, workshop, thuyết trình cuối kỳ. |

### 7. Ước tính ngân sách

Ước tính theo bảng giá Singapore (`ap-southeast-1`) tháng 11/2026 với lưu lượng của doanh nghiệp nhỏ (vài nghìn request mỗi ngày, vài chục cảnh báo mỗi tháng), đã làm tròn và chưa gồm thuế.

| Chế độ triển khai | USD/tháng |
|---|---|
| Chế độ trực tiếp, máy chạy 24/7 | khoảng 17 |
| Chế độ trực tiếp, máy chạy 8 giờ/ngày | khoảng 7–8 |
| **Chế độ edge (CloudFront và WAF), như trong sơ đồ** | **khoảng 28–30** |
| Thiết kế 2 AZ trong tương lai (ALB + Auto Scaling với ít nhất 2 máy) | khoảng 70 |

#### Chi phí hạ tầng (chế độ edge)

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

Phần lớn chi phí đến từ WAF (khoảng 11 USD) và EC2 cùng địa chỉ IPv4 công khai (khoảng 13 USD). Tài khoản hiện chạy gói Free với AWS credit, nên số tiền thực trả trong suốt dự án là 0 USD. Chi phí trợ lý AI (OpenAI) được tính riêng theo token và bị giới hạn ở 30 câu hỏi mỗi người mỗi ngày.

#### Chi phí nâng cấp 2 AZ (chưa triển khai)

| Thêm vào chế độ edge | USD/tháng |
|---|---|
| Application Load Balancer (gồm 2 địa chỉ IPv4) | ~26 |
| Máy EC2 thứ hai + EBS + IPv4 | ~14 |
| **Tổng** | **~70** |

Tên miền `.net` riêng tốn thêm khoảng 15–17 USD/năm, cộng 0,50 USD/tháng cho hosted zone Route 53; chứng chỉ ACM miễn phí.

#### Rào chắn chống Denial of Wallet

| Yếu tố chi phí khi bị tấn công | Rào chắn |
|---|---|
| Lưu lượng dồn dập (nhận log CloudWatch ≈ 0,7 USD/GB, Lambda, ghi DynamoDB) | Giới hạn tốc độ ở Nginx và WAF; giới hạn concurrency của Detector (`detector_max_concurrency`, tùy chọn) |
| Đọc DynamoDB khi một IP gửi request dồn dập | Bộ nhớ đệm danh sách chặn: khoảng một lần đọc mỗi IP mỗi 5 giây cho mỗi worker (2 worker Gunicorn) với IP sạch, và mỗi 60 giây với IP đang bị khóa. Xoay vòng IP chỉ bị giới hạn về bộ nhớ (10.000 mục trong cache) và được chặn bởi giới hạn tốc độ của Nginx và WAF |
| Quét Athena (5 USD/TB) | Giới hạn 1 GB mỗi truy vấn trong workgroup |
| Token OpenAI | 30 câu hỏi mỗi người mỗi ngày (bộ đếm DynamoDB) |
| Tổng hóa đơn | AWS Budgets gửi email khi đạt 80% thực tế và 100% dự báo của ngân sách hằng tháng (mặc định 20 USD) |

Sau buổi thuyết trình cuối kỳ, `cdk destroy` gỡ mọi khoản phí định kỳ.

### 8. Đánh giá rủi ro

#### Ma trận rủi ro

| Rủi ro | Mức ảnh hưởng | Khả năng xảy ra |
|---|---|---|
| Máy EC2 hoặc AZ `ap-southeast-1a` gặp sự cố, làm ứng dụng web và Console ngừng hoạt động | Trung bình | Thấp |
| Người dùng hợp lệ dùng chung NAT với kẻ tấn công bị khóa nhầm | Trung bình | Trung bình |
| Kẻ tấn công xoay vòng IP để né khóa theo IP | Trung bình | Trung bình |
| Máy EC2 bị chiếm ghi sự kiện giả vào log group của chính nó | Trung bình | Thấp |
| Payload SQL injection mới vượt qua bộ lọc dựa trên mẫu | Cao | Trung bình |
| Tấn công làm tăng chi phí (Denial of Wallet) | Trung bình | Thấp |
| Prompt injection giấu trong log ảnh hưởng tới trợ lý AI | Thấp | Trung bình |
| Lộ token hoặc API key | Cao | Thấp |
| Chặng CloudFront → EC2 vẫn dùng HTTP vì chưa có tên miền riêng | Trung bình | Thấp |

#### Chiến lược giảm thiểu

- **Tính sẵn sàng:** phát hiện và cảnh báo là serverless, vẫn chạy khi EC2 bị tắt. `systemd` tự khởi động lại dịch vụ, và Elastic IP giữ nguyên địa chỉ.
- **Khóa nhầm:** khóa chỉ kéo dài 24 giờ, Admin có thể gỡ khóa ngay từ Console, và dải IP quản trị (`admin_cidr`) không bao giờ bị khóa.
- **Bộ lọc SQL injection:** đã thử với 41 kỹ thuật né tránh (0 lần lọt) và 28 truy vấn tìm kiếm bình thường (0 lần báo nhầm), với WAF và giới hạn tốc độ là các lớp bổ sung.
- **Chi phí:** giới hạn tốc độ, bộ nhớ đệm, giới hạn quét Athena, giới hạn câu hỏi AI, và AWS Budgets.
- **AI:** chỉ đọc, dữ liệu log được tách riêng, email được che, chuỗi bị cắt bớt, `store=False`.
- **Secret:** Secrets Manager, IAM đặc quyền tối thiểu, và Session Manager thay cho SSH.
- **Truy cập origin:** security group chỉ nhận CloudFront prefix list cùng header bí mật.

#### Kế hoạch dự phòng

- Nếu EC2 hỏng: chạy lại `cdk deploy` để dựng máy mới. Dữ liệu sự cố trong DynamoDB không bị ảnh hưởng.
- Nếu WAF hoặc CloudFront gặp sự cố: triển khai lại ở chế độ trực tiếp (bỏ `-c enable_edge=true`). Việc khóa IP trong ứng dụng web và Detector vẫn hoạt động.
- Nếu OpenAI không khả dụng: Console vẫn hoạt động đầy đủ; chỉ nút "Ask AI" bị tắt.
- Nếu chi phí vượt ngân sách: tắt EC2 ngoài giờ làm việc (khoảng 7–8 USD/tháng) hoặc `cdk destroy` các stack không cần thiết.

#### Hạn chế đã biết và hướng khắc phục

| Hạn chế | Giảm thiểu hiện tại | Hướng khắc phục |
|---|---|---|
| Chặng CloudFront → EC2 dùng HTTP (chưa có tên miền riêng) | Security group chỉ nhận prefix list + header bí mật ở origin | Tên miền riêng và chứng chỉ để có HTTPS đầu cuối |
| Ứng dụng web và Console chạy trên một máy EC2 ở một AZ | Phát hiện serverless vẫn chạy; systemd tự khởi động lại; Elastic IP; `cdk deploy` dựng lại | ALB + Auto Scaling trên 2 AZ (≈ 70 USD/tháng) |
| Khóa theo IP có thể bị né bằng cách xoay IP, và có thể khóa nhầm người dùng chung NAT | Luật theo tài khoản và toàn hệ thống (chỉ cảnh báo), 2FA, WAF IP reputation list, khóa hết hạn sau 24 h, gỡ khóa một chạm, phiên gắn với IP | Khóa tài khoản khi có `ACCOUNT_UNDER_ATTACK`; WAF CAPTCHA trên trang đăng nhập khi có spike |
| Bộ lọc SQL injection dựa trên mẫu có thể bỏ sót payload mới | Rule group WAF Known bad inputs, giới hạn tốc độ | Thêm rule set SQLi/OWASP do AWS quản lý |
| Máy EC2 bị chiếm có thể ghi sự kiện giả vào log group của chính nó | Role đặc quyền tối thiểu, `admin_cidr` không bao giờ bị khóa | Danh tính ghi log riêng / sự kiện có chữ ký |
| Chỉ giám sát ứng dụng web mẫu của chính nó, một tenant | — | Agent hoặc hợp đồng chuyển tiếp log cho ứng dụng của khách hàng; thiết kế multi-tenant |

Ba điểm yếu quan trọng nhất được ghi lại bằng test `xfail`, nên chúng luôn hiện ra trong mỗi lần chạy test.

### 9. Kết quả kỳ vọng

#### Cải tiến kỹ thuật

- Tấn công được phát hiện và cảnh báo trong vài giây. Đã kiểm chứng bằng `attack_sim.py logs`: các sự cố `BRUTE_FORCE_DETECTED`, `SQL_INJECTION` và `MFA_BYPASS_ATTEMPT` được ghi vào DynamoDB và cảnh báo qua email và Telegram, và IP thử `198.51.100.23` được thêm vào WAF IP set trong khoảng một phút. Đã kiểm chứng đầu cuối bằng `attack_sim.py http` từ một mạng nằm ngoài `admin_cidr`: sáu lần nhập sai mật khẩu gửi qua CloudFront kích hoạt `BRUTE_FORCE_DETECTED`, sau đó kẻ tấn công nhận `[OK] HTTP 403 - Access Denied by SOAR Active Defense`.
- Tự động khóa IP ở ba lớp; IP bị khóa bị chặn tại CloudFront trong khoảng một phút.
- 873 test tự động, trong đó có 197 kịch bản red-team. Ba điểm yếu đã biết được cố ý ghi lại bằng test `xfail`: giới hạn đăng ký chỉ tính theo IP (không có CAPTCHA), người dùng chung NAT với kẻ tấn công có thể bị khóa nhầm, và máy EC2 nếu bị chiếm có thể ghi sự kiện giả vào log group của chính nó.

#### Giá trị lâu dài

- Một bản thiết kế SIEM/SOAR chi phí thấp mà doanh nghiệp nhỏ có thể triển khai lại bằng CDK.
- Bước tiếp theo: thêm tên miền riêng để có HTTPS đầu cuối, mở rộng ra 2 AZ (ALB + Auto Scaling), hỗ trợ giám sát website của chính khách hàng, và hỗ trợ nhiều khách hàng (multi-tenant).

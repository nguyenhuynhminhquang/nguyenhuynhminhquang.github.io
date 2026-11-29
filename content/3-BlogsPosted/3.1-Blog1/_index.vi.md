---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Lộ API key lên GitHub lúc nửa đêm – Ai sẽ xoay vòng key?

### Tự động phát hiện và vô hiệu hóa thông tin xác thực bị lộ với AWS Health, Amazon GuardDuty và AWS Secrets Manager

**Đăng tại:** AWS Study Group VN (nhóm Facebook)  
**Ngày đăng:** 21/11/2026  
**Link:** [https://www.facebook.com/share/p/1DuCpT2rHV/](https://www.facebook.com/share/p/1DuCpT2rHV/)

![Phản ứng khi lộ key trên AWS – kiến trúc](/images/3-BlogsPosted/3.1-Blog1/architecture.png)

### Tóm tắt

11 giờ đêm thứ Sáu, một lập trình viên vội đẩy bản sửa lỗi lên repository công khai. File cấu hình vẫn còn một AWS access key. Đến sáng thứ Hai, tài khoản đang chạy rất nhiều máy mà không ai trong team tạo ra. Theo báo cáo *State of Secrets Sprawl 2026* của GitGuardian (The Hacker News đưa tin), năm 2025 có 29 triệu secret mới bị ghi cứng trong các commit công khai trên GitHub, tăng 34% so với năm trước.

Bài blog đặt câu hỏi: nếu key bị lộ, liệu có thể tự động khóa key, xoay vòng các secret liên quan và báo cho đội bảo mật, kể cả lúc nửa đêm? Bài viết hướng dẫn xây dựng luồng đó trên AWS với **AWS Health, Amazon GuardDuty, Amazon EventBridge, AWS Lambda và AWS Secrets Manager**.

### 1. Vấn đề

- Secret hiếm khi chỉ nằm một chỗ: mã nguồn, file `.env`, script triển khai và lịch sử Git. Xóa commit cũng không giúp được gì, vì các repository công khai bị quét liên tục.
- Key bị lộ còn hiệu lực rất lâu: GitGuardian phát hiện 64% secret được xác nhận còn hiệu lực vào năm 2022 vẫn dùng được bốn năm sau.
- AWS đã có hỗ trợ: khi phát hiện access key bị lộ, AWS gắn một quarantine policy vào IAM user, gửi thông báo AWS Health và email, và mở một support case. Nhưng AWS không vô hiệu hóa hoàn toàn key; phần còn lại là việc của chủ tài khoản.

Giải pháp đổi câu hỏi từ *"Key đã bị lộ chưa?"* thành *"Khi key bị lộ, bao lâu thì nó trở nên vô dụng?"*

### 2. Kiến trúc và thành phần

Giải pháp gồm ba phần: hai nguồn phát hiện, một hàm Lambda để phản ứng, và một kênh thông báo cho đội bảo mật.

| Dịch vụ | Vai trò |
|---|---|
| **AWS Health** | Phát sự kiện khi AWS phát hiện access key bị lộ công khai. |
| **Amazon GuardDuty** | Phát hiện việc dùng key bất thường, kể cả khi không ai biết key bị lộ ở đâu. |
| **Amazon EventBridge** | Nhận sự kiện từ cả hai nguồn và gọi Lambda. |
| **AWS Lambda** | Vô hiệu hóa access key, tra lịch sử sử dụng và kích hoạt xoay vòng secret. |
| **AWS Secrets Manager** | Lưu secret thay vì ghi cứng trong mã, và xoay vòng chúng bằng rotation function. |
| **AWS CloudTrail** | Cho biết key đã gọi những API nào. |
| **Amazon SNS** | Báo cho đội bảo mật. |

Giải pháp lấp khoảng trống trong cơ chế có sẵn của AWS chứ không thay thế nó. Trong một thử nghiệm của Unit 42 vào tháng 12/2025, AWS gắn policy `AWSCompromisedKeyQuarantineV3` chỉ 10 giây sau khi key bị đẩy lên repository công khai. Tuy nhiên, policy này chỉ chặn một danh sách hành động như `iam:CreateUser`, `ec2:RunInstances` hay `lambda:CreateFunction`; key vẫn dùng được cho các hành động nằm ngoài danh sách đó.

### 3. Luồng phát hiện, khóa và xoay vòng

1. **Hai đường vào, một phản ứng.** Hoặc key bị lộ công khai và AWS phát sự kiện AWS Health, hoặc key bị dùng đáng ngờ và GuardDuty tạo finding như `CredentialAccess:IAMUser/CompromisedCredentials` với mức độ High.
2. **EventBridge** khớp cả hai loại sự kiện và gọi một hàm Lambda.
3. **Khóa key:** Lambda chuyển access key sang **Inactive**. Key không bị xóa, nên có thể bật lại nếu cảnh báo là nhầm.
4. **Điều tra:** Lambda truy vấn CloudTrail để xem key đã gọi những API nào trong 24 giờ qua.
5. **Xoay vòng:** nếu thông tin xác thực liên quan được Secrets Manager quản lý, Lambda kích hoạt xoay vòng ngay thay vì chờ lịch.
6. **Thông báo:** Lambda gửi lên SNS topic thông tin key nào, user nào, đã bị khóa cách đây bao lâu và đã làm gì. Không ai phải thức dậy lúc nửa đêm để khóa key.

### 4. Kiểm soát truy cập và kiểm toán

- Một hàm có thể khóa access key của bất kỳ ai thì chính nó cũng là mục tiêu. IAM role của hàm chỉ nên cho phép bốn việc: đổi trạng thái access key, đọc CloudTrail, kích hoạt xoay vòng trong Secrets Manager, và gửi lên một SNS topic. Hàm không cần quyền sửa IAM policy.
- Đừng gỡ quarantine policy mà AWS gắn vào; chính mô tả của policy ghi *"Do NOT remove this policy"*. Việc Lambda khóa key là một lớp bổ sung, không phải lý do để bỏ lớp của AWS.
- Để xoay vòng, Secrets Manager cần quyền `lambda:InvokeFunction`. AWS khuyến nghị giới hạn quyền này bằng điều kiện `aws:SourceAccount` để tài khoản khác không gọi được hàm.
- CloudTrail ghi lại cả hai phía của sự cố: kẻ tấn công đã làm gì với key và Lambda đã khóa key lúc nào. Thông báo chỉ chứa ID của key và tên user, không bao giờ chứa secret.

### 5. Bắt đầu với sáu bước

1. Chuyển các secret đang ghi cứng vào AWS Secrets Manager và cho ứng dụng đọc chúng lúc chạy.
2. Bật Amazon GuardDuty và AWS CloudTrail ở mọi Region đang dùng.
3. Tạo một SNS topic và đăng ký email của đội bảo mật.
4. Viết hàm Lambda: khóa key, truy vấn CloudTrail, kích hoạt xoay vòng và gửi thông báo.
5. Tạo hai EventBridge rule: một cho sự kiện AWS Health về thông tin xác thực bị lộ, một cho các finding GuardDuty mức High.
6. Bật xoay vòng theo lịch cho các secret, rồi diễn tập với một access key thử nghiệm không có quyền gì.

### 6. Giới hạn

- AWS chỉ phát hiện key bị lộ ở các nguồn công khai mà AWS theo dõi. Key bị lộ trong chat nội bộ, repository riêng tư hay file log sẽ không tạo sự kiện AWS Health; chỉ GuardDuty bắt được chúng, khi key đã bị dùng.
- Tự động khóa key có thể làm hỏng các ứng dụng đang dùng key đó. Hãy bắt đầu ở chế độ chỉ cảnh báo và chỉ bật khóa cho các sự kiện chắc chắn nhất. Giải pháp mẫu của AWS Samples có một tham số để bật tự động hóa hoàn toàn.
- Xoay vòng không miễn phí: secret không phải thông tin đăng nhập cơ sở dữ liệu cần một rotation function tự viết, có thể truy cập cả Secrets Manager lẫn dịch vụ mà secret thuộc về. Secrets Manager cho phép xoay vòng dày nhất là bốn giờ một lần.
- GitHub push protection có lỗ hổng: theo Unit 42, tính năng này có thể bị bỏ qua với các lần push rất lớn, và khi một lần push chứa hơn năm secret thì nó chỉ hiện cảnh báo.
- Giải pháp chỉ xử lý thông tin xác thực AWS. API key của bên thứ ba (cổng thanh toán, dịch vụ AI) cần quy trình thu hồi riêng của nhà cung cấp.
- Đây là chữa cháy, không phải phòng cháy. Nguyên nhân gốc là access key dài hạn. Dùng IAM Identity Center cho người và IAM role cho ứng dụng thì sẽ không còn key dài hạn nào để lộ.

### Kết luận

Có công cụ quét secret không có nghĩa là phản ứng được khi secret bị lộ. Điều quan trọng là làm cho key bị lộ trở nên vô dụng trước khi có người dùng nó. Tự động khóa key và xoay vòng secret là giải pháp đáng cân nhắc với startup và các team nhỏ không có người trực. Hiệu quả thực tế phụ thuộc vào việc secret có nằm trong Secrets Manager hay không, rotation function đã được kiểm thử chưa, và team có dám để hệ thống tự khóa key hay không.

### Nguồn tham khảo trong bài

- [AWS re:Post – How AWS responds to exposed credentials and how you can protect your account](https://repost.aws/articles/ARoBXj63rWSt2Ww7XKlVV72g/how-aws-responds-to-exposed-credentials-and-how-you-can-protect-your-account)
- [Amazon GuardDuty User Guide – GuardDuty IAM finding types](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_finding-types-iam.html)
- [AWS Secrets Manager User Guide – Set up automatic rotation for non-database secrets](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotate-secrets_turn-on-for-other.html)
- [Unit 42 – From Exposure to Lockdown: How AWS Neutralizes Compromised IAM Credentials](https://unit42.paloaltonetworks.com/detecting-exposed-aws-iam-credentials/)

### Ảnh chụp bài đăng

![Bài đăng – phần 1](/images/3-BlogsPosted/3.1-Blog1/post-1.png)

![Bài đăng – phần 2](/images/3-BlogsPosted/3.1-Blog1/post-2.png)

![Bài đăng – phần 3](/images/3-BlogsPosted/3.1-Blog1/post-3.png)

![Bài đăng – phần 4](/images/3-BlogsPosted/3.1-Blog1/post-4.png)

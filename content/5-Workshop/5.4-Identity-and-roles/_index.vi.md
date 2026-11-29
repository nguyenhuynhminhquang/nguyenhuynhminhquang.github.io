---
title : "Đăng nhập, 2FA và quản trị vai trò"
date : 2024-01-01
weight : 4
chapter : false
pre : " <b> 5.4. </b> "
---

LogSentinel dùng **Amazon Cognito** để quản lý tài khoản và một hàm Lambda **Governance** cho mọi thay đổi vai trò. Máy EC2 **không có quyền ghi** vào Cognito, nên kể cả khi máy chủ web bị chiếm, kẻ tấn công cũng không thể tự thăng mình lên Admin.

| Vai trò | Quyền |
|---|---|
| **Pending** | Vai trò mặc định sau khi đăng ký. Không xem được dữ liệu nào. |
| **Viewer** | Chỉ đọc sự cố, thống kê và dùng trợ lý AI. |
| **Admin** | Mọi quyền của Viewer, cộng thêm gỡ khóa IP, thu hồi phiên và quản lý vai trò. Bắt buộc bật 2FA. |

#### 1. Tạo tài khoản đầu tiên

1. Mở URL CloudFront và chọn **Sign up**.
2. Nhập địa chỉ email và mật khẩu. Thanh đo độ mạnh cho biết mật khẩu mạnh đến đâu.
3. Nhập mã xác minh mà Cognito gửi qua email.
4. Đăng nhập. Tài khoản của bạn có vai trò **Pending**, nên Console sẽ báo bạn chờ được duyệt.

![Các group trong Cognito user pool](/images/5-Workshop/5.4-Identity-and-roles/cognito-user-pool.png)

#### 2. Khởi tạo hai Admin đầu tiên

Vì hệ thống luôn yêu cầu ít nhất hai Admin và ứng dụng web không ghi được vào Cognito, hai Admin đầu tiên do chủ tài khoản AWS chỉ định, bên ngoài ứng dụng web. Tạo tài khoản thứ hai theo cách tương tự, rồi thêm cả hai user vào group Admin:

```bash
USER_POOL_ID=<UserPoolId from the stack outputs>

aws cognito-idp admin-add-user-to-group --region ap-southeast-1 \
  --user-pool-id $USER_POOL_ID --username <admin1-email> --group-name <ADMIN_GROUP_NAME>

aws cognito-idp admin-add-user-to-group --region ap-southeast-1 \
  --user-pool-id $USER_POOL_ID --username <admin2-email> --group-name <ADMIN_GROUP_NAME>
```

#### 3. Bật 2FA TOTP

1. Đăng xuất rồi đăng nhập lại bằng tài khoản Admin. Console bắt buộc bạn thiết lập 2FA trước khi tiếp tục.
2. Quét mã QR bằng ứng dụng xác thực (Google Authenticator, Microsoft Authenticator, Authy).
3. Nhập mã 6 chữ số để hoàn tất.

![Cấu hình MFA trong Cognito](/images/5-Workshop/5.4-Identity-and-roles/cognito-mfa.png)

{{% notice info %}}
Các lần nhập sai mã OTP đều được ghi log. Nhập sai nhiều lần từ một IP sẽ kích hoạt luật `MFA_BYPASS_ATTEMPT`, bạn sẽ thử luật này ở mục 5.5.
{{% /notice %}}

#### 4. Duyệt một user qua Governance

1. Tạo tài khoản thứ ba (tài khoản này sẽ ở vai trò **Pending**).
2. Với vai trò Admin, mở **Roles** trong Console. Nhập **mã PIN phân quyền** riêng gồm 6 chữ số để mở khóa trang. Nhập sai 5 lần sẽ khóa trang trong 15 phút và phát cảnh báo `ADMIN_PIN_LOCKED`.
3. Đổi user thứ ba từ Pending sang **Viewer**. Yêu cầu được gửi tới Lambda Governance, Lambda này cập nhật Cognito.

#### 5. Thử các cơ chế bảo vệ của Governance

Thử các thao tác sau và quan sát cách Governance áp dụng quy tắc:

| Thao tác | Kết quả mong đợi |
|---|---|
| Một Admin tự thăng Viewer lên Admin | Yêu cầu được ghi nhận như một phiếu bầu và chờ; việc thăng chức cần **đa số** Admin, ít nhất 2 phiếu. |
| Admin thứ hai đồng ý với yêu cầu đó | Đạt đa số, user trở thành Admin. |
| Vô hiệu hóa một tài khoản | Cần **hai** Admin phê duyệt. |
| Giáng chức Admin đến mức chỉ còn một | Bị từ chối; hệ thống luôn giữ **ít nhất hai** Admin. |

Phiếu bầu được lưu trong DynamoDB. Bạn có thể xem chúng trong **DynamoDB console → Tables → Explore items**.

Mỗi bước quản trị cũng tạo ra một cảnh báo quản trị (HIGH, không bao giờ khóa IP), gửi tới Telegram, email và Console:

| Cảnh báo | Khi nào |
|---|---|
| `ROLE_REQUEST_CREATED` | Một yêu cầu đổi vai trò hoặc vô hiệu hóa tài khoản được tạo |
| `ADMIN_ROLE_CHANGED` | Một user được thăng hoặc giáng chức |
| `USER_DISABLED` | Một tài khoản bị vô hiệu hóa sau khi có hai người duyệt |
| `ROLE_CHANGE_FAILED` | Governance từ chối hoặc không áp dụng được một thay đổi |
| `ADMIN_PIN_LOCKED` | PIN của trang Roles bị khóa sau 5 lần nhập sai |
| `ADMIN_PIN_RESET` | PIN trang Roles của một Admin được đặt lại |

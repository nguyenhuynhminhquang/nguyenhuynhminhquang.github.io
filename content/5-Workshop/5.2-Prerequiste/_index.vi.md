---
title : "Chuẩn bị"
date : 2024-01-01
weight : 2
chapter : false
pre : " <b> 5.2. </b> "
---

#### 1. Tài khoản AWS và quyền

+ Một tài khoản AWS cho phép bạn tạo IAM role, tài nguyên VPC, EC2, Lambda, DynamoDB, CloudTrail, CloudFront, WAF, Cognito, KMS, Secrets Manager, Athena và Glue.
+ Một IAM user hoặc user IAM Identity Center có policy `AdministratorAccess`. CDK tạo nhiều IAM role cho stack, nên quyền hẹp hơn thường khiến việc triển khai thất bại.

{{% notice warning %}}
Không dùng **root user** cho workshop này. Thực tế, đăng nhập bằng root là một trong những sự kiện mà LogSentinel phát hiện.
{{% /notice %}}

![Quyền của IAM user](/images/5-Workshop/5.2-Prerequiste/iam-permissions.png)

#### 2. Công cụ trên máy của bạn

| Công cụ | Phiên bản | Lệnh kiểm tra |
|---|---|---|
| AWS CLI | v2 | `aws --version` |
| Node.js | 20 trở lên (CDK CLI yêu cầu) | `node --version` |
| AWS CDK CLI | v2 | `cdk --version` |
| Python | 3.12 | `python --version` |
| Git | bất kỳ | `git --version` |

Cài CDK CLI nếu chưa có:

```bash
npm install -g aws-cdk
```

Cấu hình thông tin xác thực và Region mặc định:

```bash
aws configure
# AWS Access Key ID:     <your key>
# AWS Secret Access Key: <your secret>
# Default region name:   ap-southeast-1
# Default output format: json

aws sts get-caller-identity
```

#### 3. Tải mã nguồn và cài đặt thư viện

```bash
git clone https://github.com/roseisred0-cell/log-sentinel.git logsentinel
cd logsentinel

python -m venv .venv
# Linux / macOS
source .venv/bin/activate
# Windows (PowerShell)
.venv\Scripts\Activate.ps1

pip install -r requirements.txt -r requirements-dev.txt
```

Chạy bộ test tự động trước khi triển khai. Mọi test đều phải đạt. Có ba test được báo là `xfailed`: chúng được cố ý dùng để ghi lại các điểm yếu đã biết và dự kiến sẽ thất bại.

```bash
python -m pytest -q
```

#### 4. Bootstrap CDK ở cả hai Region

LogSentinel triển khai phần lớn tài nguyên ở Singapore (`ap-southeast-1`). Web ACL của AWS WAF cho CloudFront phải được tạo ở N. Virginia (`us-east-1`), nên cần bootstrap cả hai Region:

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
cdk bootstrap aws://$ACCOUNT_ID/ap-southeast-1 aws://$ACCOUNT_ID/us-east-1
```

![Stack CDKToolkit](/images/5-Workshop/5.2-Prerequiste/cdk-bootstrap.png)

#### 5. Chuẩn bị bot Telegram

1. Trong Telegram, mở cuộc trò chuyện với **@BotFather**, gửi `/newbot` và làm theo hướng dẫn. Lưu lại **bot token** được trả về.
2. Gửi một tin nhắn bất kỳ cho bot mới.
3. Mở `https://api.telegram.org/bot<BOT_TOKEN>/getUpdates` trên trình duyệt và sao chép giá trị `chat.id`. Đây là **chat ID** của bạn.

{{% notice note %}}
Hãy giữ bot token như mật khẩu. Bạn sẽ lưu nó trong AWS Secrets Manager ở mục 5.3.2, không bao giờ lưu trong mã nguồn.
{{% /notice %}}

#### 6. Chuẩn bị OpenAI API key (tùy chọn)

Trợ lý AI trong SOC Console cần một OpenAI API key. Hãy tạo key trên trang quản lý của OpenAI platform và đặt giới hạn sử dụng hằng tháng ở đó. Nếu bỏ qua bước này, mọi thứ vẫn hoạt động, trừ nút "Ask AI".

#### 7. Tìm địa chỉ IP công khai của bạn

Dải IP của bạn được truyền vào stack dưới dạng `admin_cidr`. Các IP trong dải này **không bao giờ** bị khóa, nên bạn không thể tự khóa mình khỏi Console.

```bash
curl -s https://checkip.amazonaws.com
# Ví dụ kết quả: 203.0.113.25  ->  admin_cidr = 203.0.113.25/32
```

{{% notice warning %}}
Vì IP của bạn không bao giờ bị khóa, bạn phải chạy mô phỏng tấn công ở mục 5.5 từ một địa chỉ IP **khác** (ví dụ điểm phát Wi-Fi từ điện thoại hoặc một máy EC2 tạm thời). Nếu không, tấn công vẫn được phát hiện nhưng IP sẽ không bị khóa.
{{% /notice %}}

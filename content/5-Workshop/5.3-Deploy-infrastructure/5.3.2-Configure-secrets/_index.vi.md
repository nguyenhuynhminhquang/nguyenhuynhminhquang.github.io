---
title : "Cấu hình secret và cảnh báo email"
date : 2024-01-01
weight : 2
chapter : false
pre : " <b> 5.3.2 </b> "
---

Stack tạo các secret với giá trị giữ chỗ. Giá trị thật không bao giờ được lưu trong mã nguồn hay template CloudFormation; bạn nhập chúng trực tiếp trong AWS Secrets Manager.

#### 1. Lưu thông tin xác thực Telegram

1. Mở **AWS Secrets Manager console** (`ap-southeast-1`) và chọn secret `logsentinel/telegram_credentials`.
2. Trong **Secret value**, chọn **Retrieve secret value → Edit**.
3. Chuyển sang **Plaintext** và nhập:

```json
{
  "BOT_TOKEN": "<your bot token from @BotFather>",
  "CHAT_ID": "<your chat id>"
}
```

4. Chọn **Save**.

Hoặc dùng AWS CLI:

```bash
aws secretsmanager put-secret-value \
  --region ap-southeast-1 \
  --secret-id logsentinel/telegram_credentials \
  --secret-string '{"BOT_TOKEN":"<token>","CHAT_ID":"<chat_id>"}'
```

![Secret Telegram](/images/5-Workshop/5.3-Deploy-infrastructure/telegram-secret.png)

#### 2. Lưu OpenAI API key (tùy chọn)

Lặp lại các bước trên cho secret OpenAI (ARN của nó nằm trong Outputs của stack) và dán API key làm giá trị secret.

{{% notice info %}}
Detector và ứng dụng web đọc secret lúc chạy thông qua IAM role riêng của mình. Mỗi role chỉ đọc được secret nó cần: Detector đọc secret Telegram, còn ứng dụng web đọc OpenAI key và secret header của CloudFront.
{{% /notice %}}

#### 3. Xác nhận đăng ký email SNS

Trong lúc triển khai, Amazon SNS gửi một email có tiêu đề **AWS Notification - Subscription Confirmation** tới địa chỉ nhận cảnh báo.

1. Mở email và chọn **Confirm subscription**.
2. Trong **Amazon SNS console → Subscriptions**, trạng thái đăng ký chuyển từ *Pending confirmation* sang *Confirmed*.

![SNS đã xác nhận](/images/5-Workshop/5.3-Deploy-infrastructure/sns-confirmed.png)

{{% notice warning %}}
Cho đến khi đăng ký được xác nhận, SNS sẽ âm thầm bỏ qua mọi email cảnh báo. Cảnh báo Telegram vẫn hoạt động.
{{% /notice %}}

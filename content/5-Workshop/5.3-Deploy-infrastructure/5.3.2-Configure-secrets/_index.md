---
title : "Configure secrets and email alerts"
date : 2024-01-01
weight : 2
chapter : false
pre : " <b> 5.3.2 </b> "
---

The stack creates its secrets with placeholder values. Real values are never stored in source code or CloudFormation templates; you enter them directly in AWS Secrets Manager.

#### 1. Store the Telegram credentials

1. Open the **AWS Secrets Manager console** (`ap-southeast-1`) and select the secret `logsentinel/telegram_credentials`.
2. Under **Secret value**, choose **Retrieve secret value → Edit**.
3. Switch to **Plaintext** and enter:

```json
{
  "BOT_TOKEN": "<your bot token from @BotFather>",
  "CHAT_ID": "<your chat id>"
}
```

4. Choose **Save**.

Or use the AWS CLI:

```bash
aws secretsmanager put-secret-value \
  --region ap-southeast-1 \
  --secret-id logsentinel/telegram_credentials \
  --secret-string '{"BOT_TOKEN":"<token>","CHAT_ID":"<chat_id>"}'
```

![telegram secret](/images/5-Workshop/5.3-Deploy-infrastructure/telegram-secret.png)

#### 2. Store the OpenAI API key (optional)

Repeat the same steps for the OpenAI secret (its ARN is in the stack outputs) and paste your API key as the secret value.

{{% notice info %}}
The Detector and the web app read secrets at runtime through their own IAM roles. Each role can read only the secrets it needs: the Detector reads the Telegram secret, and the web app reads the OpenAI key and the CloudFront header secret.
{{% /notice %}}

#### 3. Confirm the SNS email subscription

During deployment, Amazon SNS sends an email titled **AWS Notification - Subscription Confirmation** to the alert address.

1. Open the email and choose **Confirm subscription**.
2. In the **Amazon SNS console → Subscriptions**, the subscription status changes from *Pending confirmation* to *Confirmed*.

![sns confirmed](/images/5-Workshop/5.3-Deploy-infrastructure/sns-confirmed.png)

{{% notice warning %}}
Until the subscription is confirmed, SNS silently drops every alert email. Telegram alerts still work.
{{% /notice %}}

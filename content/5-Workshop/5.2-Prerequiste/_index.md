---
title : "Prerequisites"
date : 2024-01-01
weight : 2
chapter : false
pre : " <b> 5.2. </b> "
---

#### 1. AWS account and permissions

+ An AWS account in which you can create IAM roles, VPC resources, EC2, Lambda, DynamoDB, CloudTrail, CloudFront, WAF, Cognito, KMS, Secrets Manager, Athena, and Glue resources.
+ An IAM user or IAM Identity Center user with the `AdministratorAccess` policy. CDK creates many IAM roles for the stack, so narrower permissions usually fail during deployment.

{{% notice warning %}}
Do not use the **root user** for this workshop. In fact, signing in as root is one of the events LogSentinel detects.
{{% /notice %}}

![IAM user permissions](/images/5-Workshop/5.2-Prerequiste/iam-permissions.png)

#### 2. Tools on your machine

| Tool | Version | Check command |
|---|---|---|
| AWS CLI | v2 | `aws --version` |
| Node.js | 20 or later (required by the CDK CLI) | `node --version` |
| AWS CDK CLI | v2 | `cdk --version` |
| Python | 3.12 | `python --version` |
| Git | any | `git --version` |

Install the CDK CLI if needed:

```bash
npm install -g aws-cdk
```

Configure your credentials and default Region:

```bash
aws configure
# AWS Access Key ID:     <your key>
# AWS Secret Access Key: <your secret>
# Default region name:   ap-southeast-1
# Default output format: json

aws sts get-caller-identity
```

#### 3. Get the source code and install dependencies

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

Run the automated test suite before deploying. All tests should pass. Three tests are reported as `xfailed`: they deliberately document known weaknesses and are expected to fail.

```bash
python -m pytest -q
```

#### 4. Bootstrap CDK in both Regions

LogSentinel deploys most resources to Singapore (`ap-southeast-1`). The AWS WAF web ACL for CloudFront must be created in N. Virginia (`us-east-1`), so both Regions need to be bootstrapped:

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
cdk bootstrap aws://$ACCOUNT_ID/ap-southeast-1 aws://$ACCOUNT_ID/us-east-1
```

![CDKToolkit stack](/images/5-Workshop/5.2-Prerequiste/cdk-bootstrap.png)

#### 5. Prepare a Telegram bot

1. In Telegram, open a chat with **@BotFather**, send `/newbot`, and follow the prompts. Save the **bot token** it returns.
2. Send any message to your new bot.
3. Open `https://api.telegram.org/bot<BOT_TOKEN>/getUpdates` in a browser and copy the value of `chat.id`. This is your **chat ID**.

{{% notice note %}}
Treat the bot token like a password. You will store it in AWS Secrets Manager in section 5.3.2, never in source code.
{{% /notice %}}

#### 6. Prepare an OpenAI API key (optional)

The AI assistant in the SOC Console needs an OpenAI API key. Create one in the OpenAI platform dashboard and set a monthly usage limit there. If you skip this step, everything except the "Ask AI" button still works.

#### 7. Find your public IP address

Your own IP range is passed to the stack as `admin_cidr`. IPs in this range are **never** blocked, so you cannot lock yourself out of the Console.

```bash
curl -s https://checkip.amazonaws.com
# Example output: 203.0.113.25  ->  admin_cidr = 203.0.113.25/32
```

{{% notice warning %}}
Because your own IP is never blocked, you must run the attack simulation in section 5.5 from a **different** IP address (for example, a phone hotspot or a temporary EC2 instance). Otherwise the attacks are detected but the IP block will not be applied.
{{% /notice %}}

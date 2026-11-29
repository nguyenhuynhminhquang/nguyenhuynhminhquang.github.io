---
title : "Clean up"
date : 2024-01-01
weight : 9
chapter : false
pre : " <b> 5.9. </b> "
---

#### Congratulations!

You have deployed and tested a complete SIEM and SOAR pipeline on AWS:

+ Logs from the web app and the AWS account flow into CloudWatch Logs and are checked by the Detector within seconds.
+ Attacking IPs are blocked automatically in the web app, in the Detector, and at the edge with AWS WAF.
+ Administrators are alerted by email, Telegram, and the SOC Console, and can investigate with Athena and the read-only AI assistant.
+ The system monitors its own health and cost.

#### Clean up

To avoid ongoing charges, delete everything you created.

1. **Delete the test IAM user** if you skipped the cleanup in section 5.5.2:

```bash
aws iam list-access-keys --user-name logsentinel-test-user
# delete each key, detach the policy, then:
aws iam delete-user --user-name logsentinel-test-user
```

2. **Destroy the CDK stacks.** Use the same context flags you deployed with, so CDK finds every stack (including the WAF stack in `us-east-1`):

```bash
cdk destroy --all \
  -c admin_cidr=<YOUR_IP>/32 \
  -c alert_email=<YOUR_EMAIL> \
  -c enable_edge=true \
  -c static_ip=true \
  -c chat_model=<OPENAI_MODEL>
```

Type `y` to confirm each stack. Deleting the CloudFront distribution can take up to 15 minutes.

3. **Check for retained resources.** Some resources may be kept on purpose to protect data (for example, the S3 log archive bucket, the KMS key, or log groups). In each console, check for anything named `logsentinel`:

| Console | Action |
|---|---|
| **S3** | Empty the archive bucket, then delete it. |
| **CloudWatch → Log groups** | Delete `/logsentinel/*` and `/aws/lambda/LogSentinel*` log groups. |
| **KMS → Customer managed keys** | Schedule the LogSentinel key for deletion (7–30 day waiting period). |
| **Secrets Manager** | Delete the LogSentinel secrets if they still exist. |
| **EC2 → Elastic IPs** | Release any unassociated Elastic IP (idle public IPv4 addresses are billed). |
| **CloudTrail → Trails** | Confirm the LogSentinel trail is gone. |
| **AWS WAF (Global)** | Confirm the web ACL and IP set are gone. |

4. **Revoke external credentials.**
   + In Telegram, send `/revoke` or `/deletebot` to **@BotFather** for the LogSentinel bot.
   + In the OpenAI dashboard, delete the API key you created for this workshop.

5. **(Optional) Remove the CDK bootstrap stacks.** If you do not use CDK for anything else, delete the `CDKToolkit` stack in both `ap-southeast-1` and `us-east-1` from the CloudFormation console, and empty and delete its staging buckets.

{{% notice tip %}}
A day or two after cleaning up, check **Billing and Cost Management → Bills** to confirm no LogSentinel charges are still accruing.
{{% /notice %}}

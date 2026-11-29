---
title : "AWS account attacks (CloudTrail)"
date : 2024-01-01
weight : 2
chapter : false
pre : " <b> 5.5.2 </b> "
---

Next, you simulate an attacker who has gained access to your AWS account and tries to escalate privileges. You create a throwaway IAM user, grant it `AdministratorAccess`, and give it an access key. Each step is recorded by CloudTrail and checked by the Detector's CloudTrail rules.

{{% notice warning %}}
Use a throwaway user name and delete the user at the end of this page. Never attach `AdministratorAccess` to a real user for testing.
{{% /notice %}}

#### 1. Perform the suspicious actions

```bash
# 1. Create a throwaway user
aws iam create-user --user-name logsentinel-test-user

# 2. Privilege escalation: attach AdministratorAccess (CRITICAL)
aws iam attach-user-policy --user-name logsentinel-test-user \
  --policy-arn arn:aws:iam::aws:policy/AdministratorAccess

# 3. Persistence: create an access key
aws iam create-access-key --user-name logsentinel-test-user
```

#### 2. Wait for CloudTrail delivery

CloudTrail delivers events to CloudWatch Logs with a delay, typically about **5 minutes** and occasionally up to 15. This delay comes from CloudTrail itself, not from LogSentinel. As soon as the events reach the `/logsentinel/cloudtrail` log group, the Detector processes them immediately.

You can watch the log group while you wait:

```bash
aws logs tail /logsentinel/cloudtrail --follow --region ap-southeast-1 \
  --filter-pattern '{ $.eventName = "AttachUserPolicy" }'
```

#### 3. Check the alerts

You should receive Telegram and email alerts for:

| Event | Rule | Severity |
|---|---|---|
| `AttachUserPolicy` with `AdministratorAccess` | `IAM_POLICY_ATTACHED` | CRITICAL |
| `CreateAccessKey` | `IAM_ACCESS_KEY_CREATED` | HIGH |

{{% notice info %}}
CloudTrail incidents are **not** auto-blocked by IP. The caller of an AWS API is often an administrator, an AWS service, or a CI/CD pipeline, so LogSentinel alerts a human instead of blocking automatically. IP blocking applies only to attacks against the web app.
{{% /notice %}}

#### 4. Clean up the test user

```bash
# List and delete the access key
aws iam list-access-keys --user-name logsentinel-test-user \
  --query "AccessKeyMetadata[].AccessKeyId" --output text
aws iam delete-access-key --user-name logsentinel-test-user --access-key-id <ACCESS_KEY_ID>

aws iam detach-user-policy --user-name logsentinel-test-user \
  --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
aws iam delete-user --user-name logsentinel-test-user
```

#### 5. (Optional) Other CloudTrail rules

The Detector has 13 CloudTrail rules in total. Besides the two above, it watches for these events. Do **not** trigger them in a shared or production account:

| Rule | Severity | Trigger |
|---|---|---|
| `ROOT_ACCOUNT_LOGIN` | CRITICAL | Any root console sign-in, successful or not (CIS AWS 1.7) |
| `CONSOLE_BRUTE_FORCE` | HIGH | 5 failed console sign-ins from one IP within 5 minutes |
| `CONSOLE_LOGIN_NO_MFA` | HIGH | Successful console sign-in without MFA |
| `MFA_TAMPERING` | CRITICAL | `DeactivateMFADevice`, `DeleteVirtualMFADevice` |
| `CLOUDTRAIL_TAMPERING` | CRITICAL | `StopLogging`, `DeleteTrail`. This also triggers a CloudWatch alarm (section 5.8). |
| `KMS_KEY_TAMPERING` | CRITICAL | `ScheduleKeyDeletion`, `DisableKey` |
| `IAM_INLINE_POLICY_PUT` | HIGH | `Put{User,Role,Group}Policy` |
| `IAM_POLICY_VERSION_CREATED` | HIGH | `CreatePolicyVersion` |
| `IAM_TRUST_POLICY_CHANGED` | HIGH | `UpdateAssumeRolePolicy` |
| `IAM_LOGIN_PROFILE_CHANGED` | HIGH | `CreateLoginProfile`, `UpdateLoginProfile` |
| `IAM_USER_ADDED_TO_GROUP` | HIGH | `AddUserToGroup` |

{{% notice tip %}}
Besides `attack_sim.py` for web attacks, the repository includes `iam_tamper.py`, a script for simulating AWS account attacks.
{{% /notice %}}

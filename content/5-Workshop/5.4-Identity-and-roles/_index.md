---
title : "Sign-in, 2FA and role governance"
date : 2024-01-01
weight : 4
chapter : false
pre : " <b> 5.4. </b> "
---

LogSentinel uses **Amazon Cognito** for accounts and a **Governance** Lambda function for every role change. The EC2 instance has **no write access** to Cognito, so even if the web server were compromised, an attacker could not promote themselves to Admin.

| Role | Permissions |
|---|---|
| **Pending** | Default role after sign-up. Cannot see any data. |
| **Viewer** | Read-only access to incidents, statistics, and the AI assistant. |
| **Admin** | Everything a Viewer can do, plus unblocking IPs, revoking sessions, and managing roles. 2FA is mandatory. |

#### 1. Create the first account

1. Open the CloudFront URL and choose **Sign up**.
2. Enter an email address and a password. The password strength meter shows how strong the password is.
3. Enter the verification code that Cognito emails to you.
4. Sign in. Your account has the **Pending** role, so the Console tells you to wait for approval.

![Cognito user pool groups](/images/5-Workshop/5.4-Identity-and-roles/cognito-user-pool.png)

#### 2. Bootstrap the first two Admins

Because the system always requires at least two Admins and the web app cannot write to Cognito, the first Admins are assigned by the AWS account owner, outside the web app. Create a second account the same way, then add both users to the Admin group:

```bash
USER_POOL_ID=<UserPoolId from the stack outputs>

aws cognito-idp admin-add-user-to-group --region ap-southeast-1 \
  --user-pool-id $USER_POOL_ID --username <admin1-email> --group-name <ADMIN_GROUP_NAME>

aws cognito-idp admin-add-user-to-group --region ap-southeast-1 \
  --user-pool-id $USER_POOL_ID --username <admin2-email> --group-name <ADMIN_GROUP_NAME>
```

#### 3. Enable TOTP 2FA

1. Sign out and sign in again as an Admin. The Console forces you to set up 2FA before continuing.
2. Scan the QR code with an authenticator app (Google Authenticator, Microsoft Authenticator, Authy).
3. Enter the 6-digit code to finish.

![Cognito MFA settings](/images/5-Workshop/5.4-Identity-and-roles/cognito-mfa.png)

{{% notice info %}}
Wrong OTP codes are logged. Repeated failures from one IP trigger the `MFA_BYPASS_ATTEMPT` rule, which you will test in section 5.5.
{{% /notice %}}

#### 4. Approve a user through Governance

1. Create a third account (it will be **Pending**).
2. As an Admin, open **Roles** in the Console. Enter the separate 6-digit **authorization PIN** to unlock the page. Five wrong attempts lock the page for 15 minutes and raise an `ADMIN_PIN_LOCKED` alert.
3. Change the third user from Pending to **Viewer**. The request is sent to the Governance Lambda, which updates Cognito.

#### 5. Test the governance safeguards

Try the following and observe how Governance enforces the rules:

| Action | Expected result |
|---|---|
| Promote the Viewer to Admin as a single Admin | The request is recorded as a vote and waits; promotion requires a **majority** of Admins, with at least 2 votes. |
| Second Admin approves the same promotion | Majority reached, the user becomes Admin. |
| Disable a user account | Requires approval from **two** Admins. |
| Demote Admins until only one would remain | Rejected; the system always keeps **at least two** Admins. |

Votes are stored in DynamoDB. You can see them in the **DynamoDB console → Tables → Explore items**.

Every governance step also produces an administrative alert (HIGH, never blocks) that reaches Telegram, email, and the Console:

| Alert | When |
|---|---|
| `ROLE_REQUEST_CREATED` | A role-change or disable request is opened |
| `ADMIN_ROLE_CHANGED` | A user is promoted or demoted |
| `USER_DISABLED` | An account is disabled after two approvals |
| `ROLE_CHANGE_FAILED` | Governance rejects or fails to apply a change |
| `ADMIN_PIN_LOCKED` | The Roles PIN is locked after 5 wrong attempts |
| `ADMIN_PIN_RESET` | An Admin's Roles PIN is reset |

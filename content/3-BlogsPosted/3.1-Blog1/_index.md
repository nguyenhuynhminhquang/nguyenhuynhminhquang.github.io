---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# API Key Leaked on GitHub at Midnight – Who Rotates the Key?

### Automatically detect and disable exposed credentials with AWS Health, Amazon GuardDuty and AWS Secrets Manager

**Published in:** AWS Study Group VN (Facebook group)  
**Date:** November 21, 2026  
**Link:** [https://www.facebook.com/share/p/1DuCpT2rHV/](https://www.facebook.com/share/p/1DuCpT2rHV/)

![Leaked key response on AWS – architecture](/images/3-BlogsPosted/3.1-Blog1/architecture.png)

### Summary

At 11 p.m. on a Friday, a developer quickly pushes a bug fix to a public repository. The configuration file still contains an AWS access key. By Monday morning, the account is running many machines that nobody on the team created. According to GitGuardian's *State of Secrets Sprawl 2026* report (covered by The Hacker News), 29 million new secrets were hard-coded in public GitHub commits in 2025, up 34% from the previous year.

The blog asks: if a key leaks, can it be locked automatically, its related secrets rotated, and the security team notified, even at midnight? It shows how to build that flow on AWS with **AWS Health, Amazon GuardDuty, Amazon EventBridge, AWS Lambda and AWS Secrets Manager**.

### 1. The problem

- Secrets rarely stay in one place: source code, `.env` files, deployment scripts and Git history. Deleting the commit does not help, because public repositories are scanned continuously.
- Leaked keys stay valid for a long time: GitGuardian found that 64% of secrets confirmed valid in 2022 could still be used four years later.
- AWS already helps: when it finds an exposed access key, it attaches a quarantine policy to the IAM user, sends an AWS Health notification and email, and opens a support case. But it does not fully disable the key; the rest is the account owner's job.

The solution changes the question from *"Has the key leaked?"* to *"Once it leaks, how long until it becomes useless?"*

### 2. Architecture and components

The solution has three parts: two detection sources, one Lambda function that responds, and a notification channel for the security team.

| Service | Role |
|---|---|
| **AWS Health** | Emits an event when AWS detects a publicly exposed access key. |
| **Amazon GuardDuty** | Detects abnormal use of a key, even when nobody knows where it leaked. |
| **Amazon EventBridge** | Receives events from both sources and invokes Lambda. |
| **AWS Lambda** | Deactivates the access key, looks up its usage history and triggers secret rotation. |
| **AWS Secrets Manager** | Stores secrets instead of hard-coding them and rotates them with a rotation function. |
| **AWS CloudTrail** | Shows which APIs the key has called. |
| **Amazon SNS** | Notifies the security team. |

The solution fills a gap in AWS's built-in mechanism instead of replacing it. In a Unit 42 experiment in December 2025, AWS attached the `AWSCompromisedKeyQuarantineV3` policy only 10 seconds after the key was pushed to a public repository. However, this policy only denies a list of actions such as `iam:CreateUser`, `ec2:RunInstances` or `lambda:CreateFunction`; the key still works for actions outside that list.

### 3. Detection, lock and rotation flow

1. **Two paths, one response.** Either the key is exposed publicly and AWS emits an AWS Health event, or the key is used suspiciously and GuardDuty raises a finding such as `CredentialAccess:IAMUser/CompromisedCredentials` with High severity.
2. **EventBridge** matches both event types and invokes one Lambda function.
3. **Lock the key:** Lambda sets the access key to **Inactive**. The key is not deleted, so it can be re-enabled if the alert was a false alarm.
4. **Investigate:** Lambda queries CloudTrail for the APIs the key called in the last 24 hours.
5. **Rotate:** if the related credential is managed by Secrets Manager, Lambda triggers rotation immediately instead of waiting for the schedule.
6. **Notify:** Lambda publishes to an SNS topic which key, which user, how long ago it was locked and what it did. Nobody has to wake up at midnight to lock the key.

### 4. Access control and audit

- A function that can lock anyone's access key is itself a target. Its IAM role should only allow four things: change access key status, read CloudTrail, trigger rotation in Secrets Manager, and publish to one SNS topic. It does not need permission to modify IAM policies.
- Do not remove the quarantine policy AWS attaches; its own description says *"Do NOT remove this policy"*. The Lambda lock is an extra layer, not a reason to drop AWS's layer.
- For rotation, Secrets Manager needs `lambda:InvokeFunction`. AWS recommends restricting this with the `aws:SourceAccount` condition so other accounts cannot invoke the function.
- CloudTrail records both sides of the incident: what the attacker did with the key and when Lambda locked it. Notifications contain only the key ID and user name, never the secret.

### 5. Getting started in six steps

1. Move hard-coded secrets into AWS Secrets Manager and have applications read them at runtime.
2. Enable Amazon GuardDuty and AWS CloudTrail in every Region in use.
3. Create an SNS topic and subscribe the security team's email.
4. Write the Lambda function: lock the key, query CloudTrail, trigger rotation and send the notification.
5. Create two EventBridge rules: one for the AWS Health exposed-credential event and one for High-severity GuardDuty findings.
6. Enable scheduled rotation for secrets, then run a drill with a test access key that has no permissions.

### 6. Limitations

- AWS only detects keys leaked in public sources it monitors. Keys leaked in internal chats, private repositories or log files produce no AWS Health event; only GuardDuty can catch them, once the key is used.
- Automatically locking a key can break applications that use it. Start in alert-only mode and enable locking only for the most certain events. The AWS Samples solution has a parameter to turn full automation on.
- Rotation is not free: secrets that are not database credentials need a custom rotation function that can reach both Secrets Manager and the service the secret belongs to. Secrets Manager allows rotation as often as every four hours.
- GitHub push protection has gaps: according to Unit 42 it can be skipped for very large pushes, and when a push contains more than five secrets it only shows a warning.
- The solution only handles AWS credentials. Third-party API keys (payment gateways, AI services) need the provider's own revocation process.
- This is firefighting, not fire prevention. The root cause is long-term access keys. With IAM Identity Center for people and IAM roles for applications, there are no long-term keys to leak.

### Conclusion

Having a secret scanner does not mean being able to respond when a secret leaks. What matters is making the leaked key useless before someone uses it. Automatic key locking and secret rotation are worth considering for startups and small teams without on-call staff. Their real effectiveness depends on whether secrets live in Secrets Manager, whether rotation functions are tested, and whether the team dares to let the system lock keys on its own.

### Sources cited in the blog

- [AWS re:Post – How AWS responds to exposed credentials and how you can protect your account](https://repost.aws/articles/ARoBXj63rWSt2Ww7XKlVV72g/how-aws-responds-to-exposed-credentials-and-how-you-can-protect-your-account)
- [Amazon GuardDuty User Guide – GuardDuty IAM finding types](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_finding-types-iam.html)
- [AWS Secrets Manager User Guide – Set up automatic rotation for non-database secrets](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotate-secrets_turn-on-for-other.html)
- [Unit 42 – From Exposure to Lockdown: How AWS Neutralizes Compromised IAM Credentials](https://unit42.paloaltonetworks.com/detecting-exposed-aws-iam-credentials/)

### Screenshots of the post

![Blog post – part 1](/images/3-BlogsPosted/3.1-Blog1/post-1.png)

![Blog post – part 2](/images/3-BlogsPosted/3.1-Blog1/post-2.png)

![Blog post – part 3](/images/3-BlogsPosted/3.1-Blog1/post-3.png)

![Blog post – part 4](/images/3-BlogsPosted/3.1-Blog1/post-4.png)

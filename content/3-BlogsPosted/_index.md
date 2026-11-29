---
title: "Blogs Posted"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

During my internship, I published three blog posts on cloud security and troubleshooting in the [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj).

###  [Blog 1 - API Key Leaked on GitHub at Midnight – Who Rotates the Key?](3.1-Blog1/)
This blog shows how to automatically detect and disable an AWS access key that has leaked to a public repository. AWS Health and Amazon GuardDuty detect the exposure or abnormal use, Amazon EventBridge invokes an AWS Lambda function that deactivates the key, checks its activity in AWS CloudTrail and triggers secret rotation in AWS Secrets Manager, and Amazon SNS notifies the security team. It also covers least-privilege access for the response function and the limits of the approach. [Read the post on Facebook](https://www.facebook.com/share/p/1DuCpT2rHV/).

###  [Blog 2 - Customers Upload ID Cards to S3 – Do You Know Which Bucket That File Is In?](3.2-Blog2/)
This blog introduces PII Guard, a pipeline that automatically detects and quarantines personal data stored in Amazon S3. Amazon Macie scans the upload bucket daily with managed and custom data identifiers (for example, Vietnamese ID card numbers), Amazon EventBridge passes each finding to an AWS Lambda function that moves the file to a KMS-encrypted quarantine bucket, and Amazon SNS notifies the data owner. It also discusses Vietnam's Personal Data Protection Law, least-privilege access, and the limits of Macie. [Read the post on Facebook](https://www.facebook.com/share/p/19RLLReMcv/).

###  [Blog 3 - 3 Reasons S3 Returns "Access Denied" Even Though Your IAM Policy Allows It](3.3-Blog3/)
This troubleshooting blog explains why Amazon S3 can still deny a request that the IAM policy allows: a Deny statement in the bucket policy, an SSE-KMS key the caller cannot use (missing `kms:Decrypt` or `kms:GenerateDataKey`), or a guardrail above IAM such as an SCP, RCP, permissions boundary or VPC endpoint policy. It also shows how to read the detailed 403 error message and use `aws sts get-caller-identity`, AWS CloudTrail and the IAM Policy Simulator to find the real cause instead of adding `s3:*`. [Read the post on Facebook](https://www.facebook.com/share/p/14zw9LrEi9W/).
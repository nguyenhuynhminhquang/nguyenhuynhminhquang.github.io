---
title: "Blog 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# [AWS Troubleshooting] 3 Reasons S3 Returns "Access Denied" Even Though Your IAM Policy Allows It

### Find which policy layer blocks the request: bucket policy, KMS key, or the guardrails above IAM

**Published in:** AWS Study Group VN (Facebook group)  
**Link:** [https://www.facebook.com/share/p/14zw9LrEi9W/](https://www.facebook.com/share/p/14zw9LrEi9W/)

![S3 Access Denied – where the request can be blocked](/images/3-BlogsPosted/3.3-Blog3/architecture.png)

### Summary

You attach a policy that allows `s3:GetObject` to an IAM user, run `aws s3 cp` to download a file, and still get `An error occurred (AccessDenied)`. Almost everyone learning AWS hits this error at least once.

The reason is that the IAM policy is only one of several layers AWS checks. According to the IAM documentation, a request is allowed only if at least one policy allows it, and a single explicit Deny in any policy overrides every Allow.

The blog covers three common reasons why S3 denies a request that the IAM policy allows, and how to fix each one. The numbers in the diagram match the three sections below.

### 1. The bucket policy has a Deny statement

Many buckets ship with protective Deny statements: allow access only over HTTPS (`aws:SecureTransport`), only through one VPC endpoint (`aws:SourceVpce`), or only from one IP range (`aws:SourceIp`). A request that does not meet the condition is blocked, even if the IAM policy allows it. The S3 documentation also notes that an Allow in a bucket policy applies only to objects owned by the bucket owner's account, while a Deny applies to every object.

**How to fix it:**

- View the bucket policy: `aws s3api get-bucket-policy --bucket <bucket-name>`
- Find the `"Effect": "Deny"` statements and read their `Condition` carefully. Does your request use HTTPS, come from the right IP, and go through the right VPC endpoint?
- Fix the condition or add an exception for the role that needs access. Do not delete the whole Deny statement; it is usually there for a reason.

### 2. The object is encrypted with a KMS key you cannot use

For objects encrypted with SSE-KMS, `s3:GetObject` is not enough. Downloading also requires `kms:Decrypt`, uploading requires `kms:GenerateDataKey`, and multipart upload requires both. This error is very common because people check S3 permissions and forget about KMS.

**How to fix it:**

- Check which key encrypts the object: `aws s3api head-object --bucket <bucket-name> --key <object-key>`, then look at the `SSEKMSKeyId` field.
- Add `kms:Decrypt` (to read) or `kms:GenerateDataKey` (to write) to the IAM policy, with the full key ARN as the `Resource`.
- If you use a customer managed key, check the key policy too. To share objects with another account, you must use a customer managed key, because the default `aws/s3` key cannot be shared across accounts.

### 3. A layer above the IAM policy blocks the request

Some policy types do not grant permissions; they only set the maximum allowed: **service control policies (SCPs)** and **resource control policies (RCPs)** in AWS Organizations, **permissions boundaries** on a user or role, and **VPC endpoint policies** when S3 is accessed through a VPC endpoint. No matter how much the IAM policy allows, it cannot go beyond these limits.

**How to fix it:**

- Check whether the user or role has a permissions boundary. The effective permissions are the intersection of the IAM policy and the boundary.
- If the account belongs to AWS Organizations, ask the administrator to check the SCPs and RCPs that apply to it.
- If the application runs in a VPC and goes through a VPC endpoint, check that the endpoint policy allows that bucket and action.

### 💡 Finding the real cause without guessing

Since August 2024, S3 403 errors state which type of policy denied the request, and this was later extended to requests within the same AWS Organization. For example: `...is not authorized to perform: s3:GetObject... with an explicit deny in a resource-based policy`. Reading that, you know immediately to open the bucket policy instead of editing the IAM policy by trial and error.

A few things to know about these detailed messages:

- They appear only for requests from the same account or the same organization. Requests from accounts outside the organization get a generic "Access Denied".
- They do not appear when a VPC endpoint policy blocks the request. If you see a generic error inside a VPC, suspect the endpoint policy first.
- If several reasons apply at once, the message names only one. After you fix one problem, the next one may appear.

Three more tools worth using:

- **`aws sts get-caller-identity`**: confirms which user or role you are running commands as. Quite often, "Access Denied" just means you are using the wrong profile.
- **AWS CloudTrail**: the same denial reason is also recorded in the logs.
- **IAM Policy Simulator**: test a policy before applying it for real.

### Conclusion

The next time you see Access Denied, do not rush to add `s3:*` to the IAM policy. Read the error message first, then check the bucket policy, the KMS key, and the guardrail layers above IAM in turn. This fixes the right place and avoids granting anyone more permissions than they need. Hopefully these three tips save you a few hours of digging through policies.

### Sources cited in the blog

- [Amazon S3 User Guide – Troubleshoot access denied (403 Forbidden) errors in Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/troubleshoot-403-errors.html)
- [IAM User Guide – Policy evaluation for requests within a single account](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic_policy-eval-basics.html)
- [Amazon S3 User Guide – Using server-side encryption with AWS KMS keys (SSE-KMS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html)
- [AWS – Amazon S3 adds additional context to HTTP 403 Access Denied error messages](https://aws.amazon.com/about-aws/whats-new/2024/08/amazon-s3-http-403-access-denied-error-messages)

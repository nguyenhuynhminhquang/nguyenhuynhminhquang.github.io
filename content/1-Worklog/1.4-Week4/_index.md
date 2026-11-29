---
title: "Week 4 Worklog"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

* Master object storage with Amazon S3.
* Secure S3 data and manage its lifecycle; host a static website on S3.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn Amazon S3: <br> &emsp; + Bucket, Object, Key, Prefix <br> &emsp; + Storage classes (Standard, IA, One Zone-IA, Glacier, Intelligent-Tiering) <br> &emsp; + Durability, availability & consistency model | 10/05/2026 | 10/05/2026 | <https://docs.aws.amazon.com/s3/> |
| 3 | - Learn S3 security: <br> &emsp; + Block Public Access <br> &emsp; + Bucket Policy vs IAM Policy <br> &emsp; + Encryption: SSE-S3, SSE-KMS <br> &emsp; + Presigned URL | 10/06/2026 | 10/06/2026 | <https://docs.aws.amazon.com/s3/> |
| 4 | - Learn S3 data management: <br> &emsp; + Versioning <br> &emsp; + Lifecycle rules <br> &emsp; + Replication (CRR / SRR) <br> &emsp; + Event Notifications | 10/07/2026 | 10/07/2026 | <https://docs.aws.amazon.com/s3/> |
| 5 | - **Practice:** <br> &emsp; + Host a static website on S3 <br> &emsp; + Write a bucket policy allowing public read for the website <br> &emsp; + Use AWS CLI: s3 cp / sync / ls, s3api, s3 presign | 10/08/2026 | 10/09/2026 | <https://docs.aws.amazon.com/s3/> |
| 6 | - **Practice:** <br> &emsp; + Enable Versioning and restore a deleted object <br> &emsp; + Create a lifecycle rule to move objects to S3 IA / Glacier <br> &emsp; + Access S3 from a private EC2 through a Gateway Endpoint with an IAM Role | 10/09/2026 | 10/09/2026 | <https://docs.aws.amazon.com/s3/> |


### Week 4 Achievements:

* Understood S3 concepts and chose suitable storage classes by access pattern and cost.

* Applied S3 security best practices:
  * Kept Block Public Access on for private buckets
  * Combined bucket policies & IAM policies
  * Enabled default encryption
  * Shared objects temporarily with Presigned URLs

* Hosted a static website on S3 successfully.

* Managed data with Versioning and Lifecycle rules to protect data and optimize storage cost.

* Proficient with AWS CLI for S3 operations (upload, sync, list, presign).

* Accessed S3 privately from a private subnet via a VPC Gateway Endpoint.

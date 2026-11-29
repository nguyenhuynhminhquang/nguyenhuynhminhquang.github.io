---
title: "Week 12 Worklog"
date: 2024-01-01
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives:

* Finalize, harden and verify the final project **LogSentinel** (SIEM + SOAR on AWS).
* Write the proposal and workshop documentation, estimate cost and present the results.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Finalize and deploy LogSentinel with AWS CDK in edge mode: <br> &emsp; + CloudFront + AWS WAF web ACL (`us-east-1`) <br> &emsp; + WafSync Lambda triggered by EventBridge every minute <br> &emsp; + Elastic IP for the EC2 origin <br> - Verify the pipeline: CloudWatch Logs → Detector Lambda → DynamoDB, SNS, Telegram | 11/30/2026 | 12/01/2026 | <https://docs.aws.amazon.com/cdk/v2/guide/home.html> |
| 3 | - End-to-end testing: <br> &emsp; + Run the full test suite (873 tests, 197 of them red-team scenarios) <br> &emsp; + Simulate attacks with `attack_sim.py` (brute force, SQL injection, MFA bypass) and IAM privilege escalation via CloudTrail <br> - Security review: <br> &emsp; + IAM least privilege for each Lambda and EC2 <br> &emsp; + Security group limited to the CloudFront prefix list + secret header <br> &emsp; + IMDSv2, KMS encryption, Secrets Manager | 12/02/2026 | 12/03/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html> |
| 4 | - **Practice:** <br> &emsp; + Set up Athena workgroup (1 GB scan limit), Glue table and saved queries for CloudTrail logs in S3 <br> &emsp; + Create CloudWatch alarms: Detector errors, WafSync errors, CloudTrail tampering, critical web incident <br> &emsp; + Configure AWS Budgets alerts (80% actual, 100% forecast) | 12/04/2026 | 12/08/2026 | <https://docs.aws.amazon.com/athena/> |
| 5 | - Write the proposal and the workshop guide <br> - Draw the architecture diagram and review it against the AWS Well-Architected Framework <br> - Estimate cost for direct mode and edge mode <br> - Capture screenshots for the workshop and clean up unused resources | 12/09/2026 | 12/11/2026 | <https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html> |
| 6 | - Present LogSentinel to the mentor (live demo) <br> - Retrospective and summary of the internship | 12/14/2026 | 12/14/2026 |  |


### Week 12 Achievements:

* Completed and deployed LogSentinel in edge mode, integrating:
  * EC2 (Nginx + Flask), CloudFront, AWS WAF, Elastic IP
  * CloudWatch Logs, CloudTrail, Lambda (Detector, WafSync, Governance)
  * DynamoDB, SNS, EventBridge, Cognito
  * S3, Athena, Glue Data Catalog
  * KMS, Secrets Manager, Systems Manager Session Manager

* Verified detection and automated response end to end: attacks were detected, the attacker's IP was blocked at AWS WAF within about one minute, and alerts reached Telegram and email.

* Hardened the system following AWS security best practices and passed the full automated test suite before the final deployment.

* Added self-monitoring and cost control with CloudWatch alarms, AWS Budgets and capped Athena queries.

* Produced the proposal, workshop guide, architecture diagram and cost estimate (about USD 28–30/month in edge mode); cleaned up resources to avoid unnecessary charges.

* Presented the project and received feedback from the mentor; consolidated 12 weeks of learning on AWS.

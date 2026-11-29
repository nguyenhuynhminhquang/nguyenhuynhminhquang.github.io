---
title : "Deploy the infrastructure"
date : 2024-01-01
weight : 3
chapter : false
pre : " <b> 5.3. </b> "
---

In this section, you deploy LogSentinel with AWS CDK in two passes:

1. **Direct mode** first: the web server, the log pipeline, the Detector, DynamoDB, SNS, CloudTrail, Cognito, and the Governance Lambda. In this mode users reach the EC2 instance directly.
2. **Edge mode** next: CloudFront, AWS WAF (`us-east-1`), the WafSync Lambda, and the Elastic IP are added with context flags.

Deploying in two passes makes troubleshooting easier: you confirm the detection pipeline works before adding the edge layer.

| Context flag | Effect |
|---|---|
| `-c admin_cidr=<ip>/32` | Your IP range, never blocked |
| `-c alert_email=<email>` | Recipient of SNS incident alerts and budget alerts |
| `-c enable_edge=true` | Adds CloudFront, AWS WAF (`us-east-1`), and WafSync |
| `-c static_ip=true` | Attaches an Elastic IP so the origin address survives Stop/Start |
| `-c chat_model=<model>` | OpenAI model used by the AI assistant |
| `-c console_cidrs=<cidr,...>` | Optional WAF rule: only these ranges can open the Console |
| `-c monthly_budget_usd=<n>` | Budget amount (default 20; 0 disables it) |
| `-c detector_max_concurrency=<n>` | Optional reserved concurrency cap for the Detector |

#### Content

- [Deploy the core stack](5.3.1-deploy-core-stack/)
- [Configure secrets and email alerts](5.3.2-configure-secrets/)
- [Enable edge mode (CloudFront and WAF)](5.3.3-enable-edge-mode/)

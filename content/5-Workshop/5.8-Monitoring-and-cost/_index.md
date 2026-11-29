---
title : "Self-monitoring and cost control"
date : 2024-01-01
weight : 8
chapter : false
pre : " <b> 5.8. </b> "
---

A security system that fails silently is dangerous: you would believe you are protected when you are not. LogSentinel therefore monitors itself and its own cost.

#### 1. CloudWatch Alarms

Open the **CloudWatch console → Alarms → All alarms** (`ap-southeast-1`). The stack creates these alarms, all of which notify the administrator by email through SNS:

| Alarm | Fires when |
|---|---|
| Detector errors | The Detector Lambda function reports errors, meaning incidents might be missed. |
| Critical web incident | A CRITICAL incident is detected on the web app. |
| CloudTrail tampering | Someone stops or deletes the trail. |
| WafSync errors | The WafSync Lambda function fails, so the edge block list may be out of date. |

![alarms](/images/5-Workshop/5.8-Monitoring-and-cost/alarms.png)

![CloudWatch dashboard](/images/5-Workshop/5.8-Monitoring-and-cost/dashboard.png)

After the attacks in section 5.5, the **Critical web incident** alarm should have moved to *In alarm* and then back to *OK*. Open it and look at the **History** tab.

#### 2. AWS Budgets

Open the **Billing and Cost Management console → Budgets**. The LogSentinel budget emails the administrator when:

+ **actual** cost reaches **80%** of the budget, or
+ **forecasted** cost is expected to exceed **100%** of the budget.

![budget](/images/5-Workshop/5.8-Monitoring-and-cost/budget.png)

#### 3. Cost guardrails against "Denial of Wallet"

An attacker can try to hurt you financially by making the system do expensive work. LogSentinel caps each cost driver:

| Cost driver | Guardrail |
|---|---|
| Request floods (CloudWatch ingestion ≈ USD 0.7/GB, Lambda, DynamoDB writes) | Rate limiting in Nginx and AWS WAF; optional Detector concurrency cap (`-c detector_max_concurrency=<n>`) |
| DynamoDB reads from one IP flooding | In-memory block-list cache: about one read per IP every 5 s per worker (2 Gunicorn workers) for clean IPs, and every 60 s for blocked IPs. IP rotation is only bounded in memory (10,000 cache entries) and is stopped by the Nginx and WAF rate limits |
| Athena scans (USD 5/TB) | 1 GB limit per query in the workgroup |
| OpenAI tokens | 30 questions per user per day (DynamoDB counter) |
| Overall spend | AWS Budgets alerts at 80% actual and 100% forecast |

#### 4. Estimated monthly cost

| Mode | USD/month |
|---|---|
| Direct mode, instance running 24/7 | about 17 |
| Direct mode, instance running 8 hours/day | about 7–8 |
| Edge mode (CloudFront and WAF) | about 28–30 |

Breakdown for edge mode (Singapore `ap-southeast-1` list prices, November 2026, small-business traffic, rounded and before tax):

| Service | Configuration | USD/month |
|---|---|---|
| Amazon EC2 | 1 × `t3.micro`, running 24/7 | ~9.6 |
| Public IPv4 (Elastic IP) | 1 address × 730 hours | ~3.7 |
| Amazon EBS | 8 GB gp3, encrypted | ~0.8 |
| AWS WAF | 1 web ACL + 5 rules (block list, 2 rate limits, 2 AWS managed rule groups) + requests | ~11 |
| AWS KMS | 1 customer managed key | ~1 |
| AWS Secrets Manager | 3 secrets (Telegram, OpenAI, CloudFront header) | ~1.2 |
| Amazon CloudWatch | Log ingestion, 30-day retention, alarms, dashboard | ~1–2 |
| AWS CloudTrail | First management-events trail | 0 |
| CloudFront, Lambda, DynamoDB, SNS, Cognito, EventBridge, Athena, S3 | Low traffic | ~0 (within free tier) |
| **Total** | | **~28–30** |

Most of the cost comes from AWS WAF (about USD 11) and EC2 with its public IPv4 address (about USD 13). Lambda, DynamoDB, SNS, Cognito, and Athena stay almost entirely within the free tier at small-business traffic levels. OpenAI usage is billed separately by OpenAI per token and is capped at 30 questions per user per day.

#### 5. Cost optimization

The design keeps the fixed monthly cost low and caps every variable cost:

| Choice | Saving |
|---|---|
| Serverless processing layer (Lambda, DynamoDB, SNS, EventBridge) | Pay per use instead of running extra servers; free tier covers low traffic. |
| No NAT Gateway | The instance uses a public subnet with outbound port 443 only, avoiding the NAT Gateway hourly and data processing charges. |
| Direct mode vs edge mode | Use direct mode (about USD 7–17/month) for development, and turn on CloudFront and WAF (`-c enable_edge=true`) only when you need edge blocking. |
| Stop EC2 outside working hours | Direct mode drops to about USD 7–8/month at 8 hours/day. Serverless detection, alerting, and alarms keep running. |
| 30-day data retention | DynamoDB TTL and the S3 lifecycle rule delete old data automatically, so storage cost does not keep growing. |
| Capped queries and AI usage | 1 GB per Athena query and 30 AI questions per user per day. |
| Budget alerts | AWS Budgets warns at 80% of actual cost and when the forecast exceeds 100%. |

{{% notice tip %}}
To save money during development, stop the EC2 instance when you are not using it: **EC2 → Instances → select the instance → Instance state → Stop instance**. Thanks to the Elastic IP, CloudFront reconnects automatically after you start it again.
{{% /notice %}}

---
title : "Enable edge mode (CloudFront and WAF)"
date : 2024-01-01
weight : 3
chapter : false
pre : " <b> 5.3.3 </b> "
---

Now you put CloudFront and AWS WAF in front of the web server, so blocked IPs are stopped before they ever reach EC2.

1. Redeploy with the edge flags:

```bash
cdk deploy --all \
  -c admin_cidr=<YOUR_IP>/32 \
  -c alert_email=<YOUR_EMAIL> \
  -c enable_edge=true \
  -c static_ip=true \
  -c chat_model=<OPENAI_MODEL>
```

{{% notice warning %}}
From now on, **every** `cdk deploy` must repeat all of these flags. If you leave out `-c enable_edge=true -c static_ip=true`, CDK switches the stack back to direct mode: it deletes the CloudFront distribution and releases the Elastic IP.
{{% /notice %}}

This deployment adds:

+ An **AWS WAF web ACL** and **IP set** in `us-east-1` (required by AWS for CloudFront).
+ A **CloudFront distribution** whose origin is the instance's **Elastic IP**.
+ The **WafSync** Lambda function and an **EventBridge** rule that runs it every minute.
+ A security group rule that allows inbound traffic only from the CloudFront managed prefix list.

{{% notice note %}}
Creating the CloudFront distribution usually takes 5–15 minutes. Wait until its status is *Enabled* and *Last modified* shows a date instead of *Deploying*.
{{% /notice %}}

2. Copy the CloudFront URL (`https://dxxxxxxxxxxxx.cloudfront.net`) from the stack outputs and open it in a browser. You should see the sample website.

![CloudFront distribution](/images/5-Workshop/5.3-Deploy-infrastructure/cloudfront-distribution.png)

#### Verify the WAF configuration

1. Open the **AWS WAF console** and switch the Region selector to **Global (CloudFront)**.
2. Select the LogSentinel web ACL and check:
   + **Associated AWS resources** lists the CloudFront distribution.
   + **Rules** lists 5 rules: one that blocks the LogSentinel IP set, two rate-based rules (login paths: 100 requests per 5 minutes per IP; all paths: 2,000 requests per 5 minutes per IP), and two AWS managed rule groups (*Amazon IP reputation list* and *Known bad inputs*). If you deployed with `-c console_cidrs=...`, a sixth rule restricts the Console to those ranges.
3. Open **IP sets**. The LogSentinel IP set is empty for now.

![waf rules](/images/5-Workshop/5.3-Deploy-infrastructure/waf-rules.png)

![EventBridge rule for WafSync](/images/5-Workshop/5.3-Deploy-infrastructure/eventbridge-rule.png)

#### Verify that the origin cannot be called directly

Try to reach the instance without going through CloudFront:

```bash
curl -m 10 -I http://<ELASTIC_IP>/
```

The request should time out (blocked by the security group). Even from an allowed address, a request without the secret CloudFront header is rejected by Nginx. This ensures every request passes through WAF.

{{% notice tip %}}
Because of the Elastic IP, you can stop the instance at night and start it again in the morning. Services come back after 1–2 minutes, data and 2FA keys are preserved, and CloudFront reconnects within about 10 seconds.
{{% /notice %}}

---
title : "Simulate attacks and verify detection"
date : 2024-01-01
weight : 5
chapter : false
pre : " <b> 5.5. </b> "
---

In this section, you attack your own deployment and verify that LogSentinel detects, blocks, and alerts as designed.

{{% notice warning %}}
Only attack resources you own. Run the web attacks from an IP address **outside** `admin_cidr` (for example a phone hotspot), because your admin IP is never blocked.
{{% /notice %}}

The full path you will observe:

1. The attack hits the web app (or the AWS API).
2. The log reaches CloudWatch Logs and the subscription filter invokes the Detector.
3. The Detector writes the incident and `BLOCKED_IP#<ip>` to DynamoDB, emails through SNS, and sends a Telegram message.
4. The web app returns 403 to the blocked IP.
5. Within about one minute, WafSync adds the IP to the WAF IP set and CloudFront blocks it at the edge.

#### Content

- [Web application attacks](5.5.1-web-attacks/)
- [AWS account attacks (CloudTrail)](5.5.2-aws-account-attacks/)
- [Verify edge blocking with AWS WAF](5.5.3-verify-edge-blocking/)

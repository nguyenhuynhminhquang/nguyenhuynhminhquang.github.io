---
title: "Week 9 Worklog"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Build event-driven architectures with Amazon EventBridge.
* Protect web applications and APIs with AWS WAF & AWS Shield.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn Amazon EventBridge: <br> &emsp; + Event bus (default, custom) <br> &emsp; + Rules & event patterns <br> &emsp; + Targets <br> &emsp; + EventBridge Scheduler | 11/09/2026 | 11/09/2026 | <https://docs.aws.amazon.com/eventbridge/> |
| 3 | - **Practice:** <br> &emsp; + Create a rule that captures EC2 state-change events and logs them to CloudWatch Logs <br> &emsp; + Use EventBridge Scheduler to stop / start EC2 outside working hours via Systems Manager Automation | 11/10/2026 | 11/10/2026 | <https://docs.aws.amazon.com/eventbridge/> |
| 4 | - **Practice:** <br> &emsp; + Create a custom event bus and send events with PutEvents from AWS CLI <br> &emsp; + Use input transformers <br> &emsp; + Archive & replay events <br> &emsp; + Integrate API Gateway → EventBridge | 11/11/2026 | 11/11/2026 | <https://docs.aws.amazon.com/eventbridge/> |
| 5 | - Learn AWS WAF & Shield: <br> &emsp; + Web ACL, rules, rule groups <br> &emsp; + AWS Managed Rules (Core rule set, SQLi, Known bad inputs) <br> &emsp; + Rate-based rules <br> &emsp; + Shield Standard vs Shield Advanced | 11/12/2026 | 11/13/2026 | <https://docs.aws.amazon.com/waf/> |
| 6 | - **Practice:** <br> &emsp; + Create a Web ACL and associate it with the API Gateway stage <br> &emsp; + Configure rate limiting and geo blocking <br> &emsp; + Test with malicious / flooding requests <br> &emsp; + Send WAF logs to CloudWatch Logs | 11/13/2026 | 11/13/2026 | <https://docs.aws.amazon.com/waf/> |


### Week 9 Achievements:

* Understood event-driven architecture and the role of EventBridge in decoupling services.

* Automated operations with EventBridge:
  * Reacting to EC2 state changes
  * Scheduling EC2 stop/start to save cost
  * Custom events from applications and API Gateway

* Used archive & replay and input transformers to debug and reshape events.

* Protected the API with AWS WAF:
  * AWS Managed Rules against common attacks (SQLi, XSS...)
  * Rate-based rules against request flooding
  * Geo blocking

* Understood DDoS protection levels of Shield Standard and Shield Advanced.

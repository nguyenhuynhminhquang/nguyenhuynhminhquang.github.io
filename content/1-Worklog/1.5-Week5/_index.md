---
title: "Week 5 Worklog"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

* Monitor AWS resources and applications with Amazon CloudWatch.
* Manage EC2 instances securely with AWS Systems Manager without opening SSH.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn Amazon CloudWatch: <br> &emsp; + Metrics & Namespaces <br> &emsp; + Alarms <br> &emsp; + Dashboards <br> &emsp; + Logs (Log groups, Log streams, retention) | 10/12/2026 | 10/12/2026 | <https://docs.aws.amazon.com/cloudwatch/> |
| 3 | - **Practice:** <br> &emsp; + Install CloudWatch Agent on EC2 to collect memory / disk metrics and Nginx logs <br> &emsp; + Create a CPU alarm <br> &emsp; + Build a monitoring dashboard <br> &emsp; + Query logs with CloudWatch Logs Insights | 10/13/2026 | 10/13/2026 | <https://docs.aws.amazon.com/cloudwatch/> |
| 4 | - Learn AWS Systems Manager: <br> &emsp; + SSM Agent & Managed nodes <br> &emsp; + Session Manager <br> &emsp; + Run Command <br> &emsp; + Parameter Store | 10/14/2026 | 10/14/2026 | <https://docs.aws.amazon.com/systems-manager/> |
| 5 | - **Practice:** <br> &emsp; + Connect to a private EC2 via Session Manager (no Bastion, no port 22) <br> &emsp; + Use Run Command to update packages on multiple instances <br> &emsp; + Store configuration and secrets in Parameter Store (SecureString) | 10/15/2026 | 10/16/2026 | <https://docs.aws.amazon.com/systems-manager/> |
| 6 | - Overview of Patch Manager, State Manager and Automation <br> - **Practice:** <br> &emsp; + Send Session Manager session logs to CloudWatch Logs <br> &emsp; + Clean up resources and review the bill | 10/16/2026 | 10/16/2026 | <https://docs.aws.amazon.com/systems-manager/> |


### Week 5 Achievements:

* Understood the main CloudWatch features and used them to monitor EC2:
  * Default & custom metrics (CloudWatch Agent)
  * Alarms on thresholds
  * Dashboards
  * Centralized logs & Logs Insights queries

* Managed EC2 with Systems Manager instead of SSH, removing the need for a Bastion Host.

* Ran commands on many instances at once with Run Command.

* Stored application configuration and secrets centrally in Parameter Store.

* Audited Session Manager sessions through CloudWatch Logs.

---
title: "Week 3 Worklog"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

* Deploy and operate applications on EC2 inside a custom VPC.
* Use IAM Roles so that services access each other without long-term keys.
* Learn advanced VPC features: VPC Endpoints and VPC Flow Logs.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn EC2 advanced: <br> &emsp; + User Data <br> &emsp; + Instance Metadata Service (IMDSv2) <br> &emsp; + Launch Template <br> &emsp; + EBS Snapshot & custom AMI | 09/28/2026 | 09/28/2026 | <https://docs.aws.amazon.com/ec2/> |
| 3 | - **Practice:** <br> &emsp; + Create a Launch Template with User Data that installs Nginx <br> &emsp; + Create a custom AMI from a configured instance <br> &emsp; + Take an EBS snapshot and restore it to a new volume | 09/29/2026 | 09/29/2026 | <https://docs.aws.amazon.com/ec2/> |
| 4 | - Learn IAM Role for EC2: <br> &emsp; + Instance Profile <br> &emsp; + Trust policy & AssumeRole (STS) <br> - **Practice:** <br> &emsp; + Attach an IAM Role to EC2 to call AWS APIs without Access Keys | 09/30/2026 | 09/30/2026 | <https://docs.aws.amazon.com/iam/> |
| 5 | - Learn VPC Endpoints: <br> &emsp; + Gateway Endpoint <br> &emsp; + Interface Endpoint (AWS PrivateLink) <br> - Learn VPC Flow Logs and log destinations | 10/01/2026 | 10/02/2026 | <https://docs.aws.amazon.com/vpc/> |
| 6 | - **Practice:** <br> &emsp; + Create a Gateway Endpoint so private subnets reach AWS services without NAT <br> &emsp; + Enable VPC Flow Logs and send them to CloudWatch Logs <br> &emsp; + Read Flow Logs to analyze ACCEPT / REJECT traffic | 10/02/2026 | 10/02/2026 | <https://docs.aws.amazon.com/vpc/> |


### Week 3 Achievements:

* Automated EC2 configuration with User Data and Launch Templates.

* Created custom AMIs and EBS snapshots for backup and fast re-deployment.

* Understood how IAM Roles, Instance Profiles and STS provide temporary credentials:
  * No more hard-coded Access Keys on servers
  * Credentials rotated automatically via IMDSv2

* Configured VPC Endpoints to keep traffic to AWS services inside the AWS network and reduce NAT cost.

* Enabled and analyzed VPC Flow Logs to troubleshoot Security Group / NACL issues.

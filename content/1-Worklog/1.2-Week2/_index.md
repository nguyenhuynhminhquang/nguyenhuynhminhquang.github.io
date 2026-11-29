---
title: "Week 2 Worklog"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

* Understand identity and access management on AWS with IAM.
* Grasp core networking concepts and build a custom network with Amazon VPC.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn AWS IAM: <br> &emsp; + Users & Groups <br> &emsp; + Roles <br> &emsp; + Policies (AWS managed, customer managed, inline) <br> &emsp; + Principle of least privilege | 09/21/2026 | 09/21/2026 | <https://docs.aws.amazon.com/iam/> |
| 3 | - **Practice:** <br> &emsp; + Create IAM users & groups, attach policies <br> &emsp; + Enable MFA for root and IAM users <br> &emsp; + Write a custom JSON policy (Effect, Action, Resource, Condition) <br> &emsp; + Create an Access Key for an IAM user to use with AWS CLI instead of root | 09/22/2026 | 09/22/2026 | <https://docs.aws.amazon.com/iam/> |
| 4 | - Learn Amazon VPC: <br> &emsp; + CIDR & Subnets (public / private) <br> &emsp; + Route Table <br> &emsp; + Internet Gateway <br> &emsp; + NAT Gateway | 09/23/2026 | 09/23/2026 | <https://docs.aws.amazon.com/vpc/> |
| 5 | - Compare Security Group (stateful) and Network ACL (stateless) <br> - Overview of VPC Peering, Transit Gateway and VPC Endpoint <br> - Learn about Bastion Host | 09/24/2026 | 09/25/2026 | <https://docs.aws.amazon.com/vpc/> |
| 6 | - **Practice:** <br> &emsp; + Create a custom VPC with 2 public & 2 private subnets across 2 AZs <br> &emsp; + Configure Internet Gateway, NAT Gateway and route tables <br> &emsp; + Launch EC2 in public and private subnets, connect via Bastion Host | 09/25/2026 | 09/25/2026 | <https://docs.aws.amazon.com/vpc/> |


### Week 2 Achievements:

* Understood the main components of IAM and how AWS evaluates permissions:
  * Users, Groups, Roles
  * Identity-based vs resource-based policies
  * Explicit Deny > Allow > implicit Deny

* Secured the AWS account: enabled MFA, stopped using root access keys, used IAM users for daily work.

* Able to write and attach custom IAM policies following the least-privilege principle.

* Designed and built a custom VPC including:
  * Public / private subnets across multiple AZs
  * Internet Gateway & NAT Gateway
  * Route tables for each subnet type

* Clearly distinguished Security Group and Network ACL and applied them to control traffic.

* Successfully connected to an EC2 instance in a private subnet through a Bastion Host.

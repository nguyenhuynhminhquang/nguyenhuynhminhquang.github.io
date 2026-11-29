---
title: "Week 6 Worklog"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Understand NoSQL and Amazon DynamoDB.
* Design DynamoDB tables based on access patterns and operate them via Console & CLI.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn Amazon DynamoDB: <br> &emsp; + Tables, Items, Attributes <br> &emsp; + Partition key & Sort key <br> &emsp; + Data types <br> &emsp; + SQL vs NoSQL | 10/19/2026 | 10/19/2026 | <https://docs.aws.amazon.com/dynamodb/> |
| 3 | - Learn capacity & indexes: <br> &emsp; + On-demand vs Provisioned, RCU / WCU <br> &emsp; + Auto scaling <br> &emsp; + Local Secondary Index (LSI) <br> &emsp; + Global Secondary Index (GSI) | 10/20/2026 | 10/20/2026 | <https://docs.aws.amazon.com/dynamodb/> |
| 4 | - **Practice:** <br> &emsp; + Create tables via Console and AWS CLI <br> &emsp; + PutItem, GetItem, UpdateItem, DeleteItem <br> &emsp; + Query vs Scan <br> &emsp; + Condition & filter expressions | 10/21/2026 | 10/21/2026 | <https://docs.aws.amazon.com/dynamodb/> |
| 5 | - Learn DynamoDB advanced features: <br> &emsp; + Time To Live (TTL) <br> &emsp; + DynamoDB Streams <br> &emsp; + Backup & Point-in-time recovery (PITR) <br> &emsp; + Single-table design | 10/22/2026 | 10/23/2026 | <https://docs.aws.amazon.com/dynamodb/> |
| 6 | - **Practice:** <br> &emsp; + Design a table for a chat app (users – sessions – messages) with a GSI <br> &emsp; + Enable TTL and PITR <br> &emsp; + Access DynamoDB from EC2 via IAM Role & VPC Gateway Endpoint <br> &emsp; + Monitor throttling & consumed capacity in CloudWatch | 10/23/2026 | 10/23/2026 | <https://docs.aws.amazon.com/dynamodb/> |


### Week 6 Achievements:

* Understood how DynamoDB stores and partitions data, and when to choose NoSQL.

* Chose the right capacity mode and designed keys/indexes to avoid hot partitions.

* Performed CRUD, Query and Scan operations confidently with Console and AWS CLI.

* Designed a data model from access patterns for a real application:
  * Partition / sort key design
  * GSI for additional access patterns
  * TTL to expire old data automatically

* Protected data with PITR and monitored the table with CloudWatch metrics.

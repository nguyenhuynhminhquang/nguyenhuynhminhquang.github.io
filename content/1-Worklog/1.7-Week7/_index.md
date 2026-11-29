---
title: "Week 7 Worklog"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Build, deploy and manage APIs with Amazon API Gateway.
* Integrate API Gateway with backend services (DynamoDB, EC2) and monitor APIs.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn Amazon API Gateway: <br> &emsp; + REST API vs HTTP API vs WebSocket API <br> &emsp; + Resources, Methods, Stages <br> &emsp; + Integration types (AWS service, HTTP, Mock, VPC Link) | 10/26/2026 | 10/26/2026 | <https://docs.aws.amazon.com/apigateway/> |
| 3 | - Learn API Gateway features: <br> &emsp; + Request / response mapping templates <br> &emsp; + CORS <br> &emsp; + Throttling, Usage plans & API Keys <br> &emsp; + Caching | 10/27/2026 | 10/27/2026 | <https://docs.aws.amazon.com/apigateway/> |
| 4 | - **Practice:** <br> &emsp; + Create a REST API with direct AWS service integration to DynamoDB (PutItem / Query) <br> &emsp; + Create an IAM Role for API Gateway <br> &emsp; + Test the API with Postman / curl | 10/28/2026 | 10/28/2026 | <https://docs.aws.amazon.com/apigateway/> |
| 5 | - **Practice:** <br> &emsp; + Create an HTTP API connected to a backend on a private EC2 through VPC Link <br> &emsp; + Deploy to dev & prod stages <br> &emsp; + Use stage variables | 10/29/2026 | 10/30/2026 | <https://docs.aws.amazon.com/apigateway/> |
| 6 | - **Practice:** <br> &emsp; + Enable access logs & execution logs to CloudWatch <br> &emsp; + Analyze latency and 4XX / 5XX metrics <br> &emsp; + Configure throttling and a usage plan with API Keys | 10/30/2026 | 10/30/2026 | <https://docs.aws.amazon.com/apigateway/> |


### Week 7 Achievements:

* Understood the differences between REST, HTTP and WebSocket APIs and when to use each.

* Built a serverless-style API that writes/reads DynamoDB directly through API Gateway service integration.

* Exposed a private EC2 backend safely via VPC Link without making the instance public.

* Managed API lifecycle with stages and stage variables (dev / prod).

* Protected and observed APIs:
  * Throttling & usage plans
  * CORS configuration
  * Access logs and metrics in CloudWatch

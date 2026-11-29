---
title: "Week 8 Worklog"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Implement user authentication and authorization with Amazon Cognito.
* Secure APIs on API Gateway with Cognito.
* Review the knowledge of the first half of the internship and plan the final project.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn Amazon Cognito: <br> &emsp; + User Pools <br> &emsp; + Identity Pools <br> &emsp; + Tokens: ID, Access, Refresh (JWT) <br> &emsp; + OAuth 2.0 / OIDC flows | 11/02/2026 | 11/02/2026 | <https://docs.aws.amazon.com/cognito/> |
| 3 | - **Practice:** <br> &emsp; + Create a User Pool and App client <br> &emsp; + Configure sign-up / sign-in, email verification, password policy, MFA <br> &emsp; + Use the Managed Login (Hosted UI) | 11/03/2026 | 11/03/2026 | <https://docs.aws.amazon.com/cognito/> |
| 4 | - **Practice:** <br> &emsp; + Create a Cognito Authorizer for API Gateway <br> &emsp; + Call the API with a JWT token <br> &emsp; + Authorize with OAuth scopes and Cognito groups | 11/04/2026 | 11/04/2026 | <https://docs.aws.amazon.com/cognito/> |
| 5 | - Learn & practice Identity Pools: <br> &emsp; + Exchange tokens for temporary AWS credentials <br> &emsp; + IAM roles for authenticated / guest users <br> &emsp; + Allow each user to upload to their own S3 prefix | 11/05/2026 | 11/06/2026 | <https://docs.aws.amazon.com/cognito/> |
| 6 | - Mid-term review: <br> &emsp; + Review IAM, VPC, EC2, S3, CloudWatch, Systems Manager, DynamoDB, API Gateway, Cognito <br> &emsp; + Draft the architecture for the final project <br> &emsp; + Discuss and get feedback from mentor | 11/06/2026 | 11/06/2026 | <https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html> |


### Week 8 Achievements:

* Understood the roles of User Pools (authentication) and Identity Pools (AWS authorization).

* Built a complete sign-up / sign-in flow with email verification and MFA on Cognito.

* Secured API Gateway endpoints with a Cognito Authorizer:
  * Validated JWT tokens
  * Restricted access by scopes and groups

* Granted fine-grained, temporary AWS permissions to end users via Identity Pools.

* Consolidated the first-half knowledge and drafted the final project architecture with the mentor's feedback.

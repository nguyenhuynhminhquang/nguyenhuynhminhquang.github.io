---
title : "Introduction"
date : 2024-01-01
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
---

#### SIEM and SOAR

+ **SIEM (Security Information and Event Management)** collects logs from many sources into one place and analyzes them to detect suspicious activity.
+ **SOAR (Security Orchestration, Automation and Response)** reacts to detected incidents automatically, for example by blocking an attacker's IP address and alerting the team, without waiting for a human.
+ **LogSentinel** builds both on AWS, mostly with serverless services, so detection and alerting keep working even when the web server is stopped.

#### Workshop overview

In this workshop, you will deploy LogSentinel with AWS CDK and protect a sample web application running in one AWS Region (`ap-southeast-1`).

+ **Edge and web layer:** users reach the web app only through **Amazon CloudFront** and **AWS WAF**. The app runs on one **Amazon EC2** instance (Nginx + Flask) that also serves the **SOC Console**.
+ **Detection and response:** web app logs and **AWS CloudTrail** events flow into **Amazon CloudWatch Logs**. A **Lambda Detector** applies 20 detection rules (7 web app, 13 CloudTrail) plus 7 administrative alerts in real time, stores incidents in **Amazon DynamoDB**, alerts by **Amazon SNS** email and Telegram, and blocks attackers. Every minute, **Amazon EventBridge** runs **Lambda WafSync** to push blocked IPs to the WAF IP set.
+ **Identity, investigation and monitoring:** **Amazon Cognito** handles sign-in, 2FA and roles; **Amazon Athena** queries CloudTrail logs stored in **Amazon S3**; **CloudWatch Alarms** and **AWS Budgets** watch the system itself and its cost.

![LogSentinel architecture](/images/2-Proposal/logsentinel-architecture.png)

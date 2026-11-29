---
title: "Workshop"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Serverless SIEM and SOAR on AWS with LogSentinel

#### Overview

**LogSentinel** is a security monitoring (SIEM) and automated response (SOAR) system built on AWS. It helps small and medium businesses without a Security Operations Center detect attacks within seconds and respond automatically, without waiting for a human.

In this lab, you will learn how to deploy LogSentinel with **AWS CDK (Python)**, configure the AWS services it relies on, and then attack the system yourself to verify that it detects the attack, blocks the attacker, and alerts the administrators.

You will protect two kinds of targets, each watched through its own log source. Together they cover both the application running in the cloud and the AWS account that hosts it.

+ **Web application** - The CloudWatch Agent on Amazon EC2 sends web app logs to Amazon CloudWatch Logs. A Lambda Detector finds password guessing, SQL injection, repeated wrong 2FA codes and path scanning, then blocks the attacker's IP for 24 hours, including at the edge with AWS WAF on Amazon CloudFront.
+ **AWS account** - AWS CloudTrail records every API call in the account. The same Detector finds root sign-in, CloudTrail or KMS tampering and IAM privilege escalation, then alerts administrators through Amazon SNS email and Telegram.

#### Demo

+ **Demo video:** [LogSentinel demo](https://youtu.be/5wFSa2Bll0U)
+ **Source code:** [github.com/roseisred0-cell/log-sentinel](https://github.com/roseisred0-cell/log-sentinel)

#### Content

1. [Workshop overview](5.1-workshop-overview/)
2. [Prerequisite](5.2-prerequiste/)
3. [Deploy the infrastructure](5.3-deploy-infrastructure/)
4. [Sign-in, 2FA and role governance](5.4-identity-and-roles/)
5. [Simulate attacks and verify detection](5.5-attack-simulation/)
6. [SOC Console and AI assistant](5.6-soc-console-and-ai/)
7. [Investigate with Amazon Athena](5.7-investigate-with-athena/)
8. [Self-monitoring and cost control](5.8-monitoring-and-cost/)
9. [Clean up](5.9-cleanup/)

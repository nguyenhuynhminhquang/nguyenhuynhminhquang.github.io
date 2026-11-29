---
title : "Giới thiệu"
date : 2024-01-01
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
---

#### SIEM và SOAR

+ **SIEM (Security Information and Event Management)** thu thập log từ nhiều nguồn về một nơi và phân tích chúng để phát hiện hoạt động đáng ngờ.
+ **SOAR (Security Orchestration, Automation and Response)** tự động phản ứng với các sự cố được phát hiện, ví dụ khóa địa chỉ IP của kẻ tấn công và cảnh báo cho đội ngũ, không cần chờ con người.
+ **LogSentinel** xây dựng cả hai trên AWS, chủ yếu bằng dịch vụ serverless, nên việc phát hiện và cảnh báo vẫn hoạt động kể cả khi máy chủ web bị tắt.

#### Tổng quan workshop

Trong workshop này, bạn sẽ triển khai LogSentinel bằng AWS CDK và bảo vệ một ứng dụng web mẫu chạy trong một AWS Region (`ap-southeast-1`).

+ **Lớp biên và lớp web:** người dùng chỉ truy cập ứng dụng web qua **Amazon CloudFront** và **AWS WAF**. Ứng dụng chạy trên một máy **Amazon EC2** (Nginx + Flask), máy này cũng phục vụ **SOC Console**.
+ **Phát hiện và phản ứng:** log ứng dụng web và sự kiện **AWS CloudTrail** được đưa vào **Amazon CloudWatch Logs**. **Lambda Detector** áp dụng theo thời gian thực 20 luật phát hiện (7 luật web, 13 luật CloudTrail) cùng 7 cảnh báo quản trị, lưu sự cố vào **Amazon DynamoDB**, cảnh báo qua email **Amazon SNS** và Telegram, và khóa kẻ tấn công. Mỗi phút, **Amazon EventBridge** chạy **Lambda WafSync** để đẩy các IP bị khóa lên WAF IP set.
+ **Danh tính, điều tra và giám sát:** **Amazon Cognito** xử lý đăng nhập, 2FA và vai trò; **Amazon Athena** truy vấn log CloudTrail lưu trong **Amazon S3**; **CloudWatch Alarms** và **AWS Budgets** theo dõi chính hệ thống và chi phí của nó.

![Kiến trúc LogSentinel](/images/2-Proposal/logsentinel-architecture.png)

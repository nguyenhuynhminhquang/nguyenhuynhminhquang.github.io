---
title: "Blog 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Customers Upload ID Cards to S3 – Do You Know Which Bucket That File Is In?

### PII Guard: automatically detect and quarantine personal data with Amazon Macie

**Published in:** AWS Study Group VN (Facebook group)  
**Date:** November 16, 2026  
**Link:** [https://www.facebook.com/share/p/19RLLReMcv/](https://www.facebook.com/share/p/19RLLReMcv/)

![PII Guard on AWS – architecture](/images/3-BlogsPosted/3.2-Blog2/architecture.png)

### Summary

A salesperson exports a customer list with national ID card (CCCD) numbers to an Excel file and uploads it to a shared S3 bucket to send to a partner. Six months later, the file is still there and nobody remembers it. According to a Viettel Cyber Security report for Q3/2025 (covered by VOV), Vietnam recorded nearly 6.5 million leaked records, up 64% from the previous quarter.

The blog asks: if every file containing personal data were detected automatically, moved to a safe place and reported immediately, would that help? That is the idea behind **PII Guard**, built on AWS with **Amazon Macie, Amazon EventBridge and AWS Lambda**.

### 1. The problem

- Personal data rarely stays in one place. In companies that let customers upload records, contracts or ID documents, files are scattered across buckets, copied for processing and then forgotten. Nobody can say exactly which bucket contains ID card data.
- For attackers, each such file is ready-made loot. MITRE ATT&CK technique **T1530 (Data from Cloud Storage)** describes collecting data from cloud storage such as Amazon S3 and notes that misconfiguration is common. One public bucket is enough; no vulnerability needs to be exploited.
- Legally, Vietnam's **Personal Data Protection Law No. 91/2025/QH15** takes effect on January 1, 2026, together with **Decree 356/2025/ND-CP**, which replaces Decree 13/2023/ND-CP. According to VnEconomy, fines can reach VND 3 billion for organizations, and violations involving cross-border data transfer can reach 5% of the previous year's revenue.

PII Guard changes the question from *"Which bucket is public?"* to *"Which file contains personal data, and is it in the right place?"*. Uploads work as usual; when personal data is found, the file is moved to a quarantine bucket and the data owner is notified.

### 2. Architecture and components

The solution has three parts: an upload bucket where data comes in, a detection and processing pipeline, and a quarantine bucket that holds violating files.

| Service | Role |
|---|---|
| **Amazon S3** | The upload bucket receives files from the application; the quarantine bucket holds files that contain personal data. |
| **Amazon Macie** | Scans object content with managed data identifiers and custom data identifiers. |
| **Amazon EventBridge** | Receives Macie findings as events and filters them with a rule. |
| **AWS Lambda** | Reads the bucket name and object key from the event and moves the file to the quarantine bucket. |
| **AWS KMS** | Encrypts the quarantine bucket with its own key. |
| **Amazon SNS** | Emails the data owner when a file is quarantined. |

The key feature is the **custom data identifier**. For local formats such as ID card numbers, you define a regular expression plus keywords that must appear nearby and words to ignore. For example: 12 consecutive digits close to the word "CCCD" or "căn cước". Each job can use up to 30 custom data identifiers, which supplement the built-in managed data identifiers rather than replace them.

### 3. Detection, quarantine and alert flow

1. The application uploads files to the upload bucket as usual.
2. A **Scheduled** sensitive data discovery job runs daily on this bucket. After the first run, each run analyzes only objects created or changed since the previous run.
3. When it finds personal data, Macie creates a **sensitive data finding** and publishes it to EventBridge right after processing. The event has source `aws.macie`, detail-type `Macie Finding`, and carries the bucket name and object key in the `resourcesAffected` field.
4. An EventBridge rule matches this event type and invokes a Lambda function.
5. Lambda copies the object to the quarantine bucket, deletes the original from the upload bucket, and publishes a notification to an SNS topic.
6. The data owner receives an email stating which bucket, which file and which type of data.

Nobody has to remember to check every bucket; it is built into the pipeline.

### 4. Access control and audit

- Once one bucket collects every file with personal data, it becomes the most valuable target: whoever can read it can read everything sensitive.
- The quarantine bucket must block public access, be encrypted with its own KMS key, and allow very few readers. The Lambda IAM role should only allow four things: read and delete objects in the upload bucket, write objects to the quarantine bucket, and publish to one SNS topic.
- Notifications should contain only the bucket name, file name and data type. Putting the detected data itself into the email would turn the alert into a new leak.
- For audit, Macie findings record which file contains what and which job found it. Macie does not allow a job's configuration to be edited after it is created, which keeps an unchangeable history for later review. Sensitive data findings are not sent to AWS Security Hub by default; enable that if you want a central view.

### 5. Getting started in six steps

1. Enable Amazon Macie in the Region that holds the buckets to monitor.
2. Create custom data identifiers for ID card numbers and phone numbers, and test them with sample data before use.
3. Create the quarantine bucket: block public access, encrypt with its own KMS key, and limit who can read it.
4. Create a daily Scheduled discovery job on the upload bucket, using both managed and custom data identifiers.
5. Create the SNS topic, the quarantine Lambda function, and the EventBridge rule for Macie events.
6. Test with sample files in alert-only mode first, then turn on automatic quarantine.

### 6. Limitations

- **Macie does not analyze images, audio or video.** Photos of ID cards in JPG or PNG format pass through undetected. For applications that receive photos of documents, this is the biggest limitation.
- **Not real time.** The most frequent job schedule is daily, so a new file may sit in the upload bucket for almost a day before it is scanned.
- **Not every object is scanned.** Macie skips objects in S3 Glacier Deep Archive, S3 Express One Zone, and directory buckets.
- **Cost depends on volume.** In US East, a discovery job costs USD 1 per GB scanned plus USD 0.10 per bucket per month. Because a job cannot be edited after creation, a wrong configuration means creating a new job.
- **False alerts have consequences.** A regular expression that is too broad will quarantine the wrong files, and applications pointing to them will break. Define clearly who may restore files and in which cases.
- **A technical tool, not a compliance certificate.** Obligations under the Personal Data Protection Law still need to be reviewed separately with legal experts.

### Conclusion

Encryption and access control do not necessarily mean that data is under control. What matters is knowing where personal data is and whether it is in the right place. PII Guard is worth considering for companies that receive customer documents through S3, especially as PDF, Word, Excel or CSV files. Its real effectiveness depends on the quality of the custom data identifiers, the scan frequency, and whether the application accepts photos of documents. Protecting personal data is not only about locking the door; it is also about knowing what is inside the house.

### Sources cited in the blog

- [Amazon Macie User Guide – Supported storage classes and formats](https://docs.aws.amazon.com/macie/latest/user/discovery-supported-storage.html)
- [Amazon Macie User Guide – Creating a sensitive data discovery job](https://docs.aws.amazon.com/macie/latest/user/discovery-jobs-create.html)
- [Amazon Macie Pricing](https://aws.amazon.com/macie/pricing/)
- [LuatVietnam – Luật Bảo vệ dữ liệu cá nhân mới nhất và văn bản hướng dẫn](https://luatvietnam.vn/linh-vuc-khac/luat-bao-ve-du-lieu-ca-nhan-moi-nhat-va-van-ban-huong-dan-883-106497-article.html)

### Screenshots of the post

![Blog post – part 1](/images/3-BlogsPosted/3.2-Blog2/post-1.png)

![Blog post – part 2](/images/3-BlogsPosted/3.2-Blog2/post-2.png)

![Blog post – part 3](/images/3-BlogsPosted/3.2-Blog2/post-3.png)

![Blog post – part 4](/images/3-BlogsPosted/3.2-Blog2/post-4.png)

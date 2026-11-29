---
title : "Investigate with Amazon Athena"
date : 2024-01-01
weight : 7
chapter : false
pre : " <b> 5.7. </b> "
---

Alerts tell you *that* something happened. To find out *what else* the attacker did, an analyst needs to search the full history. CloudTrail writes original log files to the S3 archive bucket (kept for 30 days), and **Amazon Athena** lets you query them with SQL without loading them anywhere.

+ **Athena** reads CloudTrail files directly from S3 and writes results to the `athena-results/` prefix of the same bucket.
+ **AWS Glue Data Catalog** holds only the table definition (schema). No data is copied.
+ The LogSentinel **workgroup** limits every query to **1 GB of data scanned**, so a careless query cannot run up a large bill.
+ The stack provides **5 read-only sample queries** (saved queries).

#### 1. Open the LogSentinel workgroup

1. Open the **Amazon Athena console** (`ap-southeast-1`) **→ Query editor**.
2. In the **Workgroup** drop-down list, select the LogSentinel workgroup.
3. Under **Administration → Workgroups**, choose `logsentinel`. In the **Execution controls** tab, confirm that **Data scanned limit** is **1 GB** (per query).

![athena workgroup](/images/5-Workshop/5.7-Investigate-with-Athena/workgroup.png)

#### 2. Run the saved queries

Open the **Saved queries** tab, choose a query, and choose **Run**. Below are examples of the kinds of questions they answer (replace `<CLOUDTRAIL_TABLE>` with the table name shown in the editor's left panel):

**Recent IAM changes**

```sql
SELECT eventtime, eventname, useridentity.arn AS actor, sourceipaddress
FROM <CLOUDTRAIL_TABLE>
WHERE eventsource = 'iam.amazonaws.com'
  AND eventname IN ('CreateUser', 'AttachUserPolicy', 'PutUserPolicy', 'CreateAccessKey')
ORDER BY eventtime DESC
LIMIT 50;
```

**Root user activity**

```sql
SELECT eventtime, eventname, sourceipaddress, awsregion
FROM <CLOUDTRAIL_TABLE>
WHERE useridentity.type = 'Root'
ORDER BY eventtime DESC
LIMIT 50;
```

**Failed (access denied) API calls by IP**

```sql
SELECT sourceipaddress, count(*) AS denied_calls
FROM <CLOUDTRAIL_TABLE>
WHERE errorcode IN ('AccessDenied', 'UnauthorizedOperation')
GROUP BY sourceipaddress
ORDER BY denied_calls DESC
LIMIT 20;
```

The result lists the recent IAM changes in your account, for example the roles and policies that CDK created during deployment (`CreateRole`, `AttachRolePolicy`, `PutRolePolicy`) and MFA changes such as `CreateVirtualMFADevice` and `EnableMFADevice`. If you completed section 5.5.2, the `CreateUser`, `AttachUserPolicy`, and `CreateAccessKey` events of the test user also appear here.

![athena result](/images/5-Workshop/5.7-Investigate-with-Athena/query-result.png)

{{% notice tip %}}
Look at **Data scanned** under each result. Adding a time filter (or partition filter, if the table is partitioned) to the `WHERE` clause reduces the data scanned and therefore the cost (USD 5 per TB scanned).
{{% /notice %}}

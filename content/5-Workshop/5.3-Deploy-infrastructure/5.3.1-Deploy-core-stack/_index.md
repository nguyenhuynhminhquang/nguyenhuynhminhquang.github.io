---
title : "Deploy the core stack"
date : 2024-01-01
weight : 1
chapter : false
pre : " <b> 5.3.1 </b> "
---

1. From the project folder (with the virtual environment activated), list the stacks and synthesize the CloudFormation templates:

```bash
cdk ls
cdk synth -c admin_cidr=<YOUR_IP>/32 > /dev/null
```

`cdk synth` should finish without errors. If it fails, fix the error before deploying.

2. Deploy in direct mode:

```bash
cdk deploy --all -c admin_cidr=<YOUR_IP>/32 -c alert_email=<YOUR_EMAIL>
```

CDK shows the IAM and security group changes it is about to make. Review them and type `y` to continue. The first deployment takes about 10–15 minutes.

![CloudFormation stacks](/images/5-Workshop/5.3-Deploy-infrastructure/cloudformation-stacks.png)

3. When the deployment finishes, CDK prints the stack **Outputs** (for example, the web URL, the incident table name, and the secret ARNs). Copy them into a text file; you will need them in later sections. You can view them again at any time in the **AWS CloudFormation console → Stacks → LogSentinelStack → Outputs** tab.

![stack outputs](/images/5-Workshop/5.3-Deploy-infrastructure/stack-outputs.png)

#### Verify the resources

Open each console in Region **Asia Pacific (Singapore) `ap-southeast-1`** and confirm:

| Console | What to check |
|---|---|
| **EC2 → Instances** | One instance in `ap-southeast-1a`, state *Running*. Under **Details**, *IMDSv2* is *Required*. Under **Storage**, the EBS volume is *Encrypted*. |
| **CloudWatch → Log groups** | `/logsentinel/sample-app` and `/logsentinel/cloudtrail`. Each has a **Subscription filter** pointing to the Detector Lambda. |
| **Lambda → Functions** | The Detector and Governance functions. |
| **DynamoDB → Tables** | The incident table, with **Time to Live** enabled and encryption using a customer managed KMS key. |
| **CloudTrail → Trails** | A multi-Region trail with **Log file validation** enabled, KMS encryption, and CloudWatch Logs delivery. |
| **Cognito → User pools** | The LogSentinel user pool. |

![EC2 instance](/images/5-Workshop/5.3-Deploy-infrastructure/ec2-instance.png)

![LogSentinel log groups](/images/5-Workshop/5.3-Deploy-infrastructure/log-groups.png)

![subscription filter](/images/5-Workshop/5.3-Deploy-infrastructure/subscription-filter.png)

![Lambda functions](/images/5-Workshop/5.3-Deploy-infrastructure/lambda-functions.png)

![DynamoDB incident table](/images/5-Workshop/5.3-Deploy-infrastructure/dynamodb-table.png)

![CloudTrail trail](/images/5-Workshop/5.3-Deploy-infrastructure/cloudtrail-trail.png)

{{% notice tip %}}
You can open a shell on the instance without SSH: **EC2 → select the instance → Connect → Session Manager → Connect**. Port 22 is not open in the security group.
{{% /notice %}}

4. Check that the web services are running. In a Session Manager shell:

```bash
sudo systemctl status nginx --no-pager
sudo systemctl status amazon-cloudwatch-agent --no-pager
```

Both services should be *active (running)*.

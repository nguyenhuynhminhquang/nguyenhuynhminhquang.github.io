---
title : "Triển khai stack chính"
date : 2024-01-01
weight : 1
chapter : false
pre : " <b> 5.3.1 </b> "
---

1. Từ thư mục dự án (đã kích hoạt môi trường ảo), liệt kê các stack và tổng hợp template CloudFormation:

```bash
cdk ls
cdk synth -c admin_cidr=<YOUR_IP>/32 > /dev/null
```

`cdk synth` phải chạy xong mà không có lỗi. Nếu thất bại, hãy sửa lỗi trước khi triển khai.

2. Triển khai ở chế độ trực tiếp:

```bash
cdk deploy --all -c admin_cidr=<YOUR_IP>/32 -c alert_email=<YOUR_EMAIL>
```

CDK hiển thị các thay đổi về IAM và security group sắp thực hiện. Xem lại và gõ `y` để tiếp tục. Lần triển khai đầu tiên mất khoảng 10–15 phút.

![Các stack CloudFormation](/images/5-Workshop/5.3-Deploy-infrastructure/cloudformation-stacks.png)

3. Khi triển khai xong, CDK in ra **Outputs** của stack (ví dụ URL web, tên bảng sự cố và ARN của các secret). Sao chép chúng vào một file văn bản; bạn sẽ cần chúng ở các phần sau. Bạn có thể xem lại bất cứ lúc nào trong **AWS CloudFormation console → Stacks → LogSentinelStack →** tab **Outputs**.

![Outputs của stack](/images/5-Workshop/5.3-Deploy-infrastructure/stack-outputs.png)

#### Kiểm tra tài nguyên

Mở từng console ở Region **Asia Pacific (Singapore) `ap-southeast-1`** và xác nhận:

| Console | Cần kiểm tra |
|---|---|
| **EC2 → Instances** | Một máy ở `ap-southeast-1a`, trạng thái *Running*. Trong **Details**, *IMDSv2* là *Required*. Trong **Storage**, ổ EBS ở trạng thái *Encrypted*. |
| **CloudWatch → Log groups** | `/logsentinel/sample-app` và `/logsentinel/cloudtrail`. Mỗi log group có một **Subscription filter** trỏ tới Lambda Detector. |
| **Lambda → Functions** | Hàm Detector và hàm Governance. |
| **DynamoDB → Tables** | Bảng sự cố, đã bật **Time to Live** và mã hóa bằng customer managed KMS key. |
| **CloudTrail → Trails** | Một trail đa Region, đã bật **Log file validation**, mã hóa KMS và gửi log về CloudWatch Logs. |
| **Cognito → User pools** | User pool của LogSentinel. |

![Máy EC2](/images/5-Workshop/5.3-Deploy-infrastructure/ec2-instance.png)

![Các log group của LogSentinel](/images/5-Workshop/5.3-Deploy-infrastructure/log-groups.png)

![Subscription filter](/images/5-Workshop/5.3-Deploy-infrastructure/subscription-filter.png)

![Các hàm Lambda](/images/5-Workshop/5.3-Deploy-infrastructure/lambda-functions.png)

![Bảng sự cố DynamoDB](/images/5-Workshop/5.3-Deploy-infrastructure/dynamodb-table.png)

![Trail CloudTrail](/images/5-Workshop/5.3-Deploy-infrastructure/cloudtrail-trail.png)

{{% notice tip %}}
Bạn có thể mở shell trên máy mà không cần SSH: **EC2 → chọn máy → Connect → Session Manager → Connect**. Cổng 22 không được mở trong security group.
{{% /notice %}}

4. Kiểm tra các dịch vụ web đang chạy. Trong shell Session Manager:

```bash
sudo systemctl status nginx --no-pager
sudo systemctl status amazon-cloudwatch-agent --no-pager
```

Cả hai dịch vụ phải ở trạng thái *active (running)*.

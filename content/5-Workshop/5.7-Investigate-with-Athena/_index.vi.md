---
title : "Điều tra với Amazon Athena"
date : 2024-01-01
weight : 7
chapter : false
pre : " <b> 5.7. </b> "
---

Cảnh báo cho bạn biết *có* chuyện gì đó đã xảy ra. Để biết kẻ tấn công *còn làm gì khác*, analyst cần tìm kiếm trong toàn bộ lịch sử. CloudTrail ghi các file log gốc vào bucket lưu trữ S3 (giữ trong 30 ngày), và **Amazon Athena** cho phép truy vấn chúng bằng SQL mà không cần nạp dữ liệu vào đâu cả.

+ **Athena** đọc trực tiếp các file CloudTrail trên S3 và ghi kết quả vào prefix `athena-results/` của cùng bucket.
+ **AWS Glue Data Catalog** chỉ giữ định nghĩa bảng (schema). Không có dữ liệu nào bị sao chép.
+ **Workgroup** của LogSentinel giới hạn mỗi truy vấn ở **1 GB dữ liệu được quét**, nên một truy vấn bất cẩn không thể tạo ra hóa đơn lớn.
+ Stack cung cấp sẵn **5 truy vấn mẫu chỉ đọc** (saved query).

#### 1. Mở workgroup của LogSentinel

1. Mở **Amazon Athena console** (`ap-southeast-1`) **→ Query editor**.
2. Trong danh sách **Workgroup**, chọn workgroup của LogSentinel.
3. Trong **Administration → Workgroups**, chọn `logsentinel`. Ở tab **Execution controls**, xác nhận **Data scanned limit** là **1 GB** (mỗi truy vấn).

![Workgroup Athena](/images/5-Workshop/5.7-Investigate-with-Athena/workgroup.png)

#### 2. Chạy các truy vấn mẫu

Mở tab **Saved queries**, chọn một truy vấn rồi chọn **Run**. Dưới đây là ví dụ về các loại câu hỏi mà chúng trả lời (thay `<CLOUDTRAIL_TABLE>` bằng tên bảng hiển thị ở khung bên trái của trình soạn truy vấn):

**Các thay đổi IAM gần đây**

```sql
SELECT eventtime, eventname, useridentity.arn AS actor, sourceipaddress
FROM <CLOUDTRAIL_TABLE>
WHERE eventsource = 'iam.amazonaws.com'
  AND eventname IN ('CreateUser', 'AttachUserPolicy', 'PutUserPolicy', 'CreateAccessKey')
ORDER BY eventtime DESC
LIMIT 50;
```

**Hoạt động của root user**

```sql
SELECT eventtime, eventname, sourceipaddress, awsregion
FROM <CLOUDTRAIL_TABLE>
WHERE useridentity.type = 'Root'
ORDER BY eventtime DESC
LIMIT 50;
```

**Các lệnh gọi API bị từ chối (access denied) theo IP**

```sql
SELECT sourceipaddress, count(*) AS denied_calls
FROM <CLOUDTRAIL_TABLE>
WHERE errorcode IN ('AccessDenied', 'UnauthorizedOperation')
GROUP BY sourceipaddress
ORDER BY denied_calls DESC
LIMIT 20;
```

Kết quả liệt kê các thay đổi IAM gần đây trong tài khoản, ví dụ các role và policy mà CDK tạo trong lúc triển khai (`CreateRole`, `AttachRolePolicy`, `PutRolePolicy`) và các thay đổi MFA như `CreateVirtualMFADevice` và `EnableMFADevice`. Nếu bạn đã làm mục 5.5.2, các sự kiện `CreateUser`, `AttachUserPolicy` và `CreateAccessKey` của user thử nghiệm cũng xuất hiện ở đây.

![Kết quả Athena](/images/5-Workshop/5.7-Investigate-with-Athena/query-result.png)

{{% notice tip %}}
Xem **Data scanned** bên dưới mỗi kết quả. Thêm bộ lọc thời gian (hoặc bộ lọc partition, nếu bảng có partition) vào mệnh đề `WHERE` sẽ giảm lượng dữ liệu được quét và do đó giảm chi phí (5 USD cho mỗi TB được quét).
{{% /notice %}}

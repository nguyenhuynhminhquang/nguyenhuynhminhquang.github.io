---
title: "Worklog Tuần 4"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Nắm vững lưu trữ object với Amazon S3.
* Bảo mật dữ liệu S3, quản lý vòng đời dữ liệu; host static website trên S3.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu Amazon S3: <br> &emsp; + Bucket, Object, Key, Prefix <br> &emsp; + Các storage class (Standard, IA, One Zone-IA, Glacier, Intelligent-Tiering) <br> &emsp; + Độ bền, độ sẵn sàng & mô hình nhất quán | 05/10/2026 | 05/10/2026 | <https://docs.aws.amazon.com/s3/> |
| 3 | - Tìm hiểu bảo mật S3: <br> &emsp; + Block Public Access <br> &emsp; + Bucket Policy và IAM Policy <br> &emsp; + Mã hóa: SSE-S3, SSE-KMS <br> &emsp; + Presigned URL | 06/10/2026 | 06/10/2026 | <https://docs.aws.amazon.com/s3/> |
| 4 | - Tìm hiểu quản lý dữ liệu S3: <br> &emsp; + Versioning <br> &emsp; + Lifecycle rule <br> &emsp; + Replication (CRR / SRR) <br> &emsp; + Event Notifications | 07/10/2026 | 07/10/2026 | <https://docs.aws.amazon.com/s3/> |
| 5 | - **Thực hành:** <br> &emsp; + Host static website trên S3 <br> &emsp; + Viết bucket policy cho phép public read website <br> &emsp; + Sử dụng AWS CLI: s3 cp / sync / ls, s3api, s3 presign | 08/10/2026 | 09/10/2026 | <https://docs.aws.amazon.com/s3/> |
| 6 | - **Thực hành:** <br> &emsp; + Bật Versioning và khôi phục object đã xóa <br> &emsp; + Tạo lifecycle rule chuyển object sang S3 IA / Glacier <br> &emsp; + Truy cập S3 từ EC2 private qua Gateway Endpoint bằng IAM Role | 09/10/2026 | 09/10/2026 | <https://docs.aws.amazon.com/s3/> |


### Kết quả đạt được tuần 4:

* Hiểu các khái niệm của S3 và chọn được storage class phù hợp theo tần suất truy cập và chi phí.

* Áp dụng các best practice bảo mật S3:
  * Giữ Block Public Access cho bucket private
  * Kết hợp bucket policy & IAM policy
  * Bật mã hóa mặc định
  * Chia sẻ object tạm thời bằng Presigned URL

* Host thành công static website trên S3.

* Quản lý dữ liệu bằng Versioning và Lifecycle rule để bảo vệ dữ liệu và tối ưu chi phí lưu trữ.

* Thành thạo AWS CLI cho các thao tác S3 (upload, sync, list, presign).

* Truy cập S3 riêng tư từ private subnet qua VPC Gateway Endpoint.

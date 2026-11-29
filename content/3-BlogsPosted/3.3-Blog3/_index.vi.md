---
title: "Blog 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# [AWS Troubleshooting] 3 lý do S3 trả về "Access Denied" dù IAM policy đã cho phép

### Tìm lớp policy đang chặn request: bucket policy, KMS key, hay các lớp chặn phía trên IAM

**Đăng tại:** AWS Study Group VN (nhóm Facebook)  
**Link:** [https://www.facebook.com/share/p/14zw9LrEi9W/](https://www.facebook.com/share/p/14zw9LrEi9W/)

![S3 Access Denied – những chỗ request có thể bị chặn](/images/3-BlogsPosted/3.3-Blog3/architecture.png)

### Tóm tắt

Bạn gắn cho IAM user một policy cho phép `s3:GetObject`, chạy `aws s3 cp` để tải file, và vẫn nhận lỗi `An error occurred (AccessDenied)`. Gần như ai học AWS cũng gặp lỗi này ít nhất một lần.

Lý do là IAM policy chỉ là một trong nhiều lớp mà AWS kiểm tra. Theo tài liệu IAM, một request chỉ được cho phép khi có ít nhất một policy cho phép nó, và chỉ cần một câu lệnh Deny tường minh ở bất kỳ policy nào là ghi đè mọi Allow.

Bài blog trình bày ba lý do phổ biến khiến S3 từ chối một request mà IAM policy cho phép, và cách sửa từng lý do. Các số trên sơ đồ khớp với ba mục bên dưới.

### 1. Bucket policy có câu lệnh Deny

Nhiều bucket được tạo sẵn các câu lệnh Deny để bảo vệ: chỉ cho truy cập qua HTTPS (`aws:SecureTransport`), chỉ qua một VPC endpoint (`aws:SourceVpce`), hoặc chỉ từ một dải IP (`aws:SourceIp`). Request không thỏa điều kiện sẽ bị chặn, dù IAM policy cho phép. Tài liệu S3 cũng lưu ý rằng Allow trong bucket policy chỉ áp dụng cho các object thuộc tài khoản chủ bucket, còn Deny áp dụng cho mọi object.

**Cách sửa:**

- Xem bucket policy: `aws s3api get-bucket-policy --bucket <bucket-name>`
- Tìm các câu lệnh `"Effect": "Deny"` và đọc kỹ phần `Condition`. Request của bạn có dùng HTTPS không, có đến từ đúng IP không, có đi qua đúng VPC endpoint không?
- Sửa điều kiện hoặc thêm ngoại lệ cho role cần truy cập. Đừng xóa cả câu lệnh Deny; nó thường được đặt ở đó có lý do.

### 2. Object được mã hóa bằng KMS key mà bạn không dùng được

Với object mã hóa SSE-KMS, chỉ có `s3:GetObject` là chưa đủ. Tải xuống còn cần `kms:Decrypt`, tải lên cần `kms:GenerateDataKey`, còn multipart upload cần cả hai. Lỗi này rất phổ biến vì người ta kiểm tra quyền S3 mà quên mất KMS.

**Cách sửa:**

- Kiểm tra key nào đang mã hóa object: `aws s3api head-object --bucket <bucket-name> --key <object-key>`, rồi xem trường `SSEKMSKeyId`.
- Thêm `kms:Decrypt` (để đọc) hoặc `kms:GenerateDataKey` (để ghi) vào IAM policy, với `Resource` là ARN đầy đủ của key.
- Nếu dùng customer managed key, hãy kiểm tra cả key policy. Muốn chia sẻ object với tài khoản khác thì bắt buộc dùng customer managed key, vì key mặc định `aws/s3` không chia sẻ được giữa các tài khoản.

### 3. Một lớp phía trên IAM policy chặn request

Một số loại policy không cấp quyền mà chỉ đặt mức tối đa được phép: **service control policy (SCP)** và **resource control policy (RCP)** trong AWS Organizations, **permissions boundary** trên user hoặc role, và **VPC endpoint policy** khi truy cập S3 qua VPC endpoint. IAM policy cho phép nhiều đến đâu cũng không vượt được các giới hạn này.

**Cách sửa:**

- Kiểm tra user hoặc role có permissions boundary không. Quyền thực tế là phần giao giữa IAM policy và boundary.
- Nếu tài khoản thuộc AWS Organizations, nhờ quản trị viên kiểm tra các SCP và RCP đang áp dụng.
- Nếu ứng dụng chạy trong VPC và đi qua VPC endpoint, kiểm tra endpoint policy có cho phép bucket và hành động đó không.

### 💡 Tìm đúng nguyên nhân mà không cần đoán

Từ tháng 8/2024, lỗi 403 của S3 cho biết loại policy nào đã từ chối request, và sau đó được mở rộng cho các request trong cùng một AWS Organization. Ví dụ: `...is not authorized to perform: s3:GetObject... with an explicit deny in a resource-based policy`. Đọc vậy là biết ngay cần mở bucket policy, thay vì thử sai bằng cách sửa IAM policy.

Vài điều cần biết về các thông báo chi tiết này:

- Chúng chỉ xuất hiện với request từ cùng tài khoản hoặc cùng tổ chức. Request từ tài khoản ngoài tổ chức chỉ nhận "Access Denied" chung chung.
- Chúng không xuất hiện khi VPC endpoint policy chặn request. Nếu thấy lỗi chung chung bên trong VPC, hãy nghi endpoint policy trước.
- Nếu có nhiều lý do cùng lúc, thông báo chỉ nêu một. Sửa xong một vấn đề, vấn đề tiếp theo có thể xuất hiện.

Ba công cụ khác đáng dùng:

- **`aws sts get-caller-identity`**: xác nhận bạn đang chạy lệnh dưới user hoặc role nào. Khá thường xuyên, "Access Denied" chỉ có nghĩa là bạn đang dùng nhầm profile.
- **AWS CloudTrail**: lý do bị từ chối cũng được ghi lại trong log.
- **IAM Policy Simulator**: thử một policy trước khi áp dụng thật.

### Kết luận

Lần tới gặp Access Denied, đừng vội thêm `s3:*` vào IAM policy. Hãy đọc thông báo lỗi trước, rồi lần lượt kiểm tra bucket policy, KMS key và các lớp chặn phía trên IAM. Cách này sửa đúng chỗ và tránh cấp cho ai đó nhiều quyền hơn mức cần thiết. Hy vọng ba mẹo này giúp bạn tiết kiệm vài giờ lục tìm trong đống policy.

### Nguồn tham khảo trong bài

- [Amazon S3 User Guide – Troubleshoot access denied (403 Forbidden) errors in Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/troubleshoot-403-errors.html)
- [IAM User Guide – Policy evaluation for requests within a single account](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic_policy-eval-basics.html)
- [Amazon S3 User Guide – Using server-side encryption with AWS KMS keys (SSE-KMS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html)
- [AWS – Amazon S3 adds additional context to HTTP 403 Access Denied error messages](https://aws.amazon.com/about-aws/whats-new/2024/08/amazon-s3-http-403-access-denied-error-messages)

---
title: "Các bài blogs đã đăng"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Trong thời gian thực tập, tôi đã đăng ba bài blog về bảo mật cloud và xử lý sự cố trên [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj).

###  [Blog 1 - Lộ API key lên GitHub lúc nửa đêm – Ai sẽ xoay vòng key?](3.1-Blog1/)
Blog này hướng dẫn cách tự động phát hiện và vô hiệu hóa một AWS access key bị lộ lên repository công khai. AWS Health và Amazon GuardDuty phát hiện việc key bị lộ hoặc bị dùng bất thường, Amazon EventBridge gọi một hàm AWS Lambda để vô hiệu hóa key, kiểm tra hoạt động của key trong AWS CloudTrail và kích hoạt xoay vòng secret trong AWS Secrets Manager, còn Amazon SNS báo cho đội bảo mật. Bài viết cũng nói về phân quyền tối thiểu cho hàm phản ứng và các giới hạn của cách làm này. [Đọc bài trên Facebook](https://www.facebook.com/share/p/1DuCpT2rHV/).

###  [Blog 2 - Khách hàng tải CCCD lên S3 – Bạn có biết file đó nằm ở bucket nào?](3.2-Blog2/)
Blog này giới thiệu PII Guard, một pipeline tự động phát hiện và cách ly dữ liệu cá nhân lưu trên Amazon S3. Amazon Macie quét bucket tải lên mỗi ngày bằng managed data identifier và custom data identifier (ví dụ số CCCD của Việt Nam), Amazon EventBridge chuyển từng finding tới một hàm AWS Lambda để chuyển file sang bucket cách ly được mã hóa bằng KMS, và Amazon SNS báo cho chủ sở hữu dữ liệu. Bài viết cũng bàn về Luật Bảo vệ dữ liệu cá nhân của Việt Nam, phân quyền tối thiểu và các giới hạn của Macie. [Đọc bài trên Facebook](https://www.facebook.com/share/p/19RLLReMcv/).

###  [Blog 3 - 3 lý do S3 trả về "Access Denied" dù IAM policy đã cho phép](3.3-Blog3/)
Blog xử lý sự cố này giải thích vì sao Amazon S3 vẫn có thể từ chối một request mà IAM policy cho phép: bucket policy có câu lệnh Deny, object được mã hóa SSE-KMS bằng key mà người gọi không dùng được (thiếu `kms:Decrypt` hoặc `kms:GenerateDataKey`), hoặc một lớp chặn phía trên IAM như SCP, RCP, permissions boundary hay VPC endpoint policy. Bài viết cũng hướng dẫn đọc thông báo lỗi 403 chi tiết và dùng `aws sts get-caller-identity`, AWS CloudTrail và IAM Policy Simulator để tìm đúng nguyên nhân thay vì thêm `s3:*`. [Đọc bài trên Facebook](https://www.facebook.com/share/p/14zw9LrEi9W/).

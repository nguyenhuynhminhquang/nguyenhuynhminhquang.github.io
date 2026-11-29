---
title: "Tự đánh giá"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Trong thời gian thực tập tại chương trình **First Cloud AI Journey (FCAJ)** từ **14/09/2026** đến **14/12/2026**, tôi đã có cơ hội học AWS từ những kiến thức nền tảng và áp dụng vào một dự án thực tế trên một tài khoản AWS thật.

Tôi là **trưởng nhóm** của **LogSentinel**, hệ thống giám sát log tập trung (SIEM) và phản ứng tự động (SOAR) trên AWS dành cho doanh nghiệp vừa và nhỏ. LogSentinel thu thập log ứng dụng web và hoạt động AWS CloudTrail, phát hiện tấn công bằng 20 luật, tự động khóa IP tấn công ở ba lớp (ứng dụng web, Lambda Detector và AWS WAF trên CloudFront), và cảnh báo quản trị viên qua email, Telegram và SOC Console có trợ lý AI chỉ đọc. Toàn bộ hạ tầng được viết bằng AWS CDK (Python), chạy ở `ap-southeast-1` với chi phí khoảng 28–30 USD mỗi tháng ở chế độ edge.

Với vai trò trưởng nhóm, tôi phụ trách:

- **Kiến trúc và thiết kế:** chọn dịch vụ, vẽ sơ đồ kiến trúc, định nghĩa hợp đồng định dạng log giữa ứng dụng web và Detector, và rà soát thiết kế theo AWS Well-Architected Framework.
- **Lập kế hoạch và điều phối:** chia công việc thành các giai đoạn (pipeline phát hiện → phản ứng tự động → SOC Console, danh tính và AI → điều tra, giám sát và gia cố), giao việc và theo dõi tiến độ theo lộ trình 12 tuần.
- **Chất lượng và bảo mật:** giữ cho bộ test (873 test tự động, trong đó 197 kịch bản red-team) luôn chạy đạt trước mỗi lần triển khai, và rà soát IAM đặc quyền tối thiểu, mã hóa và cách quản lý secret.
- **Tài liệu và thuyết trình:** viết bản đề xuất, hướng dẫn workshop và ước tính chi phí, và thuyết trình dự án.

Qua dự án này, tôi đã cải thiện các kỹ năng **kiến trúc cloud, AWS CDK, thiết kế serverless và hướng sự kiện, bảo mật cloud, ước tính chi phí, viết tài liệu kỹ thuật và lãnh đạo nhóm**. Ngoài dự án, tôi đã tham gia ba sự kiện AWS và đăng ba bài blog về bảo mật cloud trên AWS Study Group.

Để phản ánh một cách khách quan quá trình thực tập, tôi xin tự đánh giá bản thân dựa trên các tiêu chí dưới đây:

| STT | Tiêu chí                            | Mô tả                                                                                            | Tốt | Khá | Trung bình |
| --- | ----------------------------------- | ------------------------------------------------------------------------------------------------ | --- | --- | ---------- |
| 1   | **Kiến thức và kỹ năng chuyên môn** | Hiểu biết về ngành, áp dụng kiến thức vào thực tế, kỹ năng sử dụng công cụ, chất lượng công việc | ✅   | ☐   | ☐          |
| 2   | **Khả năng học hỏi**                | Tiếp thu kiến thức mới, học hỏi nhanh                                                            | ✅   | ☐   | ☐          |
| 3   | **Chủ động**                        | Tự tìm hiểu, nhận nhiệm vụ mà không chờ chỉ dẫn                                                  | ✅   | ☐   | ☐          |
| 4   | **Tinh thần trách nhiệm**           | Hoàn thành công việc đúng hạn, đảm bảo chất lượng                                                | ✅   | ☐   | ☐          |
| 5   | **Kỷ luật**                         | Tuân thủ giờ giấc, nội quy, quy trình làm việc                                                   | ☐   | ✅   | ☐          |
| 6   | **Tính cầu tiến**                   | Sẵn sàng nhận feedback và cải thiện bản thân                                                     | ✅   | ☐   | ☐          |
| 7   | **Giao tiếp**                       | Trình bày ý tưởng, báo cáo công việc rõ ràng                                                     | ☐   | ✅   | ☐          |
| 8   | **Hợp tác nhóm**                    | Làm việc hiệu quả với đồng nghiệp, tham gia nhóm                                                 | ✅   | ☐   | ☐          |
| 9   | **Ứng xử chuyên nghiệp**            | Tôn trọng đồng nghiệp, đối tác, môi trường làm việc                                              | ✅   | ☐   | ☐          |
| 10  | **Tư duy giải quyết vấn đề**        | Nhận diện vấn đề, đề xuất giải pháp, sáng tạo                                                    | ✅   | ☐   | ☐          |
| 11  | **Đóng góp vào dự án/tổ chức**      | Hiệu quả công việc, sáng kiến cải tiến, ghi nhận từ team                                         | ✅   | ☐   | ☐          |
| 12  | **Tổng thể**                        | Đánh giá chung về toàn bộ quá trình thực tập                                                     | ✅   | ☐   | ☐          |

### Điểm mạnh

- **Áp dụng kiến thức vào một hệ thống thật:** tôi kết hợp các dịch vụ học được qua từng tuần (EC2, CloudWatch, Lambda, DynamoDB, Cognito, EventBridge, WAF, Athena) thành một pipeline hoạt động hoàn chỉnh, triển khai toàn bộ bằng Infrastructure as Code.
- **Tư duy bảo mật:** dự án tuân theo nguyên tắc đặc quyền tối thiểu, mã hóa KMS, Secrets Manager và Session Manager, và tôi chủ động ghi lại các điểm yếu đã biết (lớp web chỉ chạy một AZ, chặng HTTP giữa CloudFront và EC2) thay vì che giấu chúng.
- **Ý thức về chi phí:** tôi so sánh chế độ trực tiếp và chế độ edge, không dùng NAT Gateway, và thêm các rào chắn như cảnh báo AWS Budgets, giới hạn quét Athena và giới hạn số câu hỏi AI mỗi ngày.
- **Lãnh đạo:** tôi giữ cả nhóm thống nhất trên một kiến trúc và một lộ trình, và đảm bảo từng phần đều được kiểm thử trước khi được merge và triển khai.

### Cần cải thiện

- **Kiến thức nền tảng:** hiểu biết của tôi về mạng, Linux và bảo mật chuyên sâu vẫn chưa đủ vững. Tôi dự định học bài bản hơn, ví dụ ôn thi chứng chỉ AWS Certified Solutions Architect – Associate và AWS Certified Security – Specialty.
- **Quản lý thời gian:** đôi khi tôi đánh giá thấp khối lượng công việc và để dồn quá nhiều việc vào những tuần cuối, nhất là phần tài liệu. Ở các dự án sau, tôi sẽ chia việc thành các đầu việc nhỏ có hạn chót rõ ràng và viết tài liệu song song với phát triển.
- **Phụ thuộc vào công cụ AI:** tôi dùng trợ lý lập trình AI khá nhiều để làm nhanh. Tôi muốn giảm phụ thuộc vào chúng ở phần logic cốt lõi, và đảm bảo mình hiểu đầy đủ, rà soát và giải thích được mọi đoạn mã đưa lên production.
- **Giao tiếp và thuyết trình:** tôi cần trình bày ý tưởng và báo cáo tiến độ rõ ràng, tự tin hơn, nhất là trước đám đông. Tôi sẽ luyện tập bằng cách trình bày công việc thường xuyên hơn và chuẩn bị các bản cập nhật ngắn, có cấu trúc (vấn đề → giải pháp → kết quả).

---
title: "Event 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Bài thu hoạch “Navigating the Future of Cloud & AI in Vietnam” – Keynote của Amazon CTO Werner Vogels

**Thời gian:** 09:00 ngày 02/10/2026  
**Địa điểm:** Tầng 26, tòa nhà Bitexco, số 02 đường Hải Triều, phường Sài Gòn, thành phố Hồ Chí Minh  
**Vai trò:** Người tham dự

### Mục Đích Của Sự Kiện

- Chia sẻ các bài học Amazon rút ra khi xây dựng hạ tầng ở quy mô toàn cầu
- Giới thiệu các nguyên tắc vận hành xuất sắc (operational excellence) của AWS
- Thảo luận về tương lai của nghề kỹ sư phần mềm khi AI ngày càng tự động hóa việc viết code
- Mô tả những phẩm chất giúp lập trình viên không bị tụt hậu: “Renaissance Developer”

### Diễn Giả

- **Dr. Werner Vogels** – Chief Technology Officer và Vice President, Amazon

### Nội Dung Nổi Bật

#### Sự cố thiệt hại hàng triệu đô và sự ra đời của công nghệ lõi tự phát triển

- Vào ngày 12/12, ngày mua sắm cao điểm nhất mùa lễ, cụm cơ sở dữ liệu quan hệ (RAC) của Amazon bị quá tải và gặp một lỗi tiềm ẩn. Hệ thống lưu trữ dữ liệu khách hàng ngừng hoạt động cả ngày, gây thiệt hại hàng triệu đô la.
- Nhà cung cấp cho rằng Amazon đã dùng sản phẩm vượt quá giới hạn thiết kế ban đầu, và Vogels đồng ý.
- Khi phân tích cách sử dụng cơ sở dữ liệu, Amazon nhận thấy:
  - **70%** truy vấn chỉ là dạng key-value đơn giản (ví dụ: lấy giỏ hàng theo ID)
  - **20%** chỉ dùng một bảng, không join
  - Chỉ **10%** thật sự cần tính năng quan hệ
- Amazon tự xây dựng hệ thống lưu trữ key-value phân tán. Đây là nền tảng của **Dynamo** và sau này là **Amazon DynamoDB**.
- **Bài học:** ở quy mô cực lớn, phụ thuộc vào sản phẩm có sẵn cho các bài toán cốt lõi là rủi ro vận hành lớn. Cần sẵn sàng tự xây dựng công nghệ ở những chỗ quan trọng nhất.

#### Bốn trụ cột của vận hành xuất sắc

1. **Đo ở phân vị 99.9:** độ trễ trung vị che giấu trải nghiệm của một nửa số người dùng kém nhất. Tối ưu ở P99.9 sẽ cải thiện toàn bộ đường cong.
2. **“Everything fails all the time”:** hệ thống được thiết kế để mất một hoặc hai data center vẫn không gián đoạn dịch vụ.
3. **GameDays:** các team chủ động ngắt kết nối data center production trong các buổi diễn tập để kiểm tra failover tự động, loại bỏ thao tác thủ công và tự động đồng bộ dữ liệu khi khôi phục.
4. **Đảo ngược mô hình kinh tế IT:** mô hình trả theo mức sử dụng (pay-as-you-go) giúp khách hàng không bị ràng buộc bởi hợp đồng dài hạn trả trước. Nhà cung cấp phải giữ chân khách hàng bằng dịch vụ tốt mỗi ngày.

#### Chân dung “Renaissance Developer”

Vogels cho rằng lập trình viên sẽ không bị thay thế nếu luôn phát triển bản thân. Ông nêu ra năm phẩm chất:

- **Tò mò và học hỏi liên tục:** ngôn ngữ và framework luôn thay đổi, việc học là cam kết suốt đời.
- **Tư duy hệ thống (systems thinking):** hiểu các service tương tác với nhau thế nào ở quy mô lớn, không chỉ module của mình.
- **Tinh thần làm chủ (ownership):** AI có thể viết code, nhưng kỹ sư vẫn chịu trách nhiệm về lỗi production, lỗ hổng bảo mật và tính toàn vẹn của kiến trúc.
- **Chuyên môn hình chữ T:** giỏi sâu một lĩnh vực và hiểu rộng các mảng liên quan (UI, business logic, database).
- **Kỹ năng giao tiếp:** tìm ra vấn đề kinh doanh thật sự đằng sau những yêu cầu chạy theo xu hướng và giải thích được các đánh đổi, ví dụ chênh lệch chi phí giữa uptime 99% và 99.99%.

#### AI là chất xúc tác, con người là cốt lõi

- AI đã rút ngắn thời gian làm prototype **“từ vài tuần xuống vài giờ”**.
- Vogels gọi AI là **“một trình biên dịch ngôn ngữ tự nhiên thiếu chính xác”**. Kết quả AI tạo ra vẫn cần con người kiểm tra về bảo mật, các trường hợp biên và hiệu năng.
- AI làm tốt các việc lặp lại, còn khả năng phán đoán, sáng tạo, sự đồng cảm và niềm tự hào nghề nghiệp vẫn thuộc về con người.
- Ông kết thúc bằng câu nói của Grace Hopper: *“Câu nói nguy hiểm nhất là: ‘Chúng ta vẫn luôn làm như thế này.’”*

### Những Gì Học Được

#### Tư duy kỹ thuật

- **Chọn công nghệ dựa trên dữ liệu sử dụng thực tế:** phân tích 70/20/10 cho thấy hiểu rõ workload quan trọng hơn chọn theo thói quen.
- **Thiết kế cho sự cố:** luôn giả định thành phần sẽ hỏng và tự động hóa việc khôi phục.
- **Đo những gì người dùng thật sự cảm nhận:** dùng tail latency (P99, P99.9) thay vì giá trị trung bình.

#### Định hướng nghề nghiệp trong thời đại AI

- AI giúp lập trình viên làm nhanh hơn nhưng không lấy đi **trách nhiệm** với những gì đưa lên production.
- **Tư duy hệ thống** và **giao tiếp** càng có giá trị khi việc viết code ngày càng rẻ.
- Học hỏi liên tục là cách tốt nhất để không bị tự động hóa thay thế.

### Ứng Dụng Vào Công Việc

- **Thiết kế DynamoDB:** áp dụng tư duy key-value khi mô hình hóa dữ liệu, bắt đầu từ access pattern (gắn với kiến thức tuần 6 trong worklog).
- **Giám sát:** thêm metric và alarm độ trễ P99 / P99.9 trên CloudWatch thay vì chỉ xem giá trị trung bình.
- **Khả năng chịu lỗi:** thiết kế dự án trên nhiều AZ và thử các buổi “GameDay” nhỏ, ví dụ tắt một instance và kiểm tra hệ thống tự phục hồi.
- **Sử dụng công cụ AI:** coi code do Amazon Bedrock hay trợ lý lập trình tạo ra là bản nháp, luôn tự kiểm tra bảo mật và các trường hợp biên.
- **Giao tiếp:** giải thích rõ các đánh đổi về chi phí và độ sẵn sàng khi trình bày dự án cuối kỳ.

### Trải nghiệm trong event

Được trực tiếp nghe Dr. Werner Vogels chia sẻ là một trong những khoảnh khắc đáng nhớ nhất trong kỳ thực tập của em. Cùng với các thành viên First Cloud AI Journey, em được nghe một trong những người đã định hình AWS kể lại cách Amazon học được cách vận hành ở quy mô toàn cầu.

#### Học từ những câu chuyện thực tế
- Câu chuyện về sự cố ngày 12/12 giúp em hiểu **vì sao DynamoDB ra đời**: từ một vấn đề có thật chứ không chỉ là thiết kế trên giấy.
- Các con số 70/20/10 cho em thấy tầm quan trọng của việc nhìn vào dữ liệu trước khi chọn công nghệ.

#### Thay đổi cách nhìn về vai trò lập trình viên
- Khái niệm “Renaissance Developer” trả lời câu hỏi mà nhiều bạn thực tập sinh băn khoăn: AI có thay thế lập trình viên không? Câu trả lời là phải liên tục học, tư duy hệ thống và làm chủ công việc của mình.
- Cách ví AI như “trình biên dịch ngôn ngữ tự nhiên thiếu chính xác” khiến em thay đổi cách dùng công cụ AI: luôn kiểm tra kỹ mọi kết quả.

#### Kết nối và trao đổi
- Sự kiện quy tụ hàng trăm thành viên FCAJ và nhân viên AWS, là dịp tuyệt vời để làm quen và chia sẻ kiến thức với mọi người.

#### Bài học rút ra
- Vận hành xuất sắc đến từ việc đo đúng chỉ số, chấp nhận sự cố là điều tất yếu và luyện tập khôi phục.
- Công nghệ luôn thay đổi, nhưng sự tò mò, tinh thần làm chủ và khả năng giao tiếp thì luôn có giá trị.

#### Một số hình ảnh khi tham gia sự kiện

![Check-in tại sự kiện](/images/4-EventParticipated/4.2-Event2/checkin.png)

![Ảnh chụp chung với Dr. Werner Vogels và các thành viên First Cloud AI Journey](/images/4-EventParticipated/4.2-Event2/group-photo.png)

#### Tài liệu tham khảo

- [The Invariable Lessons of Tech and Humanity: Key Takeaways from Amazon CTO Werner Vogels – AWS Builder Center](https://builder.aws.com/content/3KBSLeKsdkk6uMUPq7d9Xxa5jbS/the-invariable-lessons-of-tech-and-humanity-key-takeaways-from-amazon-cto-werner-vogels)

> Tổng thể, buổi keynote mang lại cho em cả những bài học kỹ thuật từ lịch sử của Amazon lẫn định hướng rõ ràng để phát triển bản thân trong thời đại AI.

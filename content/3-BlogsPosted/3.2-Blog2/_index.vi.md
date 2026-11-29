---
title: "Blog 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Khách hàng tải CCCD lên S3 – Bạn có biết file đó nằm ở bucket nào?

### PII Guard: tự động phát hiện và cách ly dữ liệu cá nhân với Amazon Macie

**Đăng tại:** AWS Study Group VN (nhóm Facebook)  
**Ngày đăng:** 16/11/2026  
**Link:** [https://www.facebook.com/share/p/19RLLReMcv/](https://www.facebook.com/share/p/19RLLReMcv/)

![PII Guard trên AWS – kiến trúc](/images/3-BlogsPosted/3.2-Blog2/architecture.png)

### Tóm tắt

Một nhân viên kinh doanh xuất danh sách khách hàng kèm số căn cước công dân (CCCD) ra file Excel và tải lên một S3 bucket dùng chung để gửi cho đối tác. Sáu tháng sau, file vẫn nằm đó và không ai còn nhớ tới nó. Theo báo cáo của Viettel Cyber Security quý 3/2025 (VOV đưa tin), Việt Nam ghi nhận gần 6,5 triệu bản ghi bị lộ, tăng 64% so với quý trước.

Bài blog đặt câu hỏi: nếu mọi file chứa dữ liệu cá nhân đều được tự động phát hiện, chuyển tới nơi an toàn và báo ngay, liệu có giúp được không? Đó là ý tưởng của **PII Guard**, xây dựng trên AWS với **Amazon Macie, Amazon EventBridge và AWS Lambda**.

### 1. Vấn đề

- Dữ liệu cá nhân hiếm khi chỉ nằm một chỗ. Ở các công ty cho khách hàng tải lên hồ sơ, hợp đồng hay giấy tờ tùy thân, file nằm rải rác ở nhiều bucket, bị sao chép để xử lý rồi bị quên. Không ai nói chính xác được bucket nào đang chứa dữ liệu CCCD.
- Với kẻ tấn công, mỗi file như vậy là chiến lợi phẩm có sẵn. Kỹ thuật MITRE ATT&CK **T1530 (Data from Cloud Storage)** mô tả việc thu thập dữ liệu từ kho lưu trữ cloud như Amazon S3 và lưu ý rằng cấu hình sai rất phổ biến. Chỉ cần một bucket công khai là đủ, không cần khai thác lỗ hổng nào.
- Về pháp lý, **Luật Bảo vệ dữ liệu cá nhân số 91/2025/QH15** có hiệu lực từ ngày 01/01/2026, cùng với **Nghị định 356/2025/NĐ-CP** thay thế Nghị định 13/2023/NĐ-CP. Theo VnEconomy, mức phạt có thể lên tới 3 tỷ đồng với tổ chức, và vi phạm liên quan đến chuyển dữ liệu xuyên biên giới có thể bị phạt tới 5% doanh thu năm trước.

PII Guard đổi câu hỏi từ *"Bucket nào đang công khai?"* thành *"File nào chứa dữ liệu cá nhân, và nó có nằm đúng chỗ không?"*. Việc tải lên vẫn diễn ra bình thường; khi phát hiện dữ liệu cá nhân, file được chuyển sang bucket cách ly và chủ sở hữu dữ liệu được thông báo.

### 2. Kiến trúc và thành phần

Giải pháp gồm ba phần: một bucket tải lên nơi dữ liệu đi vào, một pipeline phát hiện và xử lý, và một bucket cách ly giữ các file vi phạm.

| Dịch vụ | Vai trò |
|---|---|
| **Amazon S3** | Bucket tải lên nhận file từ ứng dụng; bucket cách ly giữ các file chứa dữ liệu cá nhân. |
| **Amazon Macie** | Quét nội dung object bằng managed data identifier và custom data identifier. |
| **Amazon EventBridge** | Nhận finding của Macie dưới dạng sự kiện và lọc bằng một rule. |
| **AWS Lambda** | Đọc tên bucket và object key từ sự kiện rồi chuyển file sang bucket cách ly. |
| **AWS KMS** | Mã hóa bucket cách ly bằng key riêng. |
| **Amazon SNS** | Gửi email cho chủ sở hữu dữ liệu khi có file bị cách ly. |

Điểm mấu chốt là **custom data identifier**. Với các định dạng riêng của Việt Nam như số CCCD, bạn định nghĩa một biểu thức chính quy cùng các từ khóa phải xuất hiện gần đó và các từ cần bỏ qua. Ví dụ: 12 chữ số liên tiếp nằm gần chữ "CCCD" hoặc "căn cước". Mỗi job dùng được tối đa 30 custom data identifier, bổ sung cho các managed data identifier có sẵn chứ không thay thế chúng.

### 3. Luồng phát hiện, cách ly và cảnh báo

1. Ứng dụng tải file lên bucket tải lên như bình thường.
2. Một sensitive data discovery job loại **Scheduled** chạy mỗi ngày trên bucket này. Sau lần chạy đầu, mỗi lần chạy chỉ phân tích các object được tạo hoặc thay đổi kể từ lần trước.
3. Khi phát hiện dữ liệu cá nhân, Macie tạo một **sensitive data finding** và gửi lên EventBridge ngay sau khi xử lý xong. Sự kiện có source `aws.macie`, detail-type `Macie Finding`, và mang tên bucket cùng object key trong trường `resourcesAffected`.
4. Một EventBridge rule khớp loại sự kiện này và gọi một hàm Lambda.
5. Lambda sao chép object sang bucket cách ly, xóa bản gốc ở bucket tải lên, và gửi thông báo lên một SNS topic.
6. Chủ sở hữu dữ liệu nhận email cho biết bucket nào, file nào và loại dữ liệu gì.

Không ai phải nhớ kiểm tra từng bucket; việc đó đã nằm sẵn trong pipeline.

### 4. Kiểm soát truy cập và kiểm toán

- Khi một bucket gom mọi file chứa dữ liệu cá nhân, nó trở thành mục tiêu giá trị nhất: ai đọc được bucket này là đọc được mọi thứ nhạy cảm.
- Bucket cách ly phải chặn truy cập công khai, được mã hóa bằng KMS key riêng, và chỉ cho rất ít người đọc. IAM role của Lambda chỉ nên cho phép bốn việc: đọc và xóa object ở bucket tải lên, ghi object vào bucket cách ly, và gửi lên một SNS topic.
- Thông báo chỉ nên chứa tên bucket, tên file và loại dữ liệu. Đưa chính dữ liệu bị phát hiện vào email sẽ biến cảnh báo thành một vụ lộ mới.
- Về kiểm toán, finding của Macie ghi lại file nào chứa gì và job nào phát hiện. Macie không cho sửa cấu hình job sau khi tạo, nhờ đó giữ được lịch sử không thay đổi để xem lại. Sensitive data finding không được gửi sang AWS Security Hub theo mặc định; hãy bật nếu muốn có cái nhìn tập trung.

### 5. Bắt đầu với sáu bước

1. Bật Amazon Macie ở Region chứa các bucket cần giám sát.
2. Tạo custom data identifier cho số CCCD và số điện thoại, và thử với dữ liệu mẫu trước khi dùng.
3. Tạo bucket cách ly: chặn truy cập công khai, mã hóa bằng KMS key riêng, và giới hạn người được đọc.
4. Tạo một discovery job loại Scheduled chạy hằng ngày trên bucket tải lên, dùng cả managed và custom data identifier.
5. Tạo SNS topic, hàm Lambda cách ly, và EventBridge rule cho sự kiện Macie.
6. Thử với file mẫu ở chế độ chỉ cảnh báo trước, sau đó mới bật cách ly tự động.

### 6. Giới hạn

- **Macie không phân tích ảnh, âm thanh hay video.** Ảnh chụp CCCD định dạng JPG hoặc PNG sẽ lọt qua mà không bị phát hiện. Với ứng dụng nhận ảnh chụp giấy tờ, đây là giới hạn lớn nhất.
- **Không theo thời gian thực.** Lịch chạy job dày nhất là mỗi ngày một lần, nên file mới có thể nằm trong bucket tải lên gần một ngày trước khi được quét.
- **Không phải object nào cũng được quét.** Macie bỏ qua các object trong S3 Glacier Deep Archive, S3 Express One Zone và directory bucket.
- **Chi phí phụ thuộc vào dung lượng.** Ở US East, một discovery job tốn 1 USD cho mỗi GB được quét, cộng 0,10 USD cho mỗi bucket mỗi tháng. Vì job không sửa được sau khi tạo, cấu hình sai đồng nghĩa với việc phải tạo job mới.
- **Báo nhầm có hậu quả.** Biểu thức chính quy quá rộng sẽ cách ly nhầm file, và các ứng dụng trỏ tới những file đó sẽ bị lỗi. Cần quy định rõ ai được khôi phục file và trong trường hợp nào.
- **Là công cụ kỹ thuật, không phải chứng nhận tuân thủ.** Các nghĩa vụ theo Luật Bảo vệ dữ liệu cá nhân vẫn cần được rà soát riêng với chuyên gia pháp lý.

### Kết luận

Mã hóa và kiểm soát truy cập chưa chắc đã có nghĩa là dữ liệu nằm trong tầm kiểm soát. Điều quan trọng là biết dữ liệu cá nhân đang ở đâu và có nằm đúng chỗ hay không. PII Guard đáng cân nhắc với các công ty nhận giấy tờ của khách hàng qua S3, nhất là dưới dạng file PDF, Word, Excel hoặc CSV. Hiệu quả thực tế phụ thuộc vào chất lượng custom data identifier, tần suất quét, và việc ứng dụng có nhận ảnh chụp giấy tờ hay không. Bảo vệ dữ liệu cá nhân không chỉ là khóa cửa, mà còn là biết trong nhà đang có gì.

### Nguồn tham khảo trong bài

- [Amazon Macie User Guide – Supported storage classes and formats](https://docs.aws.amazon.com/macie/latest/user/discovery-supported-storage.html)
- [Amazon Macie User Guide – Creating a sensitive data discovery job](https://docs.aws.amazon.com/macie/latest/user/discovery-jobs-create.html)
- [Amazon Macie Pricing](https://aws.amazon.com/macie/pricing/)
- [LuatVietnam – Luật Bảo vệ dữ liệu cá nhân mới nhất và văn bản hướng dẫn](https://luatvietnam.vn/linh-vuc-khac/luat-bao-ve-du-lieu-ca-nhan-moi-nhat-va-van-ban-huong-dan-883-106497-article.html)

### Ảnh chụp bài đăng

![Bài đăng – phần 1](/images/3-BlogsPosted/3.2-Blog2/post-1.png)

![Bài đăng – phần 2](/images/3-BlogsPosted/3.2-Blog2/post-2.png)

![Bài đăng – phần 3](/images/3-BlogsPosted/3.2-Blog2/post-3.png)

![Bài đăng – phần 4](/images/3-BlogsPosted/3.2-Blog2/post-4.png)

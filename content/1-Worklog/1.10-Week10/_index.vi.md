---
title: "Worklog Tuần 10"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Hiểu về Generative AI trên AWS với Amazon Bedrock.
* Gọi foundation model qua API và xây dựng RAG với Knowledge Base.
* Áp dụng Guardrails để ứng dụng AI an toàn.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu Amazon Bedrock: <br> &emsp; + Foundation model (Anthropic Claude, Amazon Nova / Titan, Meta Llama, ...) <br> &emsp; + Model access <br> &emsp; + Chi phí (tính theo token on-demand) <br> &emsp; + Playground (chat, text, image) | 16/11/2026 | 16/11/2026 | <https://docs.aws.amazon.com/bedrock/> |
| 3 | - **Thực hành:** <br> &emsp; + Bật model access và thử prompt trên Playground <br> &emsp; + Prompt engineering: system prompt, temperature, top-p, max tokens <br> &emsp; + Gọi InvokeModel & Converse API qua AWS CLI và SDK (boto3) | 17/11/2026 | 17/11/2026 | <https://docs.aws.amazon.com/bedrock/> |
| 4 | - Tìm hiểu & thực hành Knowledge Base (RAG): <br> &emsp; + Embedding & vector store <br> &emsp; + Data source S3 & chiến lược chunking <br> &emsp; + Tạo Knowledge Base từ tài liệu trên S3 <br> &emsp; + Thử Retrieve & RetrieveAndGenerate | 18/11/2026 | 18/11/2026 | <https://docs.aws.amazon.com/bedrock/> |
| 5 | - Tìm hiểu & thực hành Bedrock Guardrails: <br> &emsp; + Content filter <br> &emsp; + Denied topic <br> &emsp; + Phát hiện & ẩn PII <br> &emsp; + Áp dụng guardrail khi gọi model | 19/11/2026 | 20/11/2026 | <https://docs.aws.amazon.com/bedrock/> |
| 6 | - **Thực hành:** <br> &emsp; + Xây dựng backend chatbot đơn giản gọi Converse API, lưu lịch sử chat vào DynamoDB <br> &emsp; + Public qua API Gateway được bảo vệ bởi Cognito <br> &emsp; + Bật model invocation logging về CloudWatch Logs / S3 | 20/11/2026 | 20/11/2026 | <https://docs.aws.amazon.com/bedrock/> |


### Kết quả đạt được tuần 10:

* Hiểu các khái niệm Generative AI và các foundation model có trên Bedrock.

* Gọi model bằng code qua InvokeModel và Converse API (CLI & boto3).

* Áp dụng prompt engineering và tinh chỉnh tham số inference để cải thiện câu trả lời.

* Xây dựng giải pháp RAG với Bedrock Knowledge Base dùng tài liệu lưu trên S3.

* Tăng độ an toàn cho phản hồi AI bằng Guardrails (content filter, denied topic, ẩn PII).

* Tích hợp Bedrock với các dịch vụ đã học:
  * DynamoDB lưu lịch sử chat
  * API Gateway + Cognito để truy cập an toàn
  * CloudWatch ghi log invocation

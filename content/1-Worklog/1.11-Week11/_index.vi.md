---
title: "Worklog Tuần 11"
date: 2024-01-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Xây dựng và triển khai AI agent lên production với Amazon Bedrock AgentCore.
* Tích hợp tool, memory, identity và observability cho agent.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu Amazon Bedrock AgentCore: <br> &emsp; + AgentCore Runtime <br> &emsp; + AgentCore Gateway <br> &emsp; + AgentCore Memory <br> &emsp; + AgentCore Identity <br> &emsp; + AgentCore Observability <br> &emsp; + Built-in tool: Code Interpreter, Browser | 23/11/2026 | 23/11/2026 | <https://docs.aws.amazon.com/bedrock-agentcore/> |
| 3 | - **Thực hành:** <br> &emsp; + Xây dựng agent bằng framework mã nguồn mở (Strands Agents) dùng model Bedrock <br> &emsp; + Deploy agent lên AgentCore Runtime bằng starter toolkit <br> &emsp; + Gọi agent qua AWS CLI / SDK | 24/11/2026 | 24/11/2026 | <https://docs.aws.amazon.com/bedrock-agentcore/> |
| 4 | - **Thực hành:** <br> &emsp; + Thêm AgentCore Memory (ngắn hạn & dài hạn) cho hội thoại nhiều lượt <br> &emsp; + Dùng AgentCore Gateway biến API có sẵn (API Gateway / OpenAPI) thành MCP tool cho agent | 25/11/2026 | 25/11/2026 | <https://docs.aws.amazon.com/bedrock-agentcore/> |
| 5 | - **Thực hành:** <br> &emsp; + Cấu hình AgentCore Identity với Cognito làm inbound authorizer (JWT) <br> &emsp; + Cấu hình outbound credential để agent gọi tool an toàn <br> &emsp; + Áp dụng IAM execution role tối thiểu quyền cho agent | 26/11/2026 | 27/11/2026 | <https://docs.aws.amazon.com/bedrock-agentcore/> |
| 6 | - **Thực hành:** <br> &emsp; + Bật AgentCore Observability: trace, metric và log trên CloudWatch (GenAI Observability) <br> &emsp; + Debug các lần gọi tool của agent và tối ưu latency / chi phí token | 27/11/2026 | 27/11/2026 | <https://docs.aws.amazon.com/bedrock-agentcore/> |


### Kết quả đạt được tuần 11:

* Hiểu sự khác nhau giữa gọi model đơn thuần và agent, cùng các thành phần của AgentCore.

* Deploy agent lên AgentCore Runtime dưới dạng endpoint serverless được quản lý.

* Bổ sung ngữ cảnh và khả năng cho agent:
  * Memory ngắn hạn & dài hạn
  * Tool được cung cấp qua AgentCore Gateway (MCP)

* Bảo mật agent đầu-cuối với Cognito (inbound) và AgentCore Identity (outbound).

* Giám sát và xử lý sự cố agent bằng trace và metric trên CloudWatch.

---
title: "Week 10 Worklog"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Understand Generative AI on AWS with Amazon Bedrock.
* Call foundation models via API and build RAG with Knowledge Bases.
* Apply Guardrails for safe AI applications.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn Amazon Bedrock: <br> &emsp; + Foundation models (Anthropic Claude, Amazon Nova / Titan, Meta Llama, ...) <br> &emsp; + Model access <br> &emsp; + Pricing (on-demand tokens) <br> &emsp; + Playground (chat, text, image) | 11/16/2026 | 11/16/2026 | <https://docs.aws.amazon.com/bedrock/> |
| 3 | - **Practice:** <br> &emsp; + Enable model access and test prompts in the Playground <br> &emsp; + Prompt engineering: system prompt, temperature, top-p, max tokens <br> &emsp; + Call InvokeModel & Converse API via AWS CLI and SDK (boto3) | 11/17/2026 | 11/17/2026 | <https://docs.aws.amazon.com/bedrock/> |
| 4 | - Learn & practice Knowledge Bases (RAG): <br> &emsp; + Embeddings & vector store <br> &emsp; + S3 data source & chunking strategies <br> &emsp; + Create a Knowledge Base from documents in S3 <br> &emsp; + Test Retrieve & RetrieveAndGenerate | 11/18/2026 | 11/18/2026 | <https://docs.aws.amazon.com/bedrock/> |
| 5 | - Learn & practice Bedrock Guardrails: <br> &emsp; + Content filters <br> &emsp; + Denied topics <br> &emsp; + PII detection & masking <br> &emsp; + Apply a guardrail to model calls | 11/19/2026 | 11/20/2026 | <https://docs.aws.amazon.com/bedrock/> |
| 6 | - **Practice:** <br> &emsp; + Build a simple chatbot backend calling the Converse API, storing chat history in DynamoDB <br> &emsp; + Expose it through API Gateway protected by Cognito <br> &emsp; + Enable model invocation logging to CloudWatch Logs / S3 | 11/20/2026 | 11/20/2026 | <https://docs.aws.amazon.com/bedrock/> |


### Week 10 Achievements:

* Understood Generative AI concepts and the foundation models available on Bedrock.

* Called models programmatically with InvokeModel and the Converse API (CLI & boto3).

* Applied prompt engineering and tuned inference parameters to improve answers.

* Built a RAG solution with Bedrock Knowledge Bases using documents stored in S3.

* Made AI responses safer with Guardrails (content filters, denied topics, PII masking).

* Integrated Bedrock with previously learned services:
  * DynamoDB for chat history
  * API Gateway + Cognito for secure access
  * CloudWatch for invocation logging

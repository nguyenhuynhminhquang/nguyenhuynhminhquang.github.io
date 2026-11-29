---
title: "Week 11 Worklog"
date: 2024-01-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Build and deploy AI agents in production with Amazon Bedrock AgentCore.
* Integrate tools, memory, identity and observability for agents.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn Amazon Bedrock AgentCore: <br> &emsp; + AgentCore Runtime <br> &emsp; + AgentCore Gateway <br> &emsp; + AgentCore Memory <br> &emsp; + AgentCore Identity <br> &emsp; + AgentCore Observability <br> &emsp; + Built-in tools: Code Interpreter, Browser | 11/23/2026 | 11/23/2026 | <https://docs.aws.amazon.com/bedrock-agentcore/> |
| 3 | - **Practice:** <br> &emsp; + Build an agent with an open-source framework (Strands Agents) using a Bedrock model <br> &emsp; + Deploy the agent to AgentCore Runtime with the starter toolkit <br> &emsp; + Invoke the agent via AWS CLI / SDK | 11/24/2026 | 11/24/2026 | <https://docs.aws.amazon.com/bedrock-agentcore/> |
| 4 | - **Practice:** <br> &emsp; + Add AgentCore Memory (short-term & long-term) for multi-turn conversations <br> &emsp; + Use AgentCore Gateway to turn existing APIs (API Gateway / OpenAPI) into MCP tools for the agent | 11/25/2026 | 11/25/2026 | <https://docs.aws.amazon.com/bedrock-agentcore/> |
| 5 | - **Practice:** <br> &emsp; + Configure AgentCore Identity with Cognito as inbound authorizer (JWT) <br> &emsp; + Configure outbound credentials for the agent to call tools securely <br> &emsp; + Apply least-privilege IAM execution role for the agent | 11/26/2026 | 11/27/2026 | <https://docs.aws.amazon.com/bedrock-agentcore/> |
| 6 | - **Practice:** <br> &emsp; + Enable AgentCore Observability: traces, metrics and logs in CloudWatch (GenAI Observability) <br> &emsp; + Debug agent tool calls and optimize latency / token cost | 11/27/2026 | 11/27/2026 | <https://docs.aws.amazon.com/bedrock-agentcore/> |


### Week 11 Achievements:

* Understood the difference between a simple model call and an agent, and the AgentCore building blocks.

* Deployed an agent to AgentCore Runtime as a managed, serverless endpoint.

* Gave the agent context and abilities:
  * Short-term & long-term memory
  * Tools exposed through AgentCore Gateway (MCP)

* Secured the agent end-to-end with Cognito (inbound) and AgentCore Identity (outbound).

* Monitored and troubleshot the agent with traces and metrics in CloudWatch.

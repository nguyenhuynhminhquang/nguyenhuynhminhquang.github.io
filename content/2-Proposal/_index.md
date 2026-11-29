---
title: "Proposal"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# LogSentinel
## Centralized Log Monitoring (SIEM) and Automated Response (SOAR) on AWS for Small and Medium Businesses

### 1. Executive Summary

**LogSentinel** is a centralized log monitoring (SIEM) and automated response (SOAR) system that runs on AWS. It is built for small and medium businesses that do not have their own Security Operations Center (SOC). LogSentinel reads two log sources: the web application's logs and the AWS account's activity logs (CloudTrail). From these, it detects attacks, automatically blocks the attacker's IP address, and notifies administrators by email, Telegram, and a web-based admin page (the **SOC Console**).

Detection is based on **20 fixed rules** (7 for web application logs, 13 for CloudTrail) plus **7 administrative alerts** (6 role-governance alerts and 1 session alert). An attacking IP is blocked for 24 hours at three layers: inside the web application, in the Lambda Detector, and at AWS WAF. Alerts are short, readable messages with the time shown in Vietnam local time (UTC+7), and they reach the administrator's phone within seconds. A **read-only AI assistant** (OpenAI) helps non-specialists understand each incident. The AI cannot change anything in the system.

All infrastructure is defined with **AWS CDK (Python)** and deployed in the Singapore Region (`ap-southeast-1`). In edge mode (CloudFront and WAF), the estimated cost is about **USD 28–30 per month**.

### 2. Problem Statement

#### What's the Problem?

Small businesses usually find out they have been attacked only after the damage is done. Logs are always available, but they are raw text that nobody reads every day. Dedicated security services such as Amazon GuardDuty and AWS Security Hub are powerful, but they need skilled staff to configure and interpret, and their cost is a burden for a small company.

Meanwhile, the most common attacks all leave clear, recognizable traces in two log sources:

| Target | Attack | Trace in the logs |
|---|---|---|
| Web application | Password guessing (fast, slow, distributed across IPs) | Repeated `FAILED_LOGIN` events |
| | 2FA bypass | Correct password, repeated wrong TOTP codes |
| | SQL injection, path traversal | Malicious payloads in query strings or form fields |
| | Path scanning (`/.env`, `/wp-admin`...) | Many 404 responses from one IP |
| AWS account | Root sign-in, console password guessing, sign-in without MFA | CloudTrail `ConsoleLogin` events |
| | Disabling defenses | `StopLogging`, `DeleteTrail`, `DeactivateMFADevice`, `ScheduleKeyDeletion`, `DisableKey` |
| | IAM privilege escalation | `AttachUserPolicy` with `AdministratorAccess`, `CreateAccessKey`, `UpdateAssumeRolePolicy`... |

**Requirements.** The solution must:

1. Detect these attacks within seconds, without a human watching the logs.
2. Respond automatically, even at night, by blocking the attacker before they reach the server.
3. Alert administrators in a form a non-specialist can read, on their phone.
4. Let an analyst investigate the full history afterwards.
5. Keep the monthly cost low and predictable, and cap the costs an attacker could drive up ("Denial of Wallet").
6. Keep detection and blocking deterministic: AI may explain incidents but must never take action.

#### The Solution

LogSentinel automates the entire **collect → detect → respond → alert → investigate** chain:

- **Collect:** the CloudWatch Agent ships web application logs to CloudWatch Logs. CloudTrail (multi-Region, KMS-encrypted, with log file integrity validation) streams account activity to CloudWatch Logs and stores the original files in S3.
- **Detect:** subscription filters forward logs to the Lambda Detector as soon as they arrive. The Detector runs 20 detection rules.
- **Respond:** incidents are written to DynamoDB, and attacking IPs are blocked for 24 hours. The WafSync Lambda syncs the block list to AWS WAF every minute, so blocked IPs are stopped at CloudFront.
- **Alert:** email through Amazon SNS, messages through a Telegram bot, and a SOC Console that refreshes every 15 seconds.
- **Investigate:** Amazon Athena runs SQL directly on CloudTrail logs in S3, and the AI assistant explains incidents in plain language.

Detection and blocking rely entirely on fixed rules and do not depend on AI. The AI only reads data and guides users to take actions themselves.

#### Benefits and Return on Investment

- **Early detection:** administrators are alerted within seconds instead of discovering an attack days or weeks later.
- **Response without on-call staff:** attacking IPs are blocked automatically at the network edge, even at midnight.
- **Low, predictable cost:** about USD 28–30/month in edge mode and USD 7–17/month in direct mode. This is far less than hiring SOC staff or recovering from a data breach.
- **Usable by non-specialists:** short, readable alerts in local time, with an AI assistant that explains each incident in plain language.
- **Reusable:** because the infrastructure is written in CDK, it can be redeployed to another AWS account with a single `cdk deploy`.

### 3. Solution Architecture

LogSentinel combines one EC2 instance running the web application (Nginx + Flask) with a serverless processing layer (CloudWatch Logs, Lambda, DynamoDB, SNS, EventBridge). The edge layer consists of CloudFront and AWS WAF. The investigation layer consists of S3, Athena, and the Glue Data Catalog. The numbers on the diagram match the steps in the *Workflow* section below.

![LogSentinel Architecture](/images/2-Proposal/logsentinel-architecture.png)

#### AWS Services Used

| Area | Service | Role |
|---|---|---|
| Edge | **Amazon CloudFront** | The single HTTPS entry point for users. |
| | **AWS WAF** (`us-east-1`) | Web ACL `LogSentinel-Edge` with 5 rules: block the LogSentinel IP set, rate-limit each IP (login paths: 100 requests per 5 minutes; all paths: 2,000 requests per 5 minutes), and two AWS managed rule groups (Amazon IP reputation list, Known bad inputs). An optional sixth rule (`console_cidrs`) restricts the Console to listed IP ranges. |
| Compute | **Amazon EC2** + Elastic IP | Runs Nginx and Flask (sample web app and SOC Console) in a public subnet of the default VPC. |
| | **AWS Lambda** | Detector (runs the 20 rules), WafSync (syncs the block list), Governance (changes user roles). |
| Identity | **Amazon Cognito** | Sign-up, email verification, password reset, TOTP 2FA, three roles. |
| | **AWS IAM** | Each Lambda function and the EC2 instance has its own least-privilege role. |
| Log collection | **Amazon CloudWatch Logs** + CloudWatch Agent | Receives web app and CloudTrail logs, with subscription filters to the Detector. |
| | **AWS CloudTrail** | Records all management activity in the AWS account (multi-Region, KMS, file integrity validation). |
| Storage | **Amazon DynamoDB** | Incident table (KMS, 30-day TTL), blocked IP list, role-change votes, AI question counters. |
| | **Amazon S3** | Stores original CloudTrail logs (30-day lifecycle) and Athena results. |
| Investigation | **Amazon Athena** + **AWS Glue Data Catalog** | SQL queries over CloudTrail logs, capped at 1 GB scanned per query. |
| Orchestration | **Amazon EventBridge** | Triggers WafSync every minute. |
| Notification | **Amazon SNS** | Sends incident and operational alert emails. |
| Monitoring | **Amazon CloudWatch Alarms**, **CloudWatch Dashboard**, **AWS Budgets** | 4 alarms (Detector errors, WafSync errors, CloudTrail tampering, critical web incident); the `LogSentinel-Overview` dashboard (incidents by severity, alarm status, latest incidents, Lambda invocations and errors); a monthly budget alert. |
| Security | **AWS KMS**, **AWS Secrets Manager**, **AWS Systems Manager Session Manager** | Data encryption, storage of tokens and API keys, server administration without opening port 22. |
| Infrastructure as Code | **AWS CDK (Python)** | Defines and deploys every resource. |

External services: **Telegram Bot API** (alerts) and **OpenAI API** (incident explanation assistant, `store=False`).

#### Component Design

- **Edge layer (CloudFront + WAF):** blocks banned IPs and rate-limits traffic before it reaches the server. Two AWS managed rule groups add protection that needs no maintenance: the Amazon IP reputation list (IPs known for bots and attacks) and Known bad inputs (for example Log4j/JNDI exploit payloads). The EC2 security group accepts requests only from the CloudFront managed prefix list, and the request must carry a secret header, which stops anyone from calling the instance's IP directly.
- **Web app and SOC Console (EC2):** Nginx sits in front of Flask. The Console shows incidents, 24-hour / 7-day / 30-day statistics, and the list of blocked IPs (administrators get an unblock button). It returns HTTP 403 to any blocked IP. The web app blocks an attacking IP locally at once (a provisional 60-second block), and the Detector confirms it for 24 hours. Each session is bound to its sign-in IP: if the session cookie is used from another IP, the Console raises `SESSION_IP_CHANGED` and signs that session out.
- **Identity and authorization (Cognito + Governance Lambda):** three roles: Pending, Viewer, and Admin. Admins must enable 2FA. Every role change runs inside the Governance Lambda; the EC2 instance has no write access to Cognito, so a compromised web server cannot promote itself to Admin. The Roles page requires its own 6-digit PIN; 5 wrong attempts lock it for 15 minutes. Promoting or demoting an Admin requires a majority vote of Admins (at least 2 votes), disabling an account requires two approvers, and the system always keeps at least two Admins.
- **Detector (Lambda):** 7 web app rules and 13 CloudTrail rules, listed in full under *Detection Rules* below. The administrator's IP range (`admin_cidr`) is never blocked, so an administrator cannot lock themselves out.
- **Edge block sync (EventBridge + WafSync Lambda):** every minute, reads the `BLOCKED_IP#<ip>` items in DynamoDB and updates the WAF IP set.
- **Alerting (SNS + Telegram):** detailed emails and short HTML messages. Every attacker-supplied value is escaped, and each incident is reported only once.
- **AI assistant (OpenAI, read-only):** sends the question with at most 10 related incidents. Emails are masked, long strings are truncated, and log data is fenced off to block prompt injection hidden in logs. Each user can ask at most 30 questions per day.
- **Investigation (S3 + Athena + Glue):** 5 read-only sample queries. Athena writes results to the `athena-results/` prefix in the same bucket.

#### Detection Rules

**Web application rules (7).** The attacker's IP is blocked for 24 hours unless noted otherwise.

| Rule | Severity | Condition | Action |
|---|---|---|---|
| `BRUTE_FORCE_DETECTED` | HIGH | 5 failed logins from one IP within 60 s | Alert + block |
| `SLOW_BRUTE_FORCE` | HIGH | 20 failed logins from one IP within 1 hour (evades the 60 s window) | Alert + block |
| `ACCOUNT_UNDER_ATTACK` | HIGH | 10 failed logins against one account within 5 minutes, from any number of IPs | Alert only (no single IP to blame) |
| `LOGIN_FAILURE_SPIKE` | HIGH | More than 50 failed logins system-wide within 5 minutes (credential stuffing) | Alert only |
| `SQL_INJECTION` | CRITICAL | SQL injection or path traversal payload detected by the web app | Alert + block |
| `MFA_BYPASS_ATTEMPT` | CRITICAL | 5 wrong TOTP codes after a correct password within 60 s | Alert + block |
| `SCAN_DETECTED` | HIGH | 30 requests to non-existent paths from one IP within 60 s | Alert + block |

**CloudTrail rules (13).** Alert only: CloudTrail source IPs can be AWS service endpoints, so the system does not block on them.

| Rule | Severity | Trigger |
|---|---|---|
| `ROOT_ACCOUNT_LOGIN` | CRITICAL | Any root console sign-in, successful or not (CIS AWS 1.7) |
| `CONSOLE_BRUTE_FORCE` | HIGH | 5 failed console sign-ins from one IP within 5 minutes |
| `CONSOLE_LOGIN_NO_MFA` | HIGH | Successful console sign-in without MFA |
| `MFA_TAMPERING` | CRITICAL | `DeactivateMFADevice`, `DeleteVirtualMFADevice` |
| `CLOUDTRAIL_TAMPERING` | CRITICAL | `StopLogging`, `DeleteTrail` |
| `KMS_KEY_TAMPERING` | CRITICAL | `ScheduleKeyDeletion`, `DisableKey` (would blind the encrypted incident table and trail) |
| `IAM_ACCESS_KEY_CREATED` | HIGH | `CreateAccessKey` |
| `IAM_POLICY_ATTACHED` | HIGH / CRITICAL | `Attach{User,Role,Group}Policy`; CRITICAL when the policy is `AdministratorAccess` |
| `IAM_INLINE_POLICY_PUT` | HIGH | `Put{User,Role,Group}Policy` |
| `IAM_POLICY_VERSION_CREATED` | HIGH | `CreatePolicyVersion` (rewrites a policy that is already attached) |
| `IAM_TRUST_POLICY_CHANGED` | HIGH | `UpdateAssumeRolePolicy` (lets an outside principal assume a role) |
| `IAM_LOGIN_PROFILE_CHANGED` | HIGH | `CreateLoginProfile`, `UpdateLoginProfile` |
| `IAM_USER_ADDED_TO_GROUP` | HIGH | `AddUserToGroup` |

**Administrative alerts (7, HIGH, never block).** The six role-governance events are `ADMIN_ROLE_CHANGED`, `USER_DISABLED`, `ADMIN_PIN_LOCKED`, `ADMIN_PIN_RESET`, `ROLE_REQUEST_CREATED` and `ROLE_CHANGE_FAILED`. The seventh, `SESSION_IP_CHANGED`, fires when a session cookie is used from an IP other than the sign-in IP. The Console then signs that session out.

Counters use atomic DynamoDB conditional updates, so they stay correct when many Detector invocations run in parallel. Each threshold fires exactly once per window, so a long attack produces one alert instead of hundreds.

#### Workflow

1. **Access:** users reach the web app through CloudFront over HTTPS. AWS WAF is attached to CloudFront and blocks banned IPs, request floods, and known bad inputs before they reach the server.
2. **Reaching the server:** CloudFront forwards allowed requests through the Internet Gateway to the Elastic IP of the EC2 instance (public subnet of the default VPC, `ap-southeast-1a`). The security group accepts only CloudFront, and Nginx checks the secret header before passing the request to Flask, which serves the sample web app and the SOC Console.
3. **Sign-in and authorization:** the web app signs users in with Cognito (TOTP 2FA). Role changes are sent to the Governance Lambda, which updates Cognito and stores the votes in DynamoDB; the EC2 instance itself cannot write to Cognito.
4. **Log collection:** the web app writes one JSON line per security event (`FAILED_LOGIN`, `MFA_FAILED`, `SQL_INJECTION`, `NOT_FOUND`, governance events...), and the CloudWatch Agent on EC2 ships them to `/logsentinel/sample-app`. CloudTrail records every management API call and streams it to `/logsentinel/cloudtrail` (both are in the *Monitoring and Cost* box).
5. **Detection:** subscription filters invoke the Detector Lambda for each batch of new log events. The Detector parses each event, updates the windowed counters and applies the 20 rules.
6. **Incident recording and IP blocking:** the Detector writes the incident to DynamoDB (KMS, 30-day TTL) and, for web attacks, a `BLOCKED_IP#<ip>` item with a 24-hour TTL. On the next request from that IP, the web app checks the block list (in-memory cache, re-checked every 60 s) and returns HTTP 403 `Access Denied by SOAR Active Defense`. Clean IPs are cached for only 5 s, so an IP that the Detector has just blocked is stopped by the web app within about 5 seconds.
7. **Email alert:** the Detector publishes the alert to Amazon SNS, which emails the administrator.
8. **Telegram alert:** the Detector sends a short HTML message (severity, rule, IP, account, time in UTC+7) to the administrator through the Telegram Bot API.
9. **Edge block sync:** EventBridge triggers the WafSync Lambda every minute. WafSync reads the blocked IPs from DynamoDB and updates the WAF IP set, so blocked IPs are stopped at CloudFront.
10. **SOC Console:** the web app reads incidents, statistics, and blocked IPs from DynamoDB, and writes only specific items (unblock an IP, revoke sessions, count AI questions). When an Admin unblocks an IP, the next WafSync run removes it from WAF.
11. **AI assistant:** "Ask AI" next to an incident sends the question and up to 10 related incidents to OpenAI over HTTPS through the Internet Gateway; outbound traffic is limited to port 443. The assistant explains and suggests steps, but cannot act.
12. **Archiving:** CloudTrail writes the original log files to S3 with a 30-day lifecycle.
13. **Investigation:** the analyst queries the CloudTrail logs in S3 with Athena in the `logsentinel` workgroup (1 GB scan cap); the Glue Data Catalog holds only the table definitions.

**Self-monitoring** (not numbered on the diagram): CloudWatch Alarms (Detector errors, WafSync errors, CloudTrail tampering, critical web incident) and AWS Budgets (80% actual, 100% forecast) email the administrator through SNS when the system itself fails or costs rise, and the `LogSentinel-Overview` dashboard shows the health of the pipeline at a glance.

**Example: a brute-force attack, end to end**

| Time | Event |
|---|---|
| t = 0 s | Attacker sends 5 wrong passwords to `/login` within a few seconds |
| ≈ 0 s | The web app logs 5 `FAILED_LOGIN` events and blocks the IP locally (provisional) |
| ≈ 2–5 s | The Detector reaches the threshold → `BRUTE_FORCE_DETECTED`, `BLOCKED_IP#<ip>`, SNS email, Telegram message |
| next request | The web app returns HTTP 403 |
| ≤ 60 s | WafSync adds `<ip>/32` to the WAF IP set; CloudFront now blocks the IP before it reaches EC2 |
| 24 h | The DynamoDB TTL expires the block; the next WafSync run removes the IP from WAF |

### 4. AWS Well-Architected Review

This section reviews the architecture against the pillars of the AWS Well-Architected Framework. For each pillar it lists the design decisions already implemented and the known gaps, with how each gap is handled.

#### 4.1 Operational Excellence

| Design decision | Implementation |
|---|---|
| Infrastructure as Code | Every resource is defined in AWS CDK (Python). The whole system can be redeployed to another account with `cdk deploy`, and removed with `cdk destroy`. |
| Configurable deployment modes | Context flags (for example `enable_edge`, `static_ip`, `admin_cidr`, `chat_model`; the full list is in section 5) switch between direct mode and edge mode without code changes. |
| Test before every deployment | 873 automated tests (197 of them red-team scenarios) run before each deployment. Detection rules are written test-first (TDD). |
| Observability of the system itself | Four CloudWatch Alarms fire when the Detector or WafSync fails, when CloudTrail is tampered with, or when a critical web incident occurs. The Detector publishes incident metrics (CloudWatch embedded metric format), shown with alarm status and the latest incidents on the `LogSentinel-Overview` dashboard. Lambda logs are kept in CloudWatch Logs. |
| Fixed log format contract | The web app and the Detector share a defined log format, so a change in the app does not silently break detection. |
| Safe server administration | Session Manager replaces SSH; no port 22 and no key pairs to manage. |
| Documented procedures | Contingency plans (section 8) describe what to do when EC2, WAF/CloudFront, or OpenAI fails, or when costs exceed the budget. Known weaknesses are recorded as `xfail` tests. |

#### 4.2 Security

| Layer | Implementation |
|---|---|
| Identity | Cognito with email verification and TOTP 2FA (mandatory for Admins). Three roles (Pending, Viewer, Admin). Role changes go through the Governance Lambda with majority voting, two approvers for disabling accounts, and at least two Admins kept at all times. |
| Least privilege | Each Lambda function and the EC2 instance has its own IAM role. EC2 writes to DynamoDB only through `dynamodb:LeadingKeys` conditions (`BLOCKED_IP#` delete, `REVOKED_SESSION#`, `ADMIN_PIN#`, `CHAT_QUOTA#`), and has no permission to write Cognito, change WAF or read the Telegram secret. Each role reads only the secrets it needs. |
| Detection of account abuse | CloudTrail is multi-Region, KMS-encrypted, with log file integrity validation. 13 CloudTrail rules detect root sign-in, console brute force, sign-in without MFA, CloudTrail and KMS tampering, MFA removal, and IAM privilege escalation. |
| Network protection | CloudFront is the only entry point. WAF blocks banned IPs, rate-limits login paths and all paths, and applies the AWS managed IP reputation and known-bad-inputs rule groups; an optional `console_cidrs` rule restricts the Console to listed IP ranges. The security group accepts only the CloudFront managed prefix list, and Nginx requires a secret header. Outbound traffic is limited to port 443. |
| Host protection | IMDSv2 required, encrypted EBS volume, systemd sandboxing, automatic security patches. |
| Data protection | DynamoDB and CloudTrail encrypted with a customer managed KMS key. Tokens and API keys stored in Secrets Manager, never in source code. |
| Application security | `Secure`/`HttpOnly`/`SameSite=Strict` cookies, CSRF tokens, CSP `default-src 'self'`, server-side session revocation on logout, sessions bound to the sign-in IP, a separate 6-digit PIN for the Roles page (5 wrong attempts lock it for 15 minutes), HTML escaping of attacker-supplied values in alerts. |
| AI safety | The assistant is read-only with no tools, receives at most 10 incidents with masked emails and truncated strings, treats log data as untrusted content, allows 30 questions per user per day, and uses `store=False`. System logs record only that a question was asked, never its text. |
| **Known gap** | The CloudFront → EC2 hop uses HTTP because there is no custom domain yet. It is mitigated by the prefix list and the secret header; the planned fix is a custom domain with a certificate for end-to-end HTTPS. |

#### 4.3 Reliability

| Design decision | Implementation |
|---|---|
| Detection does not depend on the web server | CloudWatch Logs, Lambda, DynamoDB, SNS, and EventBridge are managed, serverless, and Multi-AZ by design. CloudTrail detection and alerting keep working when EC2 is stopped. |
| Durable data | Incidents are stored in DynamoDB, and original CloudTrail logs in S3. Losing the EC2 instance does not lose incident data. |
| Automatic recovery on the host | `systemd` restarts Nginx, Flask, and the CloudWatch Agent if they crash. The Elastic IP keeps the origin address after Stop/Start, so CloudFront reconnects in about 10 seconds. |
| Failure detection | CloudWatch Alarms notify the administrator when the Detector or WafSync reports errors, so failures are not silent. |
| Self-healing blocks | Blocks expire after 24 hours through DynamoDB TTL; WafSync rebuilds the WAF IP set from DynamoDB every minute, so a missed run is corrected by the next one. |
| Fast rebuild | The infrastructure is code; a failed instance is replaced by running `cdk deploy` again. |
| **Known gap** | The web app and SOC Console run on a single EC2 instance in one AZ (`ap-southeast-1a`), which is a single point of failure for the web layer. This is an accepted trade-off for cost (about USD 28–30/month). The planned upgrade is an ALB with an Auto Scaling group across 2 AZs (about USD 70/month, section 7). |

#### 4.4 Performance Efficiency

| Design decision | Implementation |
|---|---|
| Right-sized compute | One `t3.micro` (burstable) instance is enough for small-business traffic. Heavy work (detection, alerting, block sync) runs in Lambda, not on the instance. |
| Event-driven, near real time | Subscription filters push each log event to the Detector as it arrives, instead of polling on a schedule. Lambda scales with the number of log events. |
| Block at the edge | WAF stops banned IPs and request floods at CloudFront, so blocked traffic never consumes EC2 resources. |
| Caching | The web app keeps the block list in an in-memory cache, so checking every request does not require a DynamoDB read. |
| Query on demand | Athena queries CloudTrail logs directly in S3 with no database to run or load. |
| Scaling path | When traffic grows, the web layer moves to an ALB with Auto Scaling; the serverless layer already scales without changes. |

#### 4.5 Cost Optimization

| Design decision | Effect |
|---|---|
| Serverless for the processing layer | Lambda, DynamoDB, SNS, EventBridge, Cognito, and Athena are billed per use and stay within the free tier at low traffic. |
| No NAT Gateway | The instance sits in a public subnet with outbound traffic limited to port 443, avoiding the fixed hourly cost of a NAT Gateway. |
| Two deployment modes | Direct mode costs about USD 7–17/month; edge mode (CloudFront and WAF) costs about USD 28–30/month and is enabled only when needed. |
| Stop EC2 when not needed | Running the instance 8 hours/day lowers direct mode to about USD 7–8/month, while serverless detection keeps running. |
| Data lifecycle | DynamoDB items expire after 30 days (TTL) and CloudTrail files in S3 after 30 days (lifecycle rule), so storage does not grow without limit. |
| Capped variable costs | 1 GB scan limit per Athena query, 30 AI questions per user per day, rate limits in Nginx and WAF. |
| Cost visibility | AWS Budgets emails at 80% of actual cost and when forecast cost exceeds 100% of the budget. |

The full cost breakdown is in section 7.

#### 4.6 Sustainability

Sustainability is recorded for completeness. The design uses managed and serverless services that run only when there is work, a single right-sized instance that can be stopped outside working hours, automatic deletion of data after 30 days, and blocking of malicious traffic at the edge before it consumes compute.

### 5. Technical Implementation

#### Implementation Phases

1. **Research and architecture design:** study common attack patterns and how they appear in logs, define the log format contract between the web app and the Detector, and draw the architecture diagram.
2. **Cost estimation and feasibility check:** estimate costs from Singapore list prices, compare direct mode and edge mode, and choose cost-saving options (for example, no NAT Gateway, running EC2 only when needed).
3. **Core detection pipeline:** CDK for VPC, EC2, CloudWatch Logs, CloudTrail, the Detector Lambda, DynamoDB, SNS, and KMS. Detection rules are written test-first (TDD).
4. **Automated response and alerting:** 24-hour IP blocking, Telegram alerts, the WafSync Lambda, CloudFront, and WAF.
5. **SOC Console, identity, and AI assistant:** Cognito, the Governance Lambda, the Console, and a controlled OpenAI integration.
6. **Investigation, monitoring, and hardening:** Athena, CloudWatch Alarms, AWS Budgets, security review, red-team testing, and documentation.

#### Technical Requirements

- **Infrastructure:** AWS CDK v2 (Python), Region `ap-southeast-1`. AWS requires the WAF web ACL for CloudFront to be created in `us-east-1`. Behaviour is set with deploy-time context flags: `-c admin_cidr=<ip>/32` (admin IP range, never blocked), `-c alert_email=...` (SNS and budget alerts), `-c enable_edge=true` (CloudFront and WAF), `-c static_ip=true` (Elastic IP), `-c chat_model=...` (AI assistant model), `-c console_cidrs=<cidr,...>` (optional WAF rule: only these ranges can open the Console), `-c monthly_budget_usd=...` (budget amount, default 20; 0 disables it), and `-c detector_max_concurrency=<n>` (optional reserved concurrency cap for the Detector).
- **Server:** Amazon Linux 2023, Nginx, Flask, CloudWatch Agent. IMDSv2 is enforced and the EBS volume is encrypted. Services run in a systemd sandbox, install security patches automatically, and can only connect outbound on port 443.
- **Web application:** `Secure` / `HttpOnly` / `SameSite=Strict` cookies, CSRF tokens, CSP `default-src 'self'`, and immediate session revocation on logout.
- **Data:** the DynamoDB table is KMS-encrypted and items expire after 30 days. The Telegram token, OpenAI API key, and CloudFront secret header are stored in Secrets Manager.
- **Testing:** 873 automated tests (197 of them red-team scenarios), run before every deployment with `pytest`. The `attack_sim.py` script simulates attacks in two modes: `http` sends real brute-force traffic through CloudFront, and `logs` injects test events for every web rule into CloudWatch Logs. The SQL injection filter was tested against 41 evasion techniques (0 bypassed) and 28 normal search queries (0 false positives).
- **Source code:** [github.com/roseisred0-cell/log-sentinel](https://github.com/roseisred0-cell/log-sentinel)

| Path | Content |
|---|---|
| `app.py`, `log_sentinel/` | CDK app: main stack, edge stack (`us-east-1`), CloudTrail + Athena |
| `lambda_src/` | Detector and WafSync Lambda code |
| `sample_app/` | Flask web app, SOC Console, Governance Lambda, AI assistant, Nginx/systemd/CloudWatch Agent configs |
| `tests/unit/` | Test suite, including red-team scenarios |
| `attack_sim.py`, `iam_tamper.py` | Attack simulation scripts (web and AWS account) |
| `docs/` | `USER_GUIDE.md`, `LOG_CONVENTION.md` (log contract between web app and Detector), `SECURITY_REVIEW.md` |

### 6. Timeline & Milestones

The internship lasts 12 weeks, from 14/09/2026 to 14/12/2026. Project work ran in parallel with the weekly learning plan recorded in the Worklog: the first half focused on learning AWS services, the architecture was drafted at the mid-term review in week 8, and the system was built in weeks 9–11 and finalized in week 12.

| Phase | Period | Learning (Worklog) | Project milestone |
|---|---|---|---|
| AWS fundamentals | Weeks 1–4 | IAM, VPC, EC2, S3 | Get familiar with the AWS Console, CLI and core services. |
| Monitoring and data services | Weeks 5–7 | CloudWatch, Systems Manager, DynamoDB, API Gateway | Explore the project idea: common attack patterns and how they appear in logs. |
| Design and estimation | Week 8 | Cognito, mid-term review | Draft the architecture with mentor feedback; define the log convention; first cost estimate. |
| Core detection and automated response | Weeks 9–10 | EventBridge, AWS WAF & Shield, Amazon Bedrock | Detector runs web and CloudTrail rules; email and Telegram alerts; three-layer IP blocking with CloudFront + WAF and WafSync. |
| Console, identity, AI | Weeks 10–11 | Bedrock AgentCore | Cognito sign-in and 2FA, Governance Lambda, SOC Console, read-only AI assistant. |
| Hardening and reporting | Week 12 | Final project | Athena, CloudWatch Alarms, Budgets, red-team tests, Well-Architected review, documentation, workshop, final presentation. |

### 7. Budget Estimation

Estimates use Singapore (`ap-southeast-1`) list prices (November 2026) at small-business traffic levels (a few thousand requests per day, a few dozen alerts per month), rounded and before tax.

| Deployment mode | USD/month |
|---|---|
| Direct mode, instance running 24/7 | about 17 |
| Direct mode, instance running 8 hours/day | about 7–8 |
| **Edge mode (CloudFront and WAF), as in the diagram** | **about 28–30** |
| Future 2-AZ design (ALB + Auto Scaling with at least 2 instances) | about 70 |

#### Infrastructure Costs (edge mode)

| Service | Configuration | USD/month |
|---|---|---|
| Amazon EC2 | 1 × `t3.micro`, running 24/7 | ~9.6 |
| Public IPv4 (Elastic IP) | 1 address × 730 hours | ~3.7 |
| Amazon EBS | 8 GB gp3, encrypted | ~0.8 |
| AWS WAF | 1 web ACL + 5 rules (block list, 2 rate limits, 2 AWS managed rule groups) + requests | ~11 |
| AWS KMS | 1 customer managed key | ~1 |
| AWS Secrets Manager | 3 secrets (Telegram, OpenAI, CloudFront header) | ~1.2 |
| Amazon CloudWatch | Log ingestion, 30-day retention, alarms, dashboard | ~1–2 |
| AWS CloudTrail | First management-events trail | 0 |
| CloudFront, Lambda, DynamoDB, SNS, Cognito, EventBridge, Athena, S3 | Low traffic | ~0 (within free tier) |
| **Total** | | **~28–30** |

Most of the cost comes from WAF (about USD 11) and EC2 with its public IPv4 address (about USD 13). The account currently runs on the Free plan with AWS credits, so the actual amount paid during the project is USD 0. AI assistant (OpenAI) usage is billed separately by tokens and is capped at 30 questions per user per day.

#### Cost of the 2-AZ Upgrade (not deployed)

| Added to edge mode | USD/month |
|---|---|
| Application Load Balancer (including 2 IPv4 addresses) | ~26 |
| Second EC2 instance + EBS + IPv4 | ~14 |
| **Total** | **~70** |

A custom `.net` domain would add about USD 15–17/year, plus USD 0.50/month for a Route 53 hosted zone; the ACM certificate is free.

#### Denial-of-Wallet Guardrails

| Cost driver under attack | Guardrail |
|---|---|
| Request floods (CloudWatch ingestion ≈ USD 0.7/GB, Lambda, DynamoDB writes) | Rate limits in Nginx and WAF; optional Detector concurrency cap (`detector_max_concurrency`) |
| DynamoDB reads from one IP flooding | In-memory block-list cache: about one read per IP every 5 s per worker (2 Gunicorn workers) for clean IPs, and every 60 s for blocked IPs. IP rotation is only bounded in memory (10,000 cache entries) and is stopped by the Nginx and WAF rate limits |
| Athena scans (USD 5/TB) | 1 GB limit per query in the workgroup |
| OpenAI tokens | 30 questions per user per day (DynamoDB counter) |
| Overall bill | AWS Budgets email at 80% actual and 100% forecast of the monthly budget (USD 20 by default) |

After the final presentation, `cdk destroy` removes every recurring charge.

### 8. Risk Assessment

#### Risk Matrix

| Risk | Impact | Probability |
|---|---|---|
| The EC2 instance or AZ `ap-southeast-1a` fails, taking the web app and Console offline | Medium | Low |
| Legitimate users behind the same NAT as an attacker are blocked | Medium | Medium |
| An attacker rotates IPs to evade IP-based blocking | Medium | Medium |
| A compromised EC2 instance writes fake events to its own log group | Medium | Low |
| New SQL injection payloads bypass the pattern-based filter | High | Medium |
| Attacks drive up costs (Denial of Wallet) | Medium | Low |
| Prompt injection hidden in logs influences the AI assistant | Low | Medium |
| Leaked tokens or API keys | High | Low |
| The CloudFront → EC2 hop still uses HTTP because there is no custom domain yet | Medium | Low |

#### Mitigation Strategies

- **Availability:** detection and alerting are serverless and keep running when EC2 is stopped. `systemd` restarts services automatically, and the Elastic IP keeps the address unchanged.
- **Wrongful blocks:** blocks last only 24 hours, admins can unblock immediately from the Console, and the admin IP range (`admin_cidr`) is never blocked.
- **SQL injection filter:** tested against 41 evasion techniques (0 bypassed) and 28 normal search queries (0 false positives), with WAF and rate limiting as additional layers.
- **Cost:** rate limits, in-memory cache, Athena scan cap, AI question cap, and AWS Budgets.
- **AI:** read-only access, fenced log data, masked emails, truncated strings, `store=False`.
- **Secrets:** Secrets Manager, least-privilege IAM, and Session Manager instead of SSH.
- **Origin access:** the security group accepts only the CloudFront prefix list plus the secret header.

#### Contingency Plans

- If EC2 fails: run `cdk deploy` again to build a new instance. Incident data in DynamoDB is unaffected.
- If WAF or CloudFront has problems: redeploy in direct mode (without `-c enable_edge=true`). IP blocking in the web app and Detector keeps working.
- If OpenAI is unavailable: the Console keeps working fully; only the "Ask AI" button is disabled.
- If costs exceed the budget: stop EC2 outside working hours (about USD 7–8/month) or `cdk destroy` stacks that are not needed.

#### Known Limitations and Planned Fixes

| Limitation | Current mitigation | Planned fix |
|---|---|---|
| CloudFront → EC2 hop uses HTTP (no custom domain yet) | Prefix-list-only security group + secret origin header | Custom domain and certificate for end-to-end HTTPS |
| Web app and Console on one EC2 instance in one AZ | Serverless detection keeps running; systemd restarts; Elastic IP; `cdk deploy` rebuilds | ALB + Auto Scaling across 2 AZs (≈ USD 70/month) |
| IP-based blocking can be evaded by rotating IPs, and can block users behind the same NAT | Account-level and system-wide rules (alert only), 2FA, WAF IP reputation list, 24 h expiry, one-click unblock, sessions bound to IP | Account lockout on `ACCOUNT_UNDER_ATTACK`; WAF CAPTCHA on login paths during a spike |
| Pattern-based SQL injection filter can miss new payloads | WAF Known bad inputs rule group, rate limits | Add the AWS managed SQLi/OWASP rule sets |
| A compromised EC2 instance could write fake events to its own log group | Least-privilege role, `admin_cidr` never blocked | Separate log-writer identity / signed events |
| Monitors only its own sample web app, single tenant | — | Agent or log-forwarding contract for customer apps; multi-tenant design |

The three most important known weaknesses are recorded as `xfail` tests, so they stay visible in every test run.

### 9. Expected Outcomes

#### Technical Improvements

- Attacks are detected and alerted within seconds. Verified with `attack_sim.py logs`: `BRUTE_FORCE_DETECTED`, `SQL_INJECTION`, and `MFA_BYPASS_ATTEMPT` incidents were recorded in DynamoDB and alerted by email and Telegram, and the test IP `198.51.100.23` was added to the WAF IP set within about one minute. Verified end to end with `attack_sim.py http` from a network outside `admin_cidr`: six wrong passwords sent through CloudFront triggered `BRUTE_FORCE_DETECTED`, and the attacker then received `[OK] HTTP 403 - Access Denied by SOAR Active Defense`.
- Automatic three-layer IP blocking; blocked IPs are stopped at CloudFront within about one minute.
- 873 automated tests, including 197 red-team scenarios. Three known weaknesses are deliberately documented with `xfail` tests: sign-up limits are per IP only (no CAPTCHA), users sharing a NAT with an attacker can be blocked, and the EC2 instance can write fake events to its own log group if it is compromised.

#### Long-term Value

- A low-cost SIEM/SOAR blueprint that small businesses can redeploy with CDK.
- Next steps: add a custom domain for end-to-end HTTPS, expand to 2 AZs (ALB + Auto Scaling), support monitoring of customers' own websites, and support multiple tenants.

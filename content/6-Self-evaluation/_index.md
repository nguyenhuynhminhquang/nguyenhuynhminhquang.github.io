---
title: "Self-Assessment"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

During my internship at the **First Cloud AI Journey (FCAJ)** program from **14/09/2026** to **14/12/2026**, I had the opportunity to learn AWS from the fundamentals and apply that knowledge to a real project on a real AWS account.

I was the **team leader** of **LogSentinel**, a centralized log monitoring (SIEM) and automated response (SOAR) system on AWS for small and medium businesses. LogSentinel collects web application logs and AWS CloudTrail activity, detects attacks with 20 rules, blocks attacking IPs automatically at three layers (web app, Lambda Detector and AWS WAF on CloudFront), and alerts administrators by email, Telegram and a SOC Console with a read-only AI assistant. The whole infrastructure is written in AWS CDK (Python) and runs in `ap-southeast-1` for about USD 28–30 per month in edge mode.

As team leader, I was responsible for:

- **Architecture and design:** choosing the services, drawing the architecture diagram, defining the log format contract between the web app and the Detector, and reviewing the design against the AWS Well-Architected Framework.
- **Planning and coordination:** splitting the work into phases (detection pipeline → automated response → SOC Console, identity and AI → investigation, monitoring and hardening), assigning tasks and tracking progress against the 12-week timeline.
- **Quality and security:** keeping the test suite (873 automated tests, 197 of them red-team scenarios) passing before each deployment, and reviewing least-privilege IAM, encryption and secret handling.
- **Documentation and presentation:** writing the proposal, the workshop guide and the cost estimate, and presenting the project.

Through this project I improved my skills in **cloud architecture, AWS CDK, serverless and event-driven design, cloud security, cost estimation, technical writing and team leadership**. Outside the project, I attended three AWS events and published three blog posts on cloud security in the AWS Study Group.

To objectively reflect on my internship period, I evaluate myself based on the following criteria:

| No. | Criteria                            | Description                                                                                      | Good | Fair | Average |
| --- | ----------------------------------- | ------------------------------------------------------------------------------------------------ | ---- | ---- | ------- |
| 1   | **Professional knowledge & skills** | Understanding of the field, applying knowledge in practice, proficiency with tools, work quality | ✅    | ☐    | ☐       |
| 2   | **Ability to learn**                | Ability to absorb new knowledge and learn quickly                                                | ✅    | ☐    | ☐       |
| 3   | **Proactiveness**                   | Taking initiative, seeking out tasks without waiting for instructions                            | ✅    | ☐    | ☐       |
| 4   | **Sense of responsibility**         | Completing tasks on time and ensuring quality                                                    | ✅    | ☐    | ☐       |
| 5   | **Discipline**                      | Adhering to schedules, rules, and work processes                                                 | ☐    | ✅    | ☐       |
| 6   | **Progressive mindset**             | Willingness to receive feedback and improve oneself                                              | ✅    | ☐    | ☐       |
| 7   | **Communication**                   | Presenting ideas and reporting work clearly                                                      | ☐    | ✅    | ☐       |
| 8   | **Teamwork**                        | Working effectively with colleagues and participating in teams                                   | ✅    | ☐    | ☐       |
| 9   | **Professional conduct**            | Respecting colleagues, partners, and the work environment                                        | ✅    | ☐    | ☐       |
| 10  | **Problem-solving skills**          | Identifying problems, proposing solutions, and showing creativity                                | ✅    | ☐    | ☐       |
| 11  | **Contribution to project/team**    | Work effectiveness, innovative ideas, recognition from the team                                  | ✅    | ☐    | ☐       |
| 12  | **Overall**                         | General evaluation of the entire internship period                                               | ✅    | ☐    | ☐       |

### Strengths

- **Applying knowledge to a real system:** I combined services learned week by week (EC2, CloudWatch, Lambda, DynamoDB, Cognito, EventBridge, WAF, Athena) into one working pipeline, deployed entirely with Infrastructure as Code.
- **Security mindset:** the project follows least privilege, KMS encryption, Secrets Manager and Session Manager, and I deliberately documented known weaknesses (single-AZ web layer, HTTP between CloudFront and EC2) instead of hiding them.
- **Cost awareness:** I compared direct mode and edge mode, avoided a NAT Gateway, and added guardrails such as AWS Budgets alerts, an Athena scan limit and a daily cap on AI questions.
- **Leadership:** I kept the team aligned on one architecture and one timeline, and made sure each part was tested before it was merged and deployed.

### Needs Improvement

- **Foundational knowledge:** my understanding of networking, Linux and in-depth security is still not solid enough. I plan to study these more systematically, for example by preparing for the AWS Certified Solutions Architect – Associate and AWS Certified Security – Specialty exams.
- **Time management:** I sometimes underestimated tasks and left too much work for the final weeks, especially documentation. In future projects I will break work into smaller tasks with clear deadlines and finish documentation alongside development.
- **Dependence on AI tools:** I used AI coding assistants a lot to move fast. I want to rely on them less for core logic, and make sure I fully understand, review and can explain every piece of code that goes to production.
- **Communication and presentation:** I need to present ideas and report progress more clearly and confidently, especially in front of an audience. I will practice by presenting my work more often and preparing short, structured updates (problem → solution → result).

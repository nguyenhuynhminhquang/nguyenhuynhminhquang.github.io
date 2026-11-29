---
title: "Event 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Summary Report: “Navigating the Future of Cloud & AI in Vietnam” – Keynote by Amazon CTO Werner Vogels

**Date & Time:** 09:00, October 2, 2026  
**Location:** 26th Floor, Bitexco Tower, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City  
**Role:** Attendee

### Event Objectives

- Share the lessons Amazon learned while building infrastructure at global scale
- Present the principles of operational excellence behind AWS
- Discuss the future of software engineering as AI automates more of day-to-day coding
- Describe the qualities a developer needs to stay relevant: the “Renaissance Developer”

### Speaker

- **Dr. Werner Vogels** – Chief Technology Officer and Vice President, Amazon

### Key Highlights

#### A multi-million-dollar outage and the birth of homegrown core technology

- On December 12, the peak shopping day of the holiday season, Amazon's relational database cluster (RAC) became overloaded and hit a latent bug. Customer data storage was down for an entire day, costing millions of dollars.
- The vendor said Amazon was pushing the product beyond its original design limits, and Vogels agreed.
- A usage analysis showed:
  - **70%** of database workloads were simple key-value lookups (e.g., getting a shopping cart by ID)
  - **20%** used single tables with no joins
  - Only **10%** actually needed relational features
- Amazon then built its own distributed key-value store. That work became the foundation of **Dynamo** and later **Amazon DynamoDB**.
- **Lesson:** at extreme scale, depending on off-the-shelf products for core problems is a major operational risk. Be ready to build your own technology where it matters most.

#### Four pillars of operational excellence

1. **Measure at the 99.9th percentile:** median latency hides the experience of the worst half of users. Optimizing at P99.9 improves the whole curve.
2. **“Everything fails all the time”:** systems are designed so that losing one or two data centers does not interrupt service.
3. **GameDays:** teams deliberately disconnect production data centers during drills to test automated failover, removing manual steps and automating data synchronization on recovery.
4. **Inverting the IT economic model:** pay-as-you-go frees customers from long upfront contracts. The provider must then earn the customer's trust with excellent service every day.

#### The “Renaissance Developer”

Vogels says developers will not become obsolete if they keep evolving. He described five traits:

- **Curiosity and continuous learning:** languages and frameworks keep changing, so learning is a lifelong commitment.
- **Systems thinking:** understand how services interact at scale, not just your own module.
- **Ownership:** AI can write code, but the engineer is still responsible for production bugs, security vulnerabilities and architectural integrity.
- **T-shaped expertise:** deep specialization plus broad knowledge of adjacent areas (UI, business logic, databases).
- **Communication:** find the real business problem behind a hype-driven request and explain trade-offs, e.g. the cost difference between 99% and 99.99% uptime.

#### AI as a catalyst, humans as the core

- AI has shrunk prototyping cycles **“from weeks to hours.”**
- Vogels called AI **“an imprecise, natural-language compiler.”** Its output still needs human review for security, edge cases and efficiency.
- AI handles repetitive work well. Judgment, creativity, empathy and professional pride remain human.
- He closed with Grace Hopper's words: *“The most dangerous phrase in the language is, ‘We've always done it this way.’”*

### Key Takeaways

#### Engineering mindset

- **Choose technology from real usage data:** the 70/20/10 analysis shows that knowing your workload matters more than following the default choice.
- **Design for failure:** assume components will fail and automate recovery.
- **Measure what users actually feel:** use tail latency (P99, P99.9) instead of averages.

#### Career in the AI era

- AI makes developers faster but does not take away their **responsibility** for what goes to production.
- **Systems thinking** and **communication** become more valuable as code gets cheaper to produce.
- Continuous learning is the best protection against automation.

### Applying to Work

- **DynamoDB design:** apply the key-value mindset when modeling data, starting from access patterns (connected to what I learned in Week 6 of my worklog).
- **Monitoring:** add P99 / P99.9 latency metrics and alarms in CloudWatch instead of only looking at averages.
- **Resilience:** design my project across multiple AZs and practice small “GameDay” drills, such as stopping an instance and checking automatic recovery.
- **Using AI tools:** treat code from Amazon Bedrock or coding assistants as a draft that I must review for security and edge cases.
- **Communication:** explain cost and availability trade-offs clearly when presenting my final project.

### Event Experience

Seeing Dr. Werner Vogels speak in person was one of the most memorable moments of my internship. Together with the other First Cloud AI Journey members, I heard one of the people who shaped AWS share how Amazon learned to operate at global scale.

#### Learning from real stories
- The story of the December 12 outage helped me understand **why DynamoDB exists**. It came from a real problem, not just a design on paper.
- The 70/20/10 numbers showed me how important it is to look at data before picking a technology.

#### Rethinking my role as a developer
- The “Renaissance Developer” idea answered a question many of us interns had: will AI replace developers? The answer is to keep learning, think in systems and take ownership of the work.
- The description of AI as an “imprecise, natural-language compiler” changed how I use AI tools. I now review every output carefully.

#### Networking
- The event gathered hundreds of FCAJ members and AWS staff in one room, a great chance to meet peers and share what we were learning.

#### Lessons learned
- Operational excellence comes from measuring the right things, expecting failure and practicing recovery.
- Technology changes, but curiosity, ownership and clear communication stay valuable.

#### Event photos

![Check-in at the event](/images/4-EventParticipated/4.2-Event2/checkin.png)

![Group photo with Dr. Werner Vogels and First Cloud AI Journey members](/images/4-EventParticipated/4.2-Event2/group-photo.png)

#### Reference

- [The Invariable Lessons of Tech and Humanity: Key Takeaways from Amazon CTO Werner Vogels – AWS Builder Center](https://builder.aws.com/content/3KBSLeKsdkk6uMUPq7d9Xxa5jbS/the-invariable-lessons-of-tech-and-humanity-key-takeaways-from-amazon-cto-werner-vogels)

> Overall, the keynote gave me both technical lessons from Amazon's history and a clear direction for growing as an engineer in the AI era.

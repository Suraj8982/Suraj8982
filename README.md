# Hi, I'm Suraj Chelani 👋

I'm a Senior Software Engineer with 4.5 years of experience building Java and Spring Boot microservices on AWS. I currently work at Bounteous (formerly Accolite Digital) on revenue analytics and sales forecasting, including LLM features in production.

## Featured project: LeaseLedger

**[Live demo](https://day7qponw62sz.cloudfront.net)** · **[Code](https://github.com/Suraj8982/LeaseLedger)**

[![CI](https://github.com/Suraj8982/LeaseLedger/actions/workflows/ci.yml/badge.svg)](https://github.com/Suraj8982/LeaseLedger/actions/workflows/ci.yml)

A rent management app for the UAE, where a year's rent is often paid in a few cheques. Managers create leases and track payments; tenants pay by card and report maintenance problems.

- **Payments:** Stripe Checkout in test mode, with signed, idempotent webhooks and protection against duplicate charges
- **Concurrency:** row locks stop two people leasing the same unit, proven by a test with eight simultaneous requests
- **Reliability:** notifications go through a transactional outbox and Amazon SQS, so a queue or mail outage doesn't lose them
- **Delivery:** 94 tests, and GitHub Actions deploys only when they pass

Built with Java 17, Spring Boot, PostgreSQL, React, TypeScript, AWS and Docker. The demo's free server sleeps when idle, so it can take a minute or two to wake up.

## What I work with

| | |
|---|---|
| **Languages** | Java, Python, SQL, JavaScript, TypeScript |
| **Backend** | Spring Boot, Spring Data JPA, Hibernate, REST APIs, microservices, RabbitMQ |
| **Frontend** | React, HTML, CSS |
| **Cloud and DevOps** | AWS (EC2, RDS, S3, SQS, SNS, CloudFront), Docker, GitHub Actions, CircleCI |
| **Data** | PostgreSQL, MySQL, MongoDB, DynamoDB, Apache Airflow, Databricks |
| **AI** | Prompt engineering, LLM output guardrails, Claude Code |
| **Monitoring** | Splunk, Kibana, Datadog |

## Certification

[Claude Certified Architect - Foundations](https://credly.com/badges/73b677fb-c068-4eb5-aa21-a2fc814b1909), Anthropic

## Contact

[LinkedIn](https://www.linkedin.com/in/suraj-chelani-468b55170/) · [surajchelani012@gmail.com](mailto:surajchelani012@gmail.com)

# 13 · Exam Format and Cloud Basics

Summarised in our own words from the kananinirav study notes (MIT license), which reproduce parts of the AWS exam guide. Verify current details in the official AWS exam guide.

## Exam format (AIF-C01)

| Item | Detail |
|---|---|
| Scored questions | 50 |
| Unscored questions | 15 (not identified; used to evaluate future questions) |
| Scoring | Scaled score 100–1,000; passing score 700 |
| Scoring model | Compensatory: you only need to pass overall, not each domain |
| Guessing penalty | None; unanswered questions are scored as incorrect |
| Target candidate | Up to 6 months of exposure to AI/ML on AWS; uses but does not necessarily build AI/ML solutions |

### Question types

| Type | How it works |
|---|---|
| Multiple choice | One correct answer and three distractors |
| Multiple response | Two or more correct answers out of five or more options; all must be selected |
| Ordering | Put 3–5 responses in the correct order |
| Matching | Match responses to 3–7 prompts; all pairs must be correct |
| Case study | One scenario with two or more questions, each scored separately |

Domain weights: Domain 1 20%, Domain 2 24%, Domain 3 28%, Domain 4 14%, Domain 5 14%.

## Cloud computing basics

- **Cloud computing:** on-demand delivery of compute, storage, databases and other IT resources with pay-as-you-go pricing.
- **Deployment models:** public cloud (provider-operated, shared), private cloud (single organisation), hybrid (combination).
- **Five characteristics:** on-demand self-service, broad network access, resource pooling, rapid elasticity, measured service.
- **Advantages:** cost savings, speed and agility, scalability, high availability, global reach, security.

| Service model | What you manage | AWS example |
|---|---|---|
| IaaS | OS, runtime, applications | Amazon EC2 |
| PaaS | Applications and data | AWS Elastic Beanstalk |
| SaaS | Nothing; use the application | Hosted applications |

**Pricing fundamentals:** pay for compute time, storage used, and data transfer out (data transfer in is generally free).

## Core services in AI workflows

| Service | Role |
|---|---|
| Amazon S3 | Store datasets, documents, model artifacts, logs |
| Amazon EC2 | Compute, including GPU instances |
| AWS Lambda | Serverless code for event-driven processing |
| Amazon SageMaker | Build, train, deploy ML models |
| AWS Glue | Data catalog and ETL |
| Amazon Kinesis | Streaming data ingestion |

Related: [01 · Fundamentals of AI and ML](01-ai-ml-fundamentals.md)

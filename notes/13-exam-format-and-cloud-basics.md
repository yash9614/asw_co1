# 13 · Exam Format and Cloud Basics

Summarised in our own words from the kananinirav study notes (MIT license), which reproduce parts of the AWS exam guide. **Iteration 4:** checked and corrected against the official [AIF-C01 exam guide, version 1.2 (October 29, 2026)](https://docs.aws.amazon.com/pdfs/aws-certification/latest/ai-practitioner-01/ai-practitioner-01.pdf) and the [certification page](https://aws.amazon.com/certification/certified-ai-practitioner/).

## Exam format (AIF-C01)

| Item | Detail |
|---|---|
| Total questions | 65 ([certification page](https://aws.amazon.com/certification/certified-ai-practitioner/): "Exam format 65 questions") |
| Duration | 90 minutes ([certification page](https://aws.amazon.com/certification/certified-ai-practitioner/): "Exam duration 90 minutes") |
| Scored questions | 50 |
| Unscored questions | 15 (not identified; used to evaluate future questions) |
| Scoring | Scaled score 100–1,000; passing score 700 |
| Scoring model | Compensatory: you only need to pass overall, not each domain |

For registration, ID, retakes, accommodations and a study plan, see [17 · Study plan, hands-on labs and exam logistics](17-study-plan-labs-and-logistics.md#exam-logistics).
| Guessing penalty | None; unanswered questions are scored as incorrect |
| Target candidate | Up to 6 months of exposure to AI/ML on AWS; uses but does not necessarily build AI/ML solutions |

### Question types

Guide version 1.2 says: "There are two types of questions on the exam."

| Type | How it works |
|---|---|
| Multiple choice | One correct answer and three distractors |
| Multiple response | Two or more correct answers out of five or more options |

**Iteration 4 correction:** earlier versions of this note also listed ordering, matching and case study questions, taken from the reference study notes. The current guide (1.2) lists only multiple choice and multiple response. Older practice sets in this repository still contain ordering and matching items, which remain useful for revision. [Mock exam 2](../practice/mock-exam-2.md) follows guide 1.2 and uses only multiple choice and multiple response.

Domain weights: Domain 1 20%, Domain 2 24%, Domain 3 28%, Domain 4 14%, Domain 5 14%.

### Recommended AWS knowledge (from the guide)

- Familiarity with core AWS services (for example Amazon EC2, Amazon S3, AWS Lambda, Amazon Bedrock and Amazon SageMaker AI) and their use cases.
- The AWS shared responsibility model.
- IAM for securing and controlling access to AWS resources.
- AWS service pricing models.

### Out of scope for the target candidate (examples from the guide)

Developing or coding models, implementing data or feature engineering, hyperparameter tuning, building and deploying pipelines, mathematical or statistical analysis of models, implementing security or compliance protocols, and developing governance frameworks.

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
| Amazon SageMaker AI | Build, train, deploy ML models (formerly Amazon SageMaker) |
| AWS Glue | Data catalog and ETL |
| Amazon Kinesis | Streaming data ingestion |

Related: [01 · Fundamentals of AI and ML](01-ai-ml-fundamentals.md) · [14 · Exam guide coverage map](14-exam-guide-coverage-map.md)

# Cloud Computing and Exam Format

Summarised in our own words from the kananinirav study notes (MIT license), which reproduce parts of the AWS exam guide. checked and corrected against the official [AIF-C01 exam guide, version 1.2 (October 29, 2026)](https://docs.aws.amazon.com/pdfs/aws-certification/latest/ai-practitioner-01/ai-practitioner-01.pdf) and the [certification page](https://aws.amazon.com/certification/certified-ai-practitioner/).

## Exam format (AIF-C01)

| Item | Detail |
|---|---|
| Total questions | 65 ([certification page](https://aws.amazon.com/certification/certified-ai-practitioner/): "Exam format 65 questions") |
| Duration | 90 minutes ([certification page](https://aws.amazon.com/certification/certified-ai-practitioner/): "Exam duration 90 minutes") |
| Scored questions | 50 |
| Unscored questions | 15 (not identified; used to evaluate future questions) |
| Scoring | Scaled score 100–1,000; passing score 700 |
| Scoring model | Compensatory: you only need to pass overall, not each domain |

For registration, ID, retakes, accommodations and a study plan, see [Study plan, hands-on labs and exam logistics](../../study-plan-labs-and-logistics.md#exam-logistics).
| Guessing penalty | None; unanswered questions are scored as incorrect |
| Target candidate | Up to 6 months of exposure to AI/ML on AWS; uses but does not necessarily build AI/ML solutions |

### Question types

Guide version 1.2 says: "There are two types of questions on the exam."

| Type | How it works |
|---|---|
| Multiple choice | One correct answer and three distractors |
| Multiple response | Two or more correct answers out of five or more options |

**Correction:** earlier versions of this note also listed ordering, matching and case study questions, taken from the reference study notes. The current guide (1.2) lists only multiple choice and multiple response. Older practice sets in this repository still contain ordering and matching items, which remain useful for revision. [Mock exam 2](../../practice-exam/mock-exam-2.md) follows guide 1.2 and uses only multiple choice and multiple response.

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

## Problems the cloud solves and common use cases

| Traditional IT problem | How the cloud helps |
|---|---|
| Large upfront spending on hardware | Pay-as-you-go: pay only for what you use |
| Capacity sized for peak demand | Scale up or down as demand changes |
| Limited locations and slow procurement | Use infrastructure in many Regions and provision resources in minutes |

**Common cloud use cases:** web hosting, application hosting, big data analytics, backup and storage, and disaster recovery.

## AWS global infrastructure

- **Region:** a geographic area that contains multiple Availability Zones. Choose Regions for latency, cost, and data residency or compliance needs.
- **Availability Zone (AZ):** one or more discrete data centres in a Region, separated so that a failure in one AZ does not take down the others. Running across several AZs gives high availability.
- **Edge location:** a site close to users that caches content and serves requests with lower latency.

## Core services in more detail

### Amazon S3 storage classes

S3 stores objects in buckets. All storage classes are designed for very high durability (11 nines); they differ mainly in storage price, retrieval cost and how quickly data can be read.

| Storage class | Best for |
|---|---|
| S3 Standard | Frequently accessed data, such as active training datasets |
| S3 Standard-IA and S3 One Zone-IA | Data accessed less often but needed quickly; One Zone-IA keeps data in a single AZ and costs less |
| S3 Glacier Instant Retrieval | Archive data that is rarely accessed but must be retrieved in milliseconds |
| S3 Glacier Flexible Retrieval | Archives where retrieval in minutes to hours is acceptable |
| S3 Glacier Deep Archive | Long-term archives with the lowest storage cost and retrieval in hours |
| S3 Intelligent-Tiering | Data with unknown or changing access patterns; S3 moves objects between access tiers automatically |

**Lifecycle rules** can move objects to cheaper classes or delete them after a set time.

### Amazon EC2 purchasing options

| Option | How it works | Good fit |
|---|---|---|
| On-Demand | Pay by the second or hour with no commitment | Short or unpredictable workloads |
| Savings Plans / Reserved Instances | Commit to usage for 1 or 3 years for a discount | Steady, long-running workloads |
| Spot Instances | Use spare capacity at a large discount; AWS can reclaim it | Fault-tolerant jobs such as interruptible training |

An EC2 instance is configured with an operating system image, instance type (CPU, memory, and optionally GPUs or accelerators), storage, network settings and **security groups** (firewall rules). **User data** is a bootstrap script that runs when the instance first starts.

### AWS Lambda

- Runs code in response to events, such as a file upload to S3, without managing servers, and scales automatically.
- You pay for the number of requests and the compute time used.
- Common in AI workflows for small processing steps, such as starting a transcription job when audio lands in S3.

### VPC connectivity

- A **VPC** is a private network. **Public subnets** can reach the internet through an **internet gateway**; **private subnets** cannot be reached from the internet.
- A **NAT gateway** lets resources in a private subnet start outbound connections to the internet without allowing inbound connections.
- **VPC endpoints (AWS PrivateLink)** let a VPC reach AWS services such as Amazon Bedrock or Amazon S3 over the AWS network instead of the public internet.

Related: [Fundamentals of AI and ML](../ai-and-ml/ai-and-ml-introduction.md) · [Study guide](../../study-guide.md)

# Deep Dive: Security, Compliance, and Governance for AI (Domain 5)

Short notes: [07 · Security, compliance and governance](../notes/07-security-compliance-governance.md) · Fuller notes: [Security, compliance and governance](../section/aws-security-services/security-compliance-and-governance.md). Shared AWS fundamentals: [asw_co2 security deep dive](https://github.com/yash9614/asw_co2/blob/main/deep-dives/security-and-iam.md).

## Shared responsibility for AI

AWS secures the infrastructure and managed service platforms. The customer secures its data, access permissions, prompts and outputs handling, application logic, and configuration choices such as encryption and network access. With a managed service such as Amazon Bedrock, AWS operates the model hosting infrastructure; the customer still decides who can invoke models, what data is sent, and how outputs are used.

## Identity and access management for AI

- Use **IAM roles** for applications, SageMaker jobs, and Bedrock features instead of long-term access keys.
- Grant **least privilege**: allow only the actions and resources needed, for example invoking one model or reading one S3 prefix.
- **Identity-based policies** attach to users or roles. **Resource-based policies** attach to resources such as S3 buckets or KMS keys.
- Bedrock features such as Knowledge Bases and model customization assume a **service role** that grants access to data sources and storage.
- SageMaker jobs and endpoints use an **execution role**.
- For agents, **Amazon Bedrock AgentCore Identity** manages identities and credentials for agents accessing AWS resources and third-party services, and policy controls in AgentCore govern what agents may do.

## Encryption

| Need | Approach |
|------|----------|
| Encrypt data at rest in S3, and artifacts from SageMaker or Bedrock customization | AWS KMS keys; choose customer managed keys when you need control over key policies, rotation settings, and auditing |
| Encrypt data in transit | TLS/HTTPS for API calls |
| Control who can use a key | KMS key policies and IAM policies |
| Store API keys or database credentials used by an AI app | AWS Secrets Manager |

A role that uses a customer managed KMS key needs permission to use that key, in addition to permission to call the AI service.

## Network isolation

- **VPC interface endpoints (AWS PrivateLink)** let resources in a VPC call services such as Amazon Bedrock, SageMaker AI, and Amazon S3 without sending traffic over the public internet.
- Endpoint policies and security groups restrict which traffic can use the endpoint.
- Private connectivity does not replace IAM permissions or encryption.

## Data protection and privacy

| Concern | Service or practice |
|---------|---------------------|
| Discover and classify PII in S3 | Amazon Macie |
| Mask or block PII in generative AI prompts and responses | Bedrock Guardrails sensitive information filters |
| Remove or pseudonymize PII before training | Privacy-enhancing techniques during data preparation |
| Prevent data leakage through prompts | Input validation, least-privilege retrieval, output filtering |
| Keep data in a specific country or Region | Choose the Region where data is stored and processed; review cross-Region inference settings |

Secure data engineering also includes checking data quality, controlling access to datasets, and protecting data integrity.

## Auditing and monitoring

| Question | Service |
|----------|---------|
| Who invoked a Bedrock model, created a SageMaker endpoint, or changed a policy? | AWS CloudTrail, which records API activity |
| What prompts and responses did users send to Bedrock? | Bedrock **model invocation logging**, delivered to CloudWatch Logs or S3 (not enabled by default) |
| Are resource configurations compliant, and how did they change? | AWS Config |
| Are endpoints healthy, and how many requests were throttled? | Amazon CloudWatch metrics and logs |
| Are there software vulnerabilities in workloads? | Amazon Inspector |

CloudTrail records management events by default in event history. For Amazon Bedrock, common runtime calls such as InvokeModel and Converse are logged as management events, while some operations, such as agent invocations and Knowledge Base retrieval, are data events that must be enabled in a trail. CloudTrail records who made a call, not the prompt or response text. Invocation logging is separate: it captures prompt and response content.

## Compliance and governance

- **AWS Artifact**: download AWS compliance reports and agreements.
- **AWS Trusted Advisor**: best-practice checks.
- **AWS Audit Manager**: automated evidence collection for audits. AWS documentation says it is no longer open to new customers; it is not in the AIF-C01 in-scope list.
- **Data lineage**: records where data came from and how it was transformed. **SageMaker ML Lineage Tracking** records datasets, jobs, pipelines, models, and endpoints so workflows can be reproduced and audited.
- **Data cataloging**: a data catalog such as AWS Glue Data Catalog organizes metadata about datasets.
- **Model governance**: Model Registry versions models; Model Cards document them; Model Dashboard gives an overview.

### Data governance strategies

- **Lifecycle**: define how data is collected, used, retained, and deleted.
- **Retention**: keep data only as long as required.
- **Residency**: store and process data in approved locations.
- **Logging and monitoring**: record access and changes.
- **Observation**: watch data quality and drift over time.

### Governance processes and frameworks

- Written policies, regular review cadence, and defined review strategies.
- Team training on responsible and secure AI use.
- Transparency standards for documenting models and data.
- **Generative AI Security Scoping Matrix**: classifies generative AI use cases by who controls the model and application, from using a third-party application to training your own model, which helps scope security responsibilities.

## Guardrails as a security control

Bedrock Guardrails can filter harmful content, block denied topics, block words, mask sensitive information, check contextual grounding, and apply Automated Reasoning checks. Guardrails help reduce prompt attacks and unsafe outputs, but they are one layer alongside IAM, encryption, and logging.

## Decision table: which security or governance service?

| Requirement | Answer |
|-------------|--------|
| Give an application permission to call Bedrock without storing keys | IAM role |
| Keep Bedrock traffic off the public internet | VPC interface endpoint (PrivateLink) |
| Find personal data in training files stored in S3 | Amazon Macie |
| Record who called which AWS API | AWS CloudTrail |
| Store the text of prompts and responses | Bedrock model invocation logging |
| Check continuously whether resources comply with rules | AWS Config |
| Download AWS compliance reports | AWS Artifact |
| Trace which dataset and training job produced a model | SageMaker ML Lineage Tracking |
| Document a model's intended use for auditors | SageMaker Model Cards |
| Block sensitive information in model responses | Bedrock Guardrails |

**Official sources**: [Bedrock security](https://docs.aws.amazon.com/bedrock/latest/userguide/security.html) · [ML Lineage Tracking](https://docs.aws.amazon.com/sagemaker/latest/dg/lineage-tracking.html) · [AWS Audit Manager](https://docs.aws.amazon.com/audit-manager/latest/userguide/what-is.html) · [AIF-C01 exam guide](https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/ai-practitioner-01.html)

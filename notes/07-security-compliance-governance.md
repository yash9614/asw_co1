# 07 · Security, Compliance and Governance (Domain 5, 14%)

Task statements: 5.1 securing AI systems and 5.2 governance and compliance. Sources: PDF 2 (Role Manager, Model Dashboard, Model Cards), PDF 3 (Fraud Detector security), PDF 4 (Amazon Q access controls and guardrails). The PDFs do not have a dedicated security module, so most of this note is *general AWS knowledge* organised around the exam guide.

## Shared responsibility (*general AWS knowledge*)

AWS secures the cloud infrastructure; customers secure their data, identities, configurations and applications. For managed AI services, AWS manages the underlying infrastructure and service, while customers manage access, data protection and usage.

## Securing AI systems

| Area | AWS capability |
|---|---|
| Identity and access | IAM users, roles and policies; least privilege; SageMaker Role Manager |
| Encryption at rest | AWS KMS |
| Encryption in transit | TLS |
| Private connectivity | VPC endpoints / AWS PrivateLink |
| Network isolation | VPCs, security groups |
| Audit and logging | AWS CloudTrail (API activity), Amazon CloudWatch (logs and metrics) |
| Threat detection | Amazon GuardDuty, Amazon Inspector, AWS Trusted Advisor |
| Data protection | Amazon Macie to discover sensitive data in S3 |
| Configuration compliance | AWS Config |
| Content safety | Amazon Bedrock Guardrails; Amazon Q Business admin controls |

**Security risks specific to generative AI** (*general AWS knowledge*): prompt injection, data leakage through prompts or outputs, jailbreaks, insecure output handling, and exposure of sensitive data in training data. Mitigations: guardrails, input/output filtering, least-privilege access, logging, and avoiding sensitive data in prompts.

## Governance and compliance

| Need | Tool or resource |
|---|---|
| Compliance reports and certifications | AWS Artifact |
| Audit model behaviour and document models | SageMaker Model Cards, Model Dashboard |
| Track data and model lineage | SageMaker ML Lineage Tracking |
| Monitor deployed models | SageMaker Model Monitor |
| Data governance catalog | Amazon DataZone, AWS Glue Data Catalog |
| Regulatory requirements | Understand applicable laws (privacy, sector rules) and map them to controls |
| Generative AI governance | Policies for acceptable use, data retention, and review of outputs |

**Data governance strategies:** data lifecycle management, retention, logging, residency, monitoring and observation (*general AWS knowledge*).

Next: [08 · Exam tips and traps](08-exam-tips-and-traps.md)

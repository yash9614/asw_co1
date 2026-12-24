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

## Iteration 2 · security, compliance and governance in depth (beyond the slides)

### Shared responsibility for AI

```mermaid
flowchart TB
    subgraph Customer["Customer: security IN the cloud"]
        C1[Data classification and protection]
        C2[IAM users, roles, policies]
        C3[Encryption choices and key management]
        C4[Application security and prompt/output controls]
        C5[Network configuration: VPC, endpoints]
    end
    subgraph AWS["AWS: security OF the cloud"]
        A1[Physical data centres]
        A2[Hardware and global infrastructure]
        A3[Managed service infrastructure]
        A4[Underlying model hosting infrastructure]
    end
    Customer --> AWS
```

For managed AI services, AWS operates the infrastructure and the service; customers control access, data, configuration and how outputs are used.

### Security services

| Service | Purpose |
|---|---|
| IAM | Authentication and authorisation; least privilege; roles for services |
| AWS KMS | Create and manage encryption keys; encryption at rest |
| Amazon VPC / AWS PrivateLink | Private connectivity to services without the public internet |
| Amazon Macie | Discover and protect sensitive data such as PII in S3 |
| AWS CloudTrail | Record API calls and account activity for audit |
| Amazon CloudWatch | Metrics, logs, alarms |
| AWS Config | Track resource configurations and compliance over time |
| AWS Audit Manager | Automate evidence collection for audits |
| AWS Artifact | Download compliance reports and agreements |
| Amazon Inspector | Scan workloads for software vulnerabilities |
| Amazon GuardDuty | Threat detection |
| AWS Trusted Advisor | Recommendations on security, cost, performance |

### Generative AI security risks

| Risk | Example | Mitigation |
|---|---|---|
| Prompt injection | User input tells the model to ignore its instructions | Input validation, guardrails, least privilege for tools |
| Jailbreaking | Crafted prompts bypass safety rules | Guardrails, monitoring, testing |
| Data leakage | Sensitive data in prompts, outputs or training data | PII filtering, Macie, encryption, access controls |
| Data poisoning | Malicious training data | Data validation, trusted sources, lineage |
| Insecure output handling | Output used without checks | Validate and sanitise outputs |

### Governance

- **Data lineage:** where data came from and how it changed; SageMaker ML Lineage Tracking records artifacts and steps.
- **Model lineage and versioning:** Model Registry and Model Cards.
- **Data residency:** where data is stored and processed; choose Regions and controls accordingly.
- **Retention and lifecycle:** policies for keeping and deleting data.
- **Regulatory compliance:** map applicable laws and standards to controls; use Artifact, Audit Manager and Config for evidence.
- **Generative AI governance:** acceptable-use policies, review processes, monitoring, and transparency about AI-generated content.

Next: [08 · Exam tips and traps](08-exam-tips-and-traps.md)

# Security, Compliance and Governance for AI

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

## Security, compliance and governance in depth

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

Next: [Exam tips and traps](../../exam-tips-and-traps.md)

## Shared responsibilities, core services and MLOps

### Shared responsibilities

Besides AWS-only and customer-only duties, some controls are **shared**, such as patch management, configuration management, and security awareness and training (as presented in the reference).

### Core AWS services often referenced

| Service | Key point |
|---|---|
| IAM | Users, groups, roles and JSON policies; roles give temporary permissions to services |
| Amazon S3 | Object storage for data, models and logs |
| Amazon EC2 | Virtual servers; security groups act as firewalls |
| AWS Lambda | Serverless functions, useful for rule-based automation |
| VPC | Private network with public and private subnets |

### Security service details

- **Macie:** uses ML to discover and classify sensitive data in S3, such as PII, PHI, credentials and API keys.
- **AWS Config:** records configurations and changes over time, evaluates compliance rules, can aggregate across Regions and accounts.
- **Inspector:** scans EC2, container images in ECR and Lambda for package vulnerabilities (CVE database) and EC2 network reachability.
- **CloudTrail:** records API calls (who, what, when, from where); enabled by default; logs can go to S3 or CloudWatch Logs. Check CloudTrail first to find who deleted a resource.
- **Artifact:** **Reports** (download compliance documents such as ISO, PCI, SOC) and **Agreements** (review and accept agreements such as a BAA for HIPAA).
- **Audit Manager:** automates evidence collection with prebuilt frameworks such as GDPR, HIPAA, PCI DSS, SOC 2 and CIS.
- **Trusted Advisor:** recommendations for cost, performance, security, fault tolerance, service limits and operational excellence.
- **VPC endpoints / PrivateLink:** private access to AWS services such as Bedrock; **S3 gateway endpoints** give private access to S3.

### Secure data engineering

- **Data quality:** completeness, accuracy, timeliness, consistency; profiling and monitoring.
- **Privacy-enhancing techniques:** masking, obfuscation, encryption, tokenization.
- **Access control:** role-based and fine-grained permissions, SSO, MFA, logging access, periodic reviews.
- **Integrity:** backups and disaster recovery, lineage and audit trails.

### Compliance

- **Regulated workloads:** industries such as financial services, healthcare and aerospace with strict audit, archival or security requirements.
- **AI compliance challenges:** complexity and opacity of models, dynamism as models are retrained, emergent capabilities, algorithmic and human bias, privacy violations, misinformation, and algorithm accountability.
- **Standards and regulations:** examples include NIST, ISO, SOC, HIPAA, GDPR and PCI DSS; AI-specific rules include the EU AI Act.
- **Model Cards:** standardised documentation of intended use, risk, training data sources, licences and known biases; helpful for audits.

### Governance strategies

- Governance board or committee with legal, compliance, privacy and AI experts; defined roles and escalation paths; policies across the AI lifecycle.
- **Review cadence:** regular technical and non-technical reviews.
- **Transparency standards**, team training, data governance roles (owners, stewards, custodians), data-sharing agreements.
- **Data management concepts:** lifecycle, logging, residency, monitoring, retention.
- **Data lineage:** source citation (including licences), documenting origin and preprocessing, data cataloguing.

### MLOps

MLOps extends DevOps to ML: version control of data, code and models; automation; continuous integration, delivery, retraining and monitoring.

Related: [GenAI challenges and risks](../ai-challenges-and-responsibilities/genai-challenges.md) · [Exam format and cloud basics](../cloud-computing/cloud-computing.md)

## Exam guide 1.2 additions

- Agent security (Amazon Bedrock AgentCore Identity, Policy in AgentCore), source citation, output filtering and validation, audit trails for AI interactions, hallucination detection and grounding (RAG grounding, output validation, confidence scoring), and the **Generative AI Security Scoping Matrix** are covered in [Responsible AI and governance guide topics](../ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#domain-5--security).
- **Scope note:** Amazon GuardDuty is mentioned above as a threat detection service, but it is on the **out-of-scope** list of exam guide 1.2. Amazon MSK (mentioned in [AI and ML introduction](../ai-and-ml/ai-and-ml-introduction.md#ml-development-lifecycle)) is also out of scope. Treat both as background.

## Exam-style points from practice sets

- **KMS permissions for Bedrock:** if Bedrock reads data encrypted with a customer managed KMS key (for example S3 data for a knowledge base or fine-tuning), the IAM role Bedrock uses needs permission to use that key, such as `kms:Decrypt`. Making buckets public or changing prompts does not fix key permissions ([Encryption of knowledge base resources](https://docs.aws.amazon.com/bedrock/latest/userguide/encryption-kb.html)).
- **AWS PrivateLink:** use interface VPC endpoints so workloads in a private VPC reach Amazon Bedrock without internet access. NAT and internet gateways route to the internet; Site-to-Site VPN connects on-premises networks.
- **AWS CloudTrail** records API calls, including denied calls to Bedrock, so it helps find unauthorised access attempts. **IAM** controls who can call Bedrock.
- **AWS Artifact notifications:** subscribe to email notifications when new reports or agreements, or new versions, become available ([AWS Artifact notifications](https://aws.amazon.com/about-aws/whats-new/2023/08/aws-artifact-email-notifications/)).
- **AWS KMS** protects data privacy through encryption; CloudTrail, Shield and WAF cover logging, DDoS protection and web filtering.
- **Amazon Bedrock Guardrails vs IAM:** Guardrails check inputs and outputs for safety policies, filter harmful content and block denied topics; IAM manages identities, roles and permissions.

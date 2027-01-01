# 07 · Security, Compliance, and Governance (Domain 5, 14%)

## Securing AI Workloads

| Concern | Approach / Service |
|---------|---------------------|
| Access control | IAM roles (least privilege), Identity Center |
| Encryption | KMS (customer-managed keys preferred for sensitive data), S3 SSE, in-transit TLS |
| Network isolation | VPC endpoints (PrivateLink) for Bedrock, SageMaker, S3 |
| Audit logging | CloudTrail (API calls), Config (configuration changes) |
| Sensitive data discovery | Macie (PII in S3) |
| Compliance reports | AWS Artifact |
| AI-specific safety | Bedrock Guardrails |
| Model documentation | Model Cards, AI Service Cards |

## High-Yield Items

- **PrivateLink / VPC endpoints**: Keep traffic to Bedrock, SageMaker, and S3 inside the AWS network (no public internet).
- **CloudTrail + S3 Intelligent-Tiering**: Common pattern for storing and cost-optimizing Bedrock or SageMaker API logs.
- **Customer-managed KMS keys**: Required when the organization must control key rotation and access for AI data.
- **ISO/IEC 42001**: Emerging AI management system standard (governance frameworks).
- **Automated Reasoning checks** (Bedrock Guardrails): Logical consistency verification for high-stakes reasoning tasks.
- **Bedrock Data Automation**: Multi-modal document processing (forms, tables, images) with structured output.

## Governance Tools

- SageMaker Model Registry + Model Cards for versioning and documentation.
- SageMaker Model Dashboard for centralized view of models, monitor, and lineage.
- Config rules for continuous compliance checks.

## Exam Tips

- Least privilege + roles over long-term keys.
- PrivateLink when the question mentions keeping data private or avoiding public internet.
- Guardrails for generative AI safety; Clarify/Model Monitor for traditional ML bias and drift.
- AI Service Cards vs Model Cards distinction (see Domain 4 notes).

See `comparisons.md` for related tables.

## Go deeper

- [Security and governance deep dive](../deep-dives/security-governance.md): IAM for AI services, KMS, PrivateLink, Macie, CloudTrail and Bedrock invocation logging, Config, Artifact, lineage, and a decision table.
- [Domain 5 scenario questions](../practice-questions-scenarios.md#domain-5--security-compliance-and-governance)

**Availability note (January 2027):** AWS Audit Manager is no longer open to new customers and is not in the AIF-C01 in-scope list. CloudTrail, Config, Artifact, Macie, KMS, and IAM remain the main governance and security services named in the guide.

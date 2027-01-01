# AIF-C01 Study Roadmap and Readiness Checklist

A learner-facing plan that complements the existing [study guide](study-guide.md), which maps every exam guide objective to the notes, and [study plan, labs and logistics](study-plan-labs-and-logistics.md).

Checked against the official [AIF-C01 exam guide](https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/ai-practitioner-01.html) on January 1, 2027. The guide's latest revision is version 1.2, published October 29, 2026.

## Exam at a glance

- **Exam**: AWS Certified AI Practitioner (AIF-C01), foundational level.
- **Format**: 65 questions (50 scored and 15 unscored), 90 minutes, multiple choice and multiple response.
- **Passing score**: 700 out of 1,000. Scoring is compensatory across domains.

| Domain | Weight | Main notes | Deep dives |
|--------|--------|------------|------------|
| 1 · Fundamentals of AI and ML | 20% | [AI and ML introduction](section/ai-and-ml/ai-and-ml-introduction.md), [Amazon SageMaker](section/sagemaker/aws-sagemaker.md) | [SageMaker inference](deep-dives/sagemaker-inference.md) |
| 2 · Fundamentals of Generative AI | 24% | [GenAI introduction](section/gen-ai/genai-introduction.md), [Amazon Bedrock](section/gen-ai/amazon-bedrock.md) | [Bedrock](deep-dives/bedrock.md) |
| 3 · Applications of Foundation Models | 28% | [Foundation model applications](section/gen-ai/foundation-model-applications-and-prompt-engineering.md) | [Prompt engineering](deep-dives/prompt-engineering.md), [Bedrock](deep-dives/bedrock.md) |
| 4 · Guidelines for Responsible AI | 14% | [Responsible AI](notes/06-responsible-ai.md) | [Responsible AI](deep-dives/responsible-ai.md) |
| 5 · Security, Compliance, and Governance | 14% | [Security, compliance and governance](notes/07-security-compliance-governance.md) | [Security and governance](deep-dives/security-governance.md) |

Domains 2 and 3 together are 52% of the exam. Review the [keyword map and traps](exam-tips-and-traps.md) throughout.

## Three-week study plan

About 7–9 hours per week. For a faster schedule, use the [two-week fast track](study-plan-labs-and-logistics.md#fast-track-plan-2-weeks).

| Week | Focus | Read | Practice and labs | Done when |
|------|-------|------|-------------------|-----------|
| 1 | Domains 1 and 2 | AI/ML fundamentals, SageMaker, managed AI services, GenAI fundamentals, Bedrock | Domain 1 and 2 questions in the [practice tests](practice-exam/tests.md); [labs](hands-on-labs.md) 1 and 4 | You can explain learning types, metrics, tokens, embeddings, and Bedrock pricing options |
| 2 | Domain 3, then Domain 4 | Foundation model applications, vector stores, agents, responsible AI deep dive | Domain 3 and 4 questions; new [scenario questions](practice-questions-scenarios.md); labs 2 and 5 | You can choose between prompting, RAG, fine-tuning, and continued pre-training, and name the tool for bias or explainability |
| 3 | Domain 5 and review | Security and governance deep dive, keyword map, cheat sheet | Domain 5 questions; [mock exam 1](practice-exam/mock-exam-1.md) and [mock exam 2](practice-exam/mock-exam-2.md) under timed conditions; lab 3 | You can match each security or governance requirement to a service and explain missed mock questions |

## Mind maps of services by domain

### Domain 1: Fundamentals of AI and ML

```mermaid
mindmap
  root((Domain 1<br/>AI and ML))
    Concepts
      AI ML deep learning
      Supervised unsupervised reinforcement
      Training and inference
      Bias variance overfitting
    Metrics
      Accuracy precision recall F1
      RMSE MAE
      Business metrics
    SageMaker AI
      Data Wrangler
      Feature Store
      JumpStart
      Training and tuning
      Inference options
      Pipelines
    Managed AI services
      Comprehend
      Transcribe
      Polly
      Translate
      Textract
      Rekognition
      Personalize
```

### Domain 2: Fundamentals of Generative AI

```mermaid
mindmap
  root((Domain 2<br/>Generative AI))
    Concepts
      Tokens and chunking
      Embeddings and vectors
      Transformers
      Diffusion models
      Multimodal models
    Amazon Bedrock
      Model catalog
      Playgrounds
      Pricing on-demand batch provisioned
    Vector stores
      OpenSearch
      Aurora PostgreSQL
      Neptune
      S3 Vectors
    Agents
      Bedrock AgentCore
      Strands Agents
      MCP
    Assistants and tools
      Amazon Quick
      Kiro
```

### Domain 3: Applications of Foundation Models

```mermaid
mindmap
  root((Domain 3<br/>FM applications))
    Prompt engineering
      Zero-shot and few-shot
      Chain-of-thought
      Templates
      Temperature and top-p
      Prompt Management
    RAG
      Bedrock Knowledge Bases
      Chunking and embeddings
    Customization
      Fine-tuning
      Continued pre-training
      Distillation
    Evaluation
      Bedrock Evaluations
      ROUGE BLEU BERTScore
      Human evaluation
      LLM-as-a-judge
```

### Domain 4: Guidelines for Responsible AI

```mermaid
mindmap
  root((Domain 4<br/>Responsible AI))
    Features
      Fairness
      Inclusivity
      Robustness
      Safety
      Veracity
    Bias and explainability
      SageMaker Clarify
      SHAP
      Partial dependence plots
    Transparency
      Model Cards
      AI Service Cards
      Data cards
    Monitoring
      Model Monitor
      Bedrock Evaluations
    Safety controls
      Bedrock Guardrails
    Human review
      A2I concept
```

### Domain 5: Security, Compliance, and Governance

```mermaid
mindmap
  root((Domain 5<br/>Security and governance))
    Access
      IAM roles
      Least privilege
      AgentCore Identity
    Protection
      AWS KMS
      PrivateLink
      Macie
      Secrets Manager
    Auditing
      CloudTrail
      Bedrock invocation logging
      CloudWatch
    Compliance
      AWS Config
      AWS Artifact
      Amazon Inspector
      Trusted Advisor
    Governance
      ML Lineage Tracking
      Model Registry
      Data residency
      Scoping Matrix
```

## Readiness checklist

**Domain 1**
- [ ] Define AI, ML, deep learning, and generative AI, and distinguish supervised, unsupervised, and reinforcement learning.
- [ ] Choose accuracy, precision, recall, F1, or regression metrics for a scenario.
- [ ] Match SageMaker AI features to lifecycle stages.
- [ ] Choose a SageMaker inference option from latency, payload, and traffic clues.

**Domain 2**
- [ ] Explain tokens, embeddings, context windows, and transformer models.
- [ ] Describe advantages and limitations of generative AI, including hallucinations and nondeterminism.
- [ ] Compare Bedrock on-demand, batch, and Provisioned Throughput pricing.

**Domain 3**
- [ ] Choose between zero-shot, few-shot, and chain-of-thought prompting.
- [ ] Explain how temperature, top-p, and top-k affect output.
- [ ] Explain RAG and Knowledge Bases, including vector stores.
- [ ] Choose between prompt engineering, RAG, fine-tuning, continued pre-training, and distillation.
- [ ] Identify prompt injection and jailbreaking risks and mitigations.
- [ ] Choose evaluation methods and metrics for foundation models.

**Domain 4**
- [ ] Describe fairness, inclusivity, robustness, safety, and veracity.
- [ ] Explain Clarify bias detection and explainability, and Model Monitor drift types.
- [ ] Distinguish Model Cards, AI Service Cards, and data cards.
- [ ] Describe Guardrails policies.

**Domain 5**
- [ ] Apply least privilege with IAM roles for AI services.
- [ ] Choose KMS, PrivateLink, Macie, CloudTrail, Config, and Artifact for a requirement.
- [ ] Explain data lineage, data residency, and governance processes.

**Overall**
- [ ] Complete at least one timed mock exam and review every missed question.
- [ ] Review the [naming and changes table](#naming-and-changes-as-of-early-2027).

## Naming and changes as of early 2027

| Topic | Current state (checked January 1, 2027) | Older material may say |
|-------|------------------------------------------|------------------------|
| Exam guide | Version 1.2 (October 29, 2026); weights 20%, 24%, 28%, 14%, 14% | Earlier guide versions |
| Machine learning platform | Amazon SageMaker AI | Amazon SageMaker |
| Business assistant and BI | Amazon Quick is in the in-scope list; AWS renamed Amazon Quick to AWS Quick in November 2026 | Amazon Q Business, Amazon QuickSight, Amazon Q in QuickSight |
| Amazon Q Business | No longer open to new customers; AWS recommends Amazon Quick | Q Business as the assistant for company data |
| Agents | Amazon Bedrock AgentCore is in scope; Bedrock Agents is now Agents Classic and closed to new customers from July 30, 2026 | Bedrock Agents |
| Clarify, Model Monitor, Ground Truth, A2I | No longer open to new customers; not in the in-scope list | Current features for new projects |
| AWS Audit Manager | No longer open to new customers; not in the in-scope list | Audit evidence collection tool |
| Amazon Kendra | No longer open to new customers; AWS recommends Bedrock Knowledge Bases | Enterprise search |
| AWS Data Exchange | Still in the in-scope list, but AWS announced it is entering sunset, with access closing February 28, 2028 | Fully available |
| Free Tier | New customers receive up to 200 USD in credits; the Free plan lasts up to 6 months | 12-month Free Tier only |
| AWS Support | Basic, Business Support+, Enterprise Support, Unified Operations; Developer, Business, and Enterprise On-Ramp discontinued January 1, 2027 except GovCloud (US) | Developer, Business, Enterprise On-Ramp |

Services removed from the guide's out-of-scope list in version 1.2 include Amazon Elastic Transcoder and AWS Elemental MediaStore. Removal from the out-of-scope list does not add a service to the in-scope list.

See also the existing [service availability table](cheat-sheet.md#service-availability).

## Companion repositories

- [asw_co2](https://github.com/yash9614/asw_co2): AWS Cloud Practitioner fundamentals such as IAM, S3, KMS, and the shared responsibility model.
- [ml-core-notes](https://github.com/yash9614/ml-core-notes): classical machine learning fundamentals such as metrics, overfitting, and model evaluation.

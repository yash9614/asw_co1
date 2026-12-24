# Responsible AI, Security and Governance: Exam Guide Topics

Fills items from the official AIF-C01 exam guide version 1.2 (October 29, 2026) for Domain 4 (responsible AI) and Domain 5 (security, compliance and governance) that were thin or missing in the responsible AI, security and GenAI challenges pages. Summarised in our own words from the guide and AWS sources. See [Study guide](../../study-guide.md).

## Domain 4 · Guidelines for Responsible AI

### Features of responsible AI

| Feature | Meaning |
|---|---|
| Fairness | Not producing unjust outcomes for people or groups |
| Bias (absence of harmful bias) | Avoiding systematic errors that disadvantage groups |
| Inclusivity | Systems work for people with different backgrounds, languages, abilities and needs |
| Robustness | Reliable performance when inputs, conditions or users change |
| Safety | Avoiding harmful outputs or actions |
| Veracity | Outputs are truthful and accurate |

**Tools to identify responsible AI features:** Amazon Bedrock Guardrails (content filters, denied topics, sensitive information filters, contextual grounding checks) and evaluation tools such as Amazon Bedrock model evaluation and SageMaker Clarify.

### Responsible model selection: environmental considerations and sustainability

Choosing a model is also an environmental decision. Larger models need more compute and energy for training and inference. Responsible selection considers:

- Using the smallest model that meets the quality requirement.
- Using efficient techniques such as distillation, caching and RAG instead of retraining.
- Using efficient hardware; for example, AWS says Inf2 instances offer up to 50% better performance per watt than comparable EC2 instances ([AWS Inferentia](https://aws.amazon.com/machine-learning/inferentia/)).
- Balancing accuracy against energy, cost and latency.

### Legal risks of working with generative AI

| Risk | Example |
|---|---|
| Intellectual property infringement claims | Outputs reproduce copyrighted text, images or code, or training data was used without rights |
| Biased model outputs | Outputs discriminate against a group, creating legal and reputational exposure |
| Loss of customer trust | Customers lose confidence after wrong, harmful or leaked information |
| End user risk | Users rely on incorrect advice, for example in health, legal or financial decisions |
| Hallucinations | Confident but false statements presented as facts |

Mitigations: use licensed or approved data and models, add guardrails and grounding, show sources, keep humans in the loop for high-stakes use, and document limitations.

### Characteristics of datasets for responsible AI

| Characteristic | Meaning |
|---|---|
| Inclusivity | Data represents the people the system will serve |
| Diversity | Variety of sources, groups, languages and situations |
| Curated data sources | Data selected, reviewed and documented from trusted sources |
| Balanced datasets | Classes or groups are not heavily over- or under-represented |

### Effects of bias and variance

- **Bias and variance (fairness sense):** biased data or models can harm demographic groups and produce inaccurate results for them.
- **Bias and variance (statistical sense):** high variance leads to overfitting; high bias leads to underfitting. See [AI/ML fundamentals](../ai-and-ml/ai-and-ml-introduction.md#model-fit-bias-and-variance).

### Detecting and monitoring bias, trustworthiness and truthfulness

| Method | What it does |
|---|---|
| Analysing label quality | Checks whether labels are correct and consistent; poor labels create biased or wrong models |
| Human audits | People review data, labels and outputs, including edge cases |
| Subgroup analysis | Measures performance and error rates separately for demographic or other subgroups to find disparities |
| SageMaker Clarify | Detects bias in data and models and explains predictions |
| Monitoring in production | Tracks drift in data, bias and output quality over time |

## Domain 4 · Transparency and explainability

### Transparent and explainable vs not

| | Transparent and explainable | Not transparent or explainable |
|---|---|---|
| Model internals | Can be inspected or understood (for example linear models, decision trees) | Black box (for example large neural networks, closed proprietary models) |
| Documentation | Data sources, intended use, limitations and evaluation are documented | Little information about data, training or limits |
| Accountability | Easier to audit and justify decisions | Harder to audit, which is a problem in regulated uses |

### Tools and factors for transparency

- **Amazon SageMaker Model Cards:** document intended use, risk rating, training details, evaluation results and limitations.
- **Amazon Bedrock model evaluation:** evaluates foundation models for quality and responsible AI dimensions.
- **Open source models:** weights, architecture or training details may be inspectable.
- **Data:** knowing and documenting the data used for training and evaluation.
- **Licensing:** model and data licences show what use is allowed and what obligations apply.

### Safety vs transparency trade-off

Revealing too much about a model, its prompts or its safety rules can help attackers bypass protections, while too little transparency reduces trust and auditability. Similarly, simpler interpretable models may be less capable. Measure both interpretability and performance, and choose based on risk.

### Human-centered design for explainable AI

- **User-feedback mechanisms:** let users rate, correct or flag outputs so the system and its operators can improve.
- **AI decision transparency:** tell users when AI is involved, what information it used, and why it produced a result, in language the user understands.

## Domain 5 · Security

### Securing agents: AgentCore Identity and Policy in AgentCore

- **IAM roles, policies and permissions:** least-privilege access for users, applications and agents.
- **Amazon Bedrock AgentCore Identity:** manages identity and credentials for agents so they can access tools and services securely on behalf of users or themselves.
- **Policy in AgentCore:** enforces fine-grained rules on what an agent may do, for example which tools it may call.
- Other items in task 5.1 are covered in [Security, compliance and governance](../aws-security-services/security-compliance-and-governance.md): encryption, Amazon Macie, AWS PrivateLink, the shared responsibility model and Amazon Bedrock Guardrails.

### Source citation and documenting data origins

- **Source citation:** recording where data came from, including licences and usage rights.
- **Data lineage:** tracking how data moved and changed from source to model.
- **Data cataloging:** registering datasets and their metadata so they can be found and governed (for example AWS Glue Data Catalog).
- **Amazon SageMaker Model Cards:** record training data sources and model details.

### Security and privacy considerations

Application security, threat detection, vulnerability management, infrastructure protection, prompt injection, encryption at rest and in transit, data leakage prevention, **output filtering and validation**, **audit trail and logging requirements for AI interactions** (for example Bedrock model invocation logging and CloudTrail), and toxicity. See [Security, compliance and governance](../aws-security-services/security-compliance-and-governance.md#generative-ai-security-risks) and [GenAI challenges and risks](genai-challenges.md).

### Hallucination detection and grounding

| Method | How it helps |
|---|---|
| RAG grounding | Supplies trusted source documents so answers are based on retrieved facts, and can cite them |
| Contextual grounding checks (Guardrails) | Check whether a response is grounded in the source and relevant to the query |
| Output validation | Check outputs against rules, schemas, reference data or another model before use |
| Confidence scoring | Estimate how reliable an answer or retrieved passage is; send low-confidence answers for human review or fallback |
| Source citation | Lets users verify claims |

## Domain 5 · Governance

### Generative AI Security Scoping Matrix

The **Generative AI Security Scoping Matrix** is an AWS framework that classifies generative AI use by how much of the solution the organisation owns, from least ownership (buying) to greatest ownership (building). Security responsibilities grow as ownership grows ([Generative AI Security Scoping Matrix](https://aws.amazon.com/ai/generative-ai/security/scoping-matrix/)).

| Scope | Name | Organisation's role |
|---|---|---|
| 1 | Consumer app | Uses a public third-party generative AI service; cannot see or modify the model or training data |
| 2 | Enterprise app | Uses a third-party enterprise application with embedded generative AI features, under a business relationship |
| 3 | Pre-trained models | Builds its own application on an existing third-party foundation model through an API (for example Amazon Bedrock) |
| 4 | Fine-tuned models | Fine-tunes an existing foundation model with its own business data |
| 5 | Self-trained models | Builds and trains a model from scratch with data it owns or acquires |

```mermaid
flowchart LR
    S1[Scope 1: Consumer app] --> S2[Scope 2: Enterprise app] --> S3[Scope 3: Pre-trained models] --> S4[Scope 4: Fine-tuned models] --> S5[Scope 5: Self-trained models]
```

Buying: Scopes 1–2. Building: Scopes 3–5. More ownership means more control and more security responsibility.

### Governance processes

Policies, review cadence, review strategies, governance frameworks (such as the Scoping Matrix), transparency standards and team training requirements. Other governance tools listed in task 5.2 (AWS Config, Amazon Inspector, AWS Artifact, AWS CloudTrail, AWS Trusted Advisor) are covered in [Security, compliance and governance](../aws-security-services/security-compliance-and-governance.md#security-services).

## In-scope and out-of-scope services

The guide's service lists are in [Study guide](../../study-guide.md#in-scope-aws-services). Notes for older material:

- **Amazon GuardDuty** and **Amazon MSK** appear in earlier notes but are on the guide's **out-of-scope** list. Know them as background only.
- **Amazon Q Business** is no longer open to new customers; Amazon Quick is the in-scope assistant named in guide 1.2.
- **Amazon Forecast** is no longer available to new customers ([Amazon Forecast](https://docs.aws.amazon.com/forecast/latest/dg/what-is-forecast.html)).

## Sustainability and governance points from practice sets

- **Pillars of sustainability:** sustainability is commonly described through three pillars: social, economic and environmental.
- **Efficient training hardware:** AWS Trainium (Amazon EC2 Trn instances) is designed for energy-efficient deep learning training; pairing efficient hardware with the smallest model that meets the quality requirement lowers environmental impact.

## Data cards, legal risk and Audit Manager

### Data cards vs model cards

- **Data cards** (also called dataset cards or dataset documentation) describe a **dataset**: where the data came from, how it was collected and annotated, what it is intended to be used for, and known limitations or factors that affect model performance. They help people judge whether a dataset is suitable and responsible to use.
- **SageMaker Model Cards** describe a **trained model**: intended use, risk rating, training details, evaluation results and limitations.
- Rule of thumb: data card = about the data; model card = about the model; **AWS AI Service Cards** = about an AWS AI service such as Rekognition.
- Background: the term "data cards" comes from a dataset documentation framework for transparency ([The Data Cards Playbook](https://research.google/blog/the-data-cards-playbook-a-toolkit-for-transparency-in-dataset-documentation/)). Exam guide 1.2 does not use the term, but it does list documenting data origins, data lineage and model cards.

### Legal and copyright risk in more depth

- **Training data rights:** using text, images, audio or code without a licence or permission can create intellectual property risk. Check licences and terms of use, and record them through source citation and data lineage.
- **Output similarity:** generated text, images, music or code can closely resemble protected works, which can lead to copyright or other IP infringement claims.
- **Voice and likeness:** imitating a real person's voice or appearance without consent raises legal and ethical issues.
- **Knock-on risks:** IP problems can lead to loss of customer trust, legal costs and harm to end users who publish infringing output.
- **Reducing risk:** use licensed or approved data and models, check model and data licences (including open-source licences), filter or review outputs, keep humans in the loop before publishing, and document data sources. Amazon Q Developer can show the source and licence of code suggestions that resemble open-source code.

### Audit Manager recap

- **AWS Audit Manager** automates the collection of evidence for audits and maps it to frameworks such as SOC 2, PCI DSS, HIPAA and GDPR.
- Compare: **AWS Artifact** = download AWS compliance reports and agreements; **AWS Config** = check resource configurations against rules; **AWS CloudTrail** = record API calls.

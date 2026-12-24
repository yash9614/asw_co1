# 06 · Responsible AI (Domain 4, 14%)

Task statements: 4.1 developing responsible AI systems and 4.2 transparent and explainable models. Sources: PDF 1 (bias types), PDF 2 (SageMaker Clarify, Model Cards, Ground Truth). The PDFs do not have a dedicated responsible AI module, so parts marked *General AWS knowledge* fill gaps.

## Dimensions of responsible AI (*General AWS knowledge*)

| Dimension | Meaning |
|---|---|
| Fairness | Avoiding unjust outcomes for groups |
| Explainability | Understanding how and why a model makes predictions |
| Transparency | Sharing information about data, models and limitations |
| Robustness | Performing reliably under varying conditions |
| Privacy and security | Protecting data used by AI systems |
| Governance | Policies and processes for responsible use |
| Safety | Preventing harmful outputs |
| Controllability | Ability to monitor and steer system behaviour |
| Veracity and robustness | Outputs are truthful and consistent |

## Bias and fairness

Bias types and examples are in [01 · AI/ML fundamentals](01-ai-ml-fundamentals.md#bias-types-fairness).

- Use diverse, representative datasets.
- Detect bias before training (data) and after training (model) with **SageMaker Clarify**.
- Monitor bias drift in production with **SageMaker Model Monitor**.
- Include humans in review with **SageMaker Ground Truth** or **Amazon A2I** (⚠️ A2I is no longer open to new customers).

## Transparency and explainability

| Tool | Contribution |
|---|---|
| SageMaker Clarify | Feature attributions with SHAP values; global and local explanations |
| SageMaker Model Cards | Intended use, risk rating, training data, evaluation results, limitations |
| Amazon Bedrock model cards (*general AWS knowledge*) | Information about foundation models in Bedrock |
| AWS AI Service Cards (*general AWS knowledge*) | Intended use cases, limitations and responsible AI design for AWS AI services |

**Interpretability vs explainability:** interpretable models (linear regression, decision trees) can be understood directly; complex models (deep neural networks) need post-hoc explanations such as feature attributions.

**Trade-off:** more complex models often perform better but are harder to explain. Choose based on the need for accuracy vs explanation, especially in regulated domains.

## Human-centred design

- Keep humans in the loop for high-stakes or low-confidence decisions (A2I).
- Collect user feedback and monitor outcomes across groups.

## Iteration 2 · responsible AI in depth (beyond the slides)

### Fairness and bias

- **Bias** can enter through data collection, labelling, sampling, algorithm design or deployment context.
- **Fairness** means outcomes do not unjustly disadvantage groups. There are several fairness definitions, and they can conflict; choose one appropriate to the use case.
- Measure bias before training (data) and after training (predictions), and monitor it in production.

| Stage | Tool |
|---|---|
| Data labelling with humans | SageMaker Ground Truth |
| Bias detection and explainability | SageMaker Clarify |
| Bias drift monitoring | SageMaker Model Monitor (bias drift) |
| Human review of predictions | Amazon A2I |
| Documentation | SageMaker Model Cards, AWS AI Service Cards |

### Explainability and transparency

- **Global explanations:** which features matter overall.
- **Local explanations:** why a specific prediction was made.
- **SHAP values:** attribute a prediction to input features.
- **Partial dependence plots:** show how a feature's value affects predictions.
- Transparent systems document intended use, limitations, data sources and evaluation results.

### Hallucinations and toxicity

- **Hallucination:** confident but false or fabricated output. Mitigations: RAG with trusted sources, lower temperature for factual tasks, asking for citations, guardrails with contextual grounding checks, human review.
- **Toxicity:** harmful, offensive or unsafe output. Mitigations: content filters, Bedrock Guardrails, evaluation for toxicity, human review.

### AWS AI Service Cards

Documents that describe the intended use cases, limitations, responsible AI design choices and best practices for specific AWS AI services. They support transparency for customers evaluating a service.

### Responsible AI lifecycle

```mermaid
flowchart LR
    A[Define use case and risks] --> B[Collect representative data]
    B --> C[Check data bias - Clarify]
    C --> D[Train and evaluate]
    D --> E[Check model bias and explainability]
    E --> F[Document - Model Cards]
    F --> G[Deploy with human review where needed]
    G --> H[Monitor bias drift and feedback]
    H --> B
```

Next: [07 · Security, compliance and governance](07-security-compliance-governance.md)

## Iteration 3 · additions from the kananinirav study notes

### Responsible AI across the lifecycle

Responsible AI applies at design, development, deployment, and monitoring and evaluation. Related ideas: **security** protects confidentiality, integrity and availability of training data, model artifacts, inference results and infrastructure; **governance** defines how AI is managed, controlled and audited; **compliance** ensures adherence to laws and standards, especially in healthcare, finance and the public sector.

### AWS services for responsible AI

| Service | Responsible AI role |
|---|---|
| Amazon Bedrock model evaluation | Automatic and human evaluation of quality, bias and safety |
| Guardrails for Amazon Bedrock | Filter harmful content, redact PII, block topics |
| SageMaker Clarify | Bias detection, explainability, and evaluation of foundation models |
| SageMaker Data Wrangler | Data preparation, balancing datasets |
| SageMaker Model Monitor | Drift and quality monitoring |
| Amazon A2I | Human review of predictions |
| SageMaker governance tools | Role Manager, Model Cards, Model Dashboard |

### Interpretability vs explainability

- **Interpretability:** how easily a person can understand the model's decision process directly. Highly interpretable models (such as decision trees with clear rule-based splits) tend to be simpler.
- **Explainability:** insight into model behaviour without fully exposing internal logic, using model-agnostic methods such as partial dependence plots, SHAP and surrogate models.
- **Trade-off:** simpler, interpretable models may be less accurate; complex models may perform better but need explanation methods.
- **Partial dependence plots** show how one feature affects predictions while other features are held constant; useful for black-box models.

### Human-centered design for explainable AI

- **Amplified decision-making:** clarity and simplicity, especially under pressure; support reflection and accountability.
- **Unbiased decision-making:** processes that identify and mitigate bias.
- **Human and AI learning:** learning from experts, personalisation, accessible user-centered design.

## Iteration 4 · additions from exam guide 1.2

Guide 1.2 adds inclusivity, sustainability, legal risks, dataset characteristics, label quality, human audits, subgroup analysis, and human-centered design points (user feedback, AI decision transparency). These are covered in [16 · Responsible AI, security and governance additions](16-responsible-ai-security-governance-additions.md#domain-4--guidelines-for-responsible-ai).

## Iteration 6 (from the practice sets)

- **Partial dependence plots (PDPs)** show how one feature affects predictions while other features are held constant; they suit reports for non-technical stakeholders. Training code and sample data do not explain model behaviour.
- **Bias in generated images:** if training data over-represents one group, diversify or augment data for under-represented groups and evaluate outputs per demographic group (subgroup analysis).
- **Responsible LLM adoption:** include fairness metrics in evaluation and adjust training data to mitigate bias.
- **RAG and responsible AI:** grounding answers in a verified knowledge base supports accuracy and truthfulness and can reduce hallucinations.

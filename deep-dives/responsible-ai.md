# Deep Dive: Responsible AI (Domain 4)

Short notes: [06 · Responsible AI](../notes/06-responsible-ai.md) · Fuller notes: [Responsible AI](../section/ai-challenges-and-responsibilities/responsible-ai.md) and [guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md).

## Responsible AI features

| Feature | Question it answers | Example control |
|---------|---------------------|-----------------|
| Fairness | Do outcomes differ unfairly between groups? | Measure bias across demographic groups; rebalance training data |
| Bias | Does the data or model systematically favor some outcomes? | Label-quality analysis, subgroup analysis, human audits |
| Inclusivity | Does the system work for people with different abilities, languages, and backgrounds? | Diverse evaluation sets; accessible interfaces |
| Robustness | Does it keep working with noisy, unusual, or adversarial input? | Stress tests, red teaming, monitoring |
| Safety | Can it cause harm? | Guardrails, human review, restricted use cases |
| Veracity | Are outputs truthful and grounded? | RAG grounding, citations, factuality evaluation |
| Transparency and explainability | Can people understand what the system does and why? | Model documentation, feature attributions, explanations to users |
| Privacy and security | Is data protected? | Encryption, access control, PII detection |

**Bias versus variance**: in model fit, high bias means underfitting and high variance means overfitting. In responsible AI, bias means systematic unfairness. Exam questions use both meanings, so read the context.

## Dataset characteristics

- **Diverse and inclusive**: represents the people the system will serve.
- **Balanced**: classes or groups are not heavily skewed, or the imbalance is known and handled.
- **Curated sources**: data comes from known, permitted, documented sources.
- **Representative**: matches the real population and conditions at inference time.
- **Labeled well**: labels are accurate and consistent. Poor labels create biased or inaccurate models.

## SageMaker Clarify

Clarify analyzes bias and explains predictions for ML models. It can run as part of SageMaker processing jobs or pipelines.

| Capability | When | What it looks at |
|------------|------|------------------|
| Pre-training bias metrics | Before training | The dataset itself, for example whether one group is underrepresented or receives the favorable label less often |
| Post-training bias metrics | After training | Model predictions, for example differences in accuracy or false-positive rates between groups |
| Feature attribution (SHAP) | After training | How much each feature contributed to predictions, globally across the dataset or locally for one prediction |
| Partial dependence plots | After training | How the predicted outcome changes as one feature changes |
| Bias and feature attribution drift | In production, with Model Monitor | Whether bias or feature importance has changed compared with a baseline |

Clarify reports can be generated from SageMaker jobs and viewed in SageMaker Studio.

**Availability note (checked January 1, 2027):** AWS documentation says SageMaker Clarify is no longer open to new customers; existing customers can continue. AWS suggests alternatives such as its open-source monitoring solutions, standardized bias metric calculations, the SHAP library, and Amazon Bedrock Evaluations. Clarify is not named in the AIF-C01 in-scope list, but it is widely taught and appears in older practice questions, so learn what it does.

## Documentation: cards

| Card | Describes | Published by |
|------|-----------|--------------|
| **SageMaker Model Cards** | A specific model's intended uses, risk rating, training details, evaluation results, and considerations. Can be exported to PDF and linked to Model Registry versions | The team that builds or customizes the model |
| **AWS AI Service Cards** | A managed AWS AI service: intended use cases, limitations, responsible AI design choices, and best practices | AWS |
| **Data cards** (SageMaker Canvas data documentation) | A dataset: purpose, sources, collection, and characteristics | The team that owns the dataset |

## Model Monitor basics

Model Monitor watches deployed models and compares production data and predictions with a baseline.

| Monitor type | Detects | Needs ground truth labels? |
|--------------|---------|----------------------------|
| Data quality | Input data distribution changes (data drift) | No |
| Model quality | Drop in accuracy, F1, and similar metrics | Yes, labels must be merged with predictions |
| Bias drift | Change in bias metrics for predictions | Depends on the metric; uses Clarify analysis |
| Feature attribution drift | Change in how much each feature influences predictions | No |

Model Monitor can run continuously on a real-time endpoint or on a schedule for batch transform jobs, and can alert when deviations exceed thresholds. Typical responses are retraining, checking upstream data pipelines, or fixing data quality.

**Availability note:** Model Monitor is also no longer open to new customers. Learn the four monitor types, which are common exam topics.

## Human review

**Amazon Augmented AI (A2I)** sends low-confidence predictions or random samples from services such as Textract and Rekognition, or from custom models, to human reviewers. **SageMaker Ground Truth** supports human labeling of training data. Both are no longer open to new customers, and neither appears in the current in-scope list. If a question asks for human review of uncertain predictions, A2I is the concept being tested.

## Responsible model selection

- Consider environmental impact: choose a smaller model that meets the requirement, reuse existing models, and avoid unnecessary training.
- Check licenses for models and data, especially open-source models.
- Consider legal risks: intellectual property claims, biased outputs, hallucinations that harm users, and loss of customer trust.

## Decision table: which responsible AI tool?

| Requirement | Tool or approach |
|-------------|------------------|
| Find bias in a dataset before training | Clarify pre-training bias analysis |
| Explain which features drove a prediction | Clarify feature attributions (SHAP) |
| Document intended use and evaluation of one model | SageMaker Model Cards |
| Learn limitations of a managed AWS AI service | AWS AI Service Cards |
| Detect drift after deployment | SageMaker Model Monitor |
| Filter harmful content or PII in generative AI responses | Amazon Bedrock Guardrails |
| Evaluate a foundation model for accuracy, robustness, or toxicity | Amazon Bedrock Evaluations |
| Route uncertain predictions to people | Human review (A2I concept) |

**Official sources**: [Clarify availability change](https://docs.aws.amazon.com/sagemaker/latest/dg/clarify-availability-change.html) · [Model Monitor](https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor.html) · [Model Cards](https://docs.aws.amazon.com/sagemaker/latest/dg/model-cards.html) · [A2I](https://docs.aws.amazon.com/sagemaker/latest/dg/a2i-use-augmented-ai-a2i-human-review-loops.html)

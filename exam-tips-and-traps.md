# Exam Tips and Traps

## Domain weights (AIF-C01)

| Domain | Weight |
|---|---|
| 1 Fundamentals of AI and ML | 20% |
| 2 Fundamentals of Generative AI | 24% |
| 3 Applications of Foundation Models | 28% |
| 4 Guidelines for Responsible AI | 14% |
| 5 Security, Compliance, and Governance for AI Solutions | 14% |

Domains 2 and 3 together are 52% of scored content, so prioritise generative AI, Bedrock, prompting and evaluation.

## Keyword → answer map

| If the question says… | Think… |
|---|---|
| Forecasting demand or time series | Amazon Forecast (or DeepAR in SageMaker). ⚠️ Forecast is closed to new customers |
| Recommendations | Amazon Personalize |
| Document search, natural-language enterprise search | Amazon Kendra ⚠️ (closed to new customers; AWS points to Bedrock Knowledge Bases) |
| Extract tables/forms from scanned documents | Amazon Textract |
| Sentiment, entities, key phrases | Amazon Comprehend |
| Speech to text | Amazon Transcribe |
| Text to speech | Amazon Polly |
| Chatbot / conversational interface | Amazon Lex (traditional) or Bedrock/Amazon Q (generative) |
| Translate | Amazon Translate |
| Image/video analysis | Amazon Rekognition |
| Fraud detection, no ML team | Amazon Fraud Detector ⚠️ (closed to new customers since November 7, 2025; alternatives: SageMaker AI, AutoGluon, AWS WAF) |
| Human review of predictions | Amazon A2I / SageMaker Ground Truth. ⚠️ A2I is closed to new customers |
| Bias detection or explainability | SageMaker Clarify |
| Data preparation, visual ETL | SageMaker Data Wrangler |
| Share features across teams | SageMaker Feature Store |
| Monitor drift | SageMaker Model Monitor |
| Employees asking questions over company data | Amazon Q Business |
| Developer coding assistant | Amazon Q Developer |
| Build custom generative AI app with foundation models via API | Amazon Bedrock |
| Answers must use current company documents | RAG / Bedrock Knowledge Bases |
| "Think step by step" | Chain-of-thought prompting |
| Sporadic inference traffic, no servers | SageMaker Serverless Inference |
| Large payload or long processing, near real-time | SageMaker Asynchronous Inference |
| Score millions of records overnight | SageMaker Batch Transform |
| Fixed rules, simple logic | Not ML; use rule-based code or Lambda |

## Common traps

1. **Bias (statistics) vs bias (fairness):** underfitting vs unfair outcomes.
2. **Precision vs recall:** precision is about false positives; recall is about false negatives.
3. **Validation vs test set:** validation tunes hyperparameters; test gives the final unbiased score.
4. **Personalize vs Forecast:** recommendations vs future values.
5. **Textract vs Rekognition:** documents vs scenes/objects/faces.
6. **Kendra vs OpenSearch:** enterprise natural-language search vs log analytics.
7. **Bedrock vs SageMaker:** managed FM API vs full control over building, training and hosting.
8. **RAG vs fine-tuning:** add knowledge without retraining vs change model behaviour.
9. **Temperature:** higher means more random, not more accurate.
10. **Serverless cold starts:** serverless inference is not ideal for strict low-latency workloads.
11. **Least operational overhead:** exam questions often reward the managed, purpose-built service.
12. **Accuracy on imbalanced data:** can be misleading; look at precision, recall, F1 or AUC.

## Last-day checklist

- [ ] Explain AI vs ML vs deep learning vs generative AI.
- [ ] Match each AWS AI service to its use case.
- [ ] Compare SageMaker inference options.
- [ ] List prompt components and prompting techniques.
- [ ] Explain temperature, top-p, top-k.
- [ ] Compare prompting, RAG, fine-tuning and continued pre-training.
- [ ] Name evaluation metrics for classification, regression and generative models.
- [ ] Name responsible AI tools (Clarify, Model Cards, A2I).
- [ ] Name security and compliance services (IAM, KMS, CloudTrail, Macie, Artifact, Guardrails).

Practice: [practice question bank](practice-exam/tests.md)

More prep: [cheat sheet](cheat-sheet.md) · [practice tests](practice-exam/tests.md) · [mock exam 1](practice-exam/mock-exam-1.md) · [Bedrock in depth](section/gen-ai/amazon-bedrock.md)

## Exam-style patterns

Based on the topics and question styles that came up often in the practice sets supplied by Ron. See [exam-style patterns](practice-exam/exam-style-patterns.md) for the full list and practice with the [exam-style questions](practice-exam/tests.md).

**Stem qualifiers**

- **LEAST operational overhead / LEAST effort:** choose the managed, purpose-built AWS feature over custom code or manual work.
- **MOST cost-effectively:** look for pay-per-use pricing, smaller models, fewer tokens, caching or lifecycle rules.
- **Select TWO / THREE:** every correct option must be chosen; questions often pair a prevention step with a detection step.

**Keyword → answer (high-frequency topics)**

| Keywords | Answer |
|---|---|
| Captions or subtitles from audio/video | Amazon Transcribe |
| Read text aloud | Amazon Polly |
| Forms and tables from scanned documents | Amazon Textract |
| Configurable safeguards, denied topics, PII filters | Amazon Bedrock Guardrails |
| Answers from changing company documents, with citations | RAG with Bedrock Knowledge Bases |
| Bias detection and explainability | SageMaker Clarify |
| Human review of predictions | Amazon A2I |
| Model documentation for governance | SageMaker Model Cards |
| Audit trail of API calls | AWS CloudTrail |
| Prompts and responses logged | Bedrock model invocation logging |
| Compliance reports | AWS Artifact |
| Configuration compliance checks | AWS Config |
| Sensitive data discovery in S3 | Amazon Macie |
| Accuracy drops months after deployment | Data drift |
| Minimise missed positives | Recall |
| Multi-step reasoning | Chain-of-thought prompting |
| Repeated long context, lower latency and cost | Prompt caching |
| Connect agents to tools with a standard interface | Model Context Protocol (MCP) |

**Distractors to watch for:** the opposite-direction service (Polly vs Transcribe), a service from the right family with the wrong job (Clarify for human review), an over-powered option (fine-tuning when prompting is enough), a metric from the wrong task type (F1 for regression), and temperature offered as a fix for problems it cannot solve.

Continue with the [study roadmap and readiness checklist](study-roadmap.md) and the [scenario questions](practice-questions-scenarios.md).

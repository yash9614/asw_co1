# 08 · Exam Tips and Traps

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
| Forecasting demand or time series | Amazon Forecast (or DeepAR in SageMaker) |
| Recommendations | Amazon Personalize |
| Document search, natural-language enterprise search | Amazon Kendra |
| Extract tables/forms from scanned documents | Amazon Textract |
| Sentiment, entities, key phrases | Amazon Comprehend |
| Speech to text | Amazon Transcribe |
| Text to speech | Amazon Polly |
| Chatbot / conversational interface | Amazon Lex (traditional) or Bedrock/Amazon Q (generative) |
| Translate | Amazon Translate |
| Image/video analysis | Amazon Rekognition |
| Fraud detection, no ML team | Amazon Fraud Detector |
| Graph-based fraud rings / relationships | Amazon Neptune |
| Human review of predictions | Amazon A2I / SageMaker Ground Truth |
| Bias detection or explainability | SageMaker Clarify |
| Data preparation, visual ETL | SageMaker Data Wrangler |
| Share features across teams | SageMaker Feature Store |
| Monitor drift | SageMaker Model Monitor |
| Employees asking questions over company data | Amazon Q Business |
| Developer coding assistant | Amazon Q Developer / Kiro |
| Natural-language questions + charts on business data | Amazon Q in QuickSight |
| Build custom generative AI app with foundation models via API | Amazon Bedrock |
| Answers must use current company documents | RAG / Bedrock Knowledge Bases |
| "Think step by step" | Chain-of-thought prompting |
| Sporadic inference traffic, no servers | SageMaker Serverless Inference |
| Large payload or long processing, near real-time | SageMaker Asynchronous Inference |
| Score millions of records overnight | SageMaker Batch Transform |
| Custom word/phrase list to block | Bedrock Guardrails Word filters |
| Check response is grounded in context | Bedrock Guardrails Contextual grounding |
| Logical consistency of reasoning | Automated Reasoning checks |
| Evaluate subjective qualities at scale without humans | LLM-as-a-judge / model evaluation jobs |
| Log every Bedrock API call + lowest-cost long retention | CloudTrail + S3 Intelligent-Tiering |
| Continuously check resource configuration (e.g., no public internet on notebooks) | AWS Config |
| AI Service Cards | High-level intended use and limitations of AI services |
| Model Cards | Detailed documentation of a specific model |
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
9. **Temperature:** higher means more random, not more accurate. Does not affect latency.
10. **Serverless cold starts:** serverless inference is not ideal for strict low-latency workloads.
11. **Least operational overhead:** exam questions often reward the managed, purpose-built service.
12. **Accuracy on imbalanced data:** can be misleading; look at precision, recall, F1 or AUC.
13. **AI Service Cards vs Model Cards:** Service Cards are high-level for managed AI services; Model Cards are detailed for specific models.
14. **RAG retrieval issues:** if answers miss information, increase top-k retrieved results before changing temperature or prompting.
15. **Evaluation of subjective qualities:** use LLM-as-a-judge, not only BLEU/ROUGE or pure human review when scale without people is required.

## Last-day checklist

- [ ] Explain AI vs ML vs deep learning vs generative AI.
- [ ] Match each AWS AI service to its use case (including Q in QuickSight, Neptune for graphs).
- [ ] Compare SageMaker inference options (see `comparisons.md`).
- [ ] List prompt components and prompting techniques.
- [ ] Explain temperature, top-p, top-k (and that they do not affect latency).
- [ ] Compare prompting, RAG, fine-tuning and continued pre-training (customization ladder).
- [ ] Name evaluation metrics and when to use LLM-as-a-judge.
- [ ] Name responsible AI tools (Clarify, Model Cards, AI Service Cards, A2I, Guardrails).
- [ ] Name security and compliance services (IAM, KMS, CloudTrail + Intelligent-Tiering, Config, Macie, Artifact, Guardrails, PrivateLink).

Practice: [practice question bank](../practice/practice-questions.md)

See also: [comparisons.md](../comparisons.md) for detailed tables.

**Source note**: Keyword map and traps reinforced with themes from the exact practice sets in the shared Google Drive folder (especially Set-10).

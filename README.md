# AWS AI certification notes

Study notes for the **AWS Certified AI Practitioner (AIF-C01)** exam, built from course slide PDFs (CloudExpert Solutions AIF-C01 bootcamp) and summarised in original words.

## Exam domains

| Domain | Weight | Notes |
|---|---|---|
| 1 · Fundamentals of AI and ML | 20% | [01 · AI/ML fundamentals](notes/01-ai-ml-fundamentals.md), [03 · SageMaker](notes/03-sagemaker.md) |
| 2 · Fundamentals of Generative AI | 24% | [02 · Generative AI fundamentals](notes/02-generative-ai-fundamentals.md), [04 · AWS AI services](notes/04-aws-ai-services.md) |
| 3 · Applications of Foundation Models | 28% | [05 · Foundation model applications](notes/05-foundation-model-applications.md) |
| 4 · Guidelines for Responsible AI | 14% | [06 · Responsible AI](notes/06-responsible-ai.md) |
| 5 · Security, Compliance, and Governance | 14% | [07 · Security, compliance and governance](notes/07-security-compliance-governance.md) |

## Contents

- [01 · Fundamentals of AI and ML](notes/01-ai-ml-fundamentals.md): terminology, data types, learning types, algorithms, feature engineering, bias/variance, inferencing, lifecycle, metrics
- [02 · Fundamentals of Generative AI](notes/02-generative-ai-fundamentals.md): LLMs, tokens, inference parameters, Bedrock, Amazon Q, pricing
- [03 · Amazon SageMaker](notes/03-sagemaker.md): tools suite, built-in algorithms, inference options, pipelines, monitoring
- [04 · AWS AI services](notes/04-aws-ai-services.md): service-to-use-case table, language, vision, recommendations, search, human review, fraud
- [05 · Applications of Foundation Models](notes/05-foundation-model-applications.md): prompt engineering, RAG, fine-tuning, evaluation
- [06 · Responsible AI](notes/06-responsible-ai.md): responsible AI dimensions, fairness, explainability, AI Service Cards vs Model Cards
- [07 · Security, compliance and governance](notes/07-security-compliance-governance.md): securing AI systems, governance tools, PrivateLink, Guardrails
- [08 · Exam tips and traps](notes/08-exam-tips-and-traps.md): keyword map, traps, checklist
- [comparisons.md](comparisons.md): High-yield tables (customization ladder, inference options, metrics, Guardrails, Bedrock vs SageMaker)
- [Practice questions](practice/practice-questions.md): Original questions with answers and explanations

## Sources

Four image-based slide PDFs from the course:

| PDF | Pages | Topics |
|---|---|---|
| Course outline and AI/ML fundamentals | 42 | Exam domains, algorithms, learning types, feature engineering, metrics, services overview |
| SageMaker deep dive | 34 | SageMaker tools, inference options, Clarify, governance, MLOps |
| AWS AI services | 24 | Comprehend, Translate, Rekognition, Textract, Lex, Polly, Transcribe, Personalize, Forecast, Kendra, A2I, Fraud Detector |
| Prompt engineering and Amazon Q | 21 | Prompt techniques, inference parameters, latency, Amazon Q |

## Notes on coverage

- The PDFs cover Domains 1–3 well but have little dedicated material on responsible AI (Domain 4) and security/governance (Domain 5). Those notes are supplemented with general AWS knowledge and high-yield exam items.
- Some services or names in the slides may be outdated; see the flags in [04 · AWS AI services](notes/04-aws-ai-services.md).
- See `comparisons.md` and the expanded Domain 4/5 notes for the most frequently tested distinctions.

Last polished: December 2026

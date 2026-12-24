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
- [06 · Responsible AI](notes/06-responsible-ai.md): responsible AI dimensions, fairness, explainability
- [07 · Security, compliance and governance](notes/07-security-compliance-governance.md): securing AI systems, governance tools
- [08 · Exam tips and traps](notes/08-exam-tips-and-traps.md): keyword map, traps, checklist
- [09 · Amazon Bedrock in depth](notes/09-amazon-bedrock.md): model choice, Knowledge Bases, Agents, Guardrails, evaluation, customisation, pricing (beyond the slides)
- [10 · Vector stores and GenAI building blocks](notes/10-vector-stores-and-genai-building-blocks.md): tokens, embeddings, context windows, vector stores on AWS, GenAI metrics, cost/latency trade-offs (beyond the slides)
- [11 · Cheat sheet and flashcards](notes/11-cheat-sheet.md): service ↔ use case, definitions, metric ↔ task, 20 flashcards
- [Practice questions](practice/practice-questions.md): 40 original questions with answers and explanations
- [Practice questions — round 2](practice/practice-questions-round2.md): 55 original questions, including multiple-response, ordering and matching items
- [12 · GenAI challenges and risks](notes/12-genai-challenges-and-risks.md): toxicity, hallucinations, plagiarism, prompt misuse
- [13 · Exam format and cloud basics](notes/13-exam-format-and-cloud-basics.md): question types, scoring, cloud models
- [Practice questions — round 3](practice/practice-questions-round3.md): 42 original questions on iteration 3 topics, including a case study
- [Mock exam](practice/mock-exam.md): 65 timed questions, with [answer key and scoring sheet](practice/mock-exam-answers.md)

## Sources

Four image-based slide PDFs from the course:

| PDF | Pages | Topics |
|---|---|---|
| Course outline and AI/ML fundamentals | 42 | Exam domains, algorithms, learning types, feature engineering, metrics, services overview |
| SageMaker deep dive | 34 | SageMaker tools, inference options, Clarify, governance, MLOps |
| AWS AI services | 24 | Comprehend, Translate, Rekognition, Textract, Lex, Polly, Transcribe, Personalize, Forecast, Kendra, A2I, Fraud Detector |
| Prompt engineering and Amazon Q | 21 | Prompt techniques, inference parameters, latency, Amazon Q |

## Iteration 2

Notes 01, 03, 04 and 05 gained "Iteration 2" sections with slide details missed in the first pass (small vs large language models, ML workflow steps, built-in algorithm use, inference details, Data Wrangler, Clarify, service features, prompt stages). Notes 06 and 07 gained in-depth responsible AI and security sections marked as beyond the slides.

## Notes on coverage

- The PDFs cover Domains 1–3 well but have little dedicated material on responsible AI (Domain 4) and security/governance (Domain 5). Those notes are supplemented with general AWS knowledge and marked as such.
- Some services or names in the slides may be outdated; see the flags in [04 · AWS AI services](notes/04-aws-ai-services.md).

## Iteration 3

Notes 01, 02, 03, 04, 06, 07 and 09 gained "Iteration 3" sections, and notes 12 and 13 were added, using the reference study notes listed below.

## References

- CloudExpert Solutions AIF-C01 bootcamp slides (four PDFs supplied for iteration 1).
- [kananinirav/aws-certified-ai-practitioner-study-notes](https://github.com/kananinirav/aws-certified-ai-practitioner-study-notes), MIT License, Copyright (c) 2026 kananinirav. Used as a reference for iteration 3; content here is summarised and rewritten in our own words, and no images were copied. The zip supplied with that request was identical to this repository.
- AWS documentation and the official AIF-C01 exam guide for verification of service details.

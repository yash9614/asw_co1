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
- [Practice questions](practice/practice-questions.md): 188 original questions, each followed directly by its answer and explanation
- [Practice questions — round 2](practice/practice-questions-round2.md): 55 original questions, including multiple-response, ordering and matching items
- [12 · GenAI challenges and risks](notes/12-genai-challenges-and-risks.md): toxicity, hallucinations, plagiarism, prompt misuse
- [13 · Exam format and cloud basics](notes/13-exam-format-and-cloud-basics.md): question types, scoring, cloud models
- [Practice questions — round 3](practice/practice-questions-round3.md): 42 original questions on iteration 3 topics, including a case study
- [Mock exam](practice/mock-exam.md): 65 timed questions, with [answer key and scoring sheet](practice/mock-exam-answers.md)
- [14 · Exam guide coverage map](notes/14-exam-guide-coverage-map.md): every objective of the official AIF-C01 exam guide (version 1.2) mapped to the notes, with in-scope and out-of-scope services
- [15 · Agentic AI and new AWS generative AI services](notes/15-agentic-ai-and-new-aws-genai-services.md): agentic AI, MCP, multi-agent patterns, AgentCore, Strands Agents, Kiro, Amazon Quick, Amazon Nova, AWS Transform, context engineering, prompt caching, distillation, LLM-as-a-judge
- [16 · Responsible AI, security and governance additions](notes/16-responsible-ai-security-governance-additions.md): inclusivity, sustainability, legal risks, dataset characteristics, subgroup analysis, AgentCore Identity and Policy, hallucination detection, Generative AI Security Scoping Matrix
- [Mock exam 2](practice/mock-exam-2.md): 65 original questions aligned with exam guide 1.2, with [answer key and per-domain scoring sheet](practice/mock-exam-2-answers.md)
- [Domain drills](practice/domain-drills.md): five 10-question drills, one per domain, on topics that were thin or missing
- [Exam-style questions](practice/exam-style-questions.md): 90 original scenario-based questions in the exam format (multiple choice and multiple response), with explanations for every option
- [Exam-style question patterns](practice/exam-style-patterns.md): stem patterns, keyword → answer mappings and common distractors
- [17 · Study plan, hands-on labs and exam logistics](notes/17-study-plan-labs-and-logistics.md): 4-week and 2-week study plans, official preparation links, four console labs, exam logistics, AIF-C01 vs AIP-C01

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

## Iteration 4

Checked the notes against the official AIF-C01 exam guide version 1.2 (October 29, 2026). The [coverage map](notes/14-exam-guide-coverage-map.md) found 38 of 69 objectives covered, 26 thin and 5 missing; the gaps were filled with "Iteration 4" sections and notes 15 and 16. Earlier "verify" flags were checked against current AWS documentation and cited inline; corrections are noted where the docs differ (exam question types, serverless inference payload, custom model inference options, Forecast availability, Amazon Q Business availability).

## References

- CloudExpert Solutions AIF-C01 bootcamp slides (four PDFs supplied for iteration 1).
- [kananinirav/aws-certified-ai-practitioner-study-notes](https://github.com/kananinirav/aws-certified-ai-practitioner-study-notes), MIT License, Copyright (c) 2026 kananinirav. Used as a reference for iteration 3; content here is summarised and rewritten in our own words, and no images were copied. The zip supplied with that request was identical to this repository.
- AWS documentation and the official AIF-C01 exam guide for verification of service details.
- [AWS Certified AI Practitioner (AIF-C01) exam guide, version 1.2](https://docs.aws.amazon.com/pdfs/aws-certification/latest/ai-practitioner-01/ai-practitioner-01.pdf), published October 29, 2026. Used for iteration 4 (coverage map, exam format, service lists). Summarised in our own words; the PDF is not committed.
- [AWS Certified AI Practitioner certification page](https://aws.amazon.com/certification/certified-ai-practitioner/) (exam duration and question count).
- AWS documentation used for iteration 4 verification and new topics: [SageMaker AI supported inference features](https://docs.aws.amazon.com/sagemaker/latest/dg/model-deploy-feature-matrix.html), [SageMaker serverless inference](https://docs.aws.amazon.com/sagemaker/latest/dg/serverless-endpoints-invoke.html), [What is Amazon SageMaker AI?](https://docs.aws.amazon.com/sagemaker/latest/dg/whatis.html), [Amazon Q Developer pricing](https://aws.amazon.com/q/developer/pricing/), [What is Amazon Forecast?](https://docs.aws.amazon.com/forecast/latest/dg/what-is-forecast.html), [What is Amazon Personalize?](https://docs.aws.amazon.com/personalize/latest/dg/what-is-personalize.html), [AWS CLI changelog](https://github.com/aws/aws-cli/blob/develop/CHANGELOG.rst) (Elastic Inference), [Amazon Bedrock FAQs](https://aws.amazon.com/bedrock/faqs/), [Bedrock custom model inference](https://docs.aws.amazon.com/bedrock/latest/userguide/model-customization-use.html), [Bedrock knowledge base data sources](https://docs.aws.amazon.com/bedrock/latest/userguide/data-source-connectors.html), [Bedrock knowledge base vector stores](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-setup.html), [Amazon S3 Vectors general availability](https://aws.amazon.com/about-aws/whats-new/2025/12/amazon-s3-vectors-generally-available/), [AWS Inferentia](https://aws.amazon.com/machine-learning/inferentia/), [AWS Trainium](https://aws.amazon.com/machine-learning/trainium/), [Amazon Bedrock AgentCore overview](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html), [What is AWS Quick?](https://docs.aws.amazon.com/quicksuite/latest/userguide/what-is.html), [What is Amazon Q Business?](https://docs.aws.amazon.com/amazonq/latest/qbusiness-ug/what-is.html), [What is Amazon Nova?](https://docs.aws.amazon.com/nova/latest/userguide/what-is-nova.html), [What is AWS Transform?](https://docs.aws.amazon.com/transform/latest/userguide/what-is-service.html), [Bedrock prompt caching](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-caching.html), [Bedrock Prompt management](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-management.html), [Generative AI Security Scoping Matrix](https://aws.amazon.com/ai/generative-ai/security/scoping-matrix/), [Kiro documentation](https://kiro.dev/docs/), [Strands Agents documentation](https://strandsagents.com/latest/documentation/docs/).

## Iteration 5

Added exam-style practice based on six practice-question PDFs (bootcamp practice sets) supplied by Ron. The PDFs were used only to identify frequently tested topics and question patterns; no question text from them is reproduced. New: [exam-style questions](practice/exam-style-questions.md), [exam-style patterns](practice/exam-style-patterns.md), and an Iteration 5 section in [08 · Exam tips and traps](notes/08-exam-tips-and-traps.md).
- Six practice-question PDFs supplied for iteration 5 (practice sets from the AIF-C01 bootcamp provider). Used only as a guide to topic frequency and question style; all questions written for iteration 5 are original.
- Official AIF-C01 exam guide version 1.2 for the question types used.

## Iteration 6

Added material from three practice-question PDFs supplied by Ron (two labelled "set 2" and one labelled "Set III", 7, 13 and 22 image-only pages, about 68 questions in total). The PDFs were used only to find topics that the notes covered thinly; no question text is reproduced. New "Iteration 6 (from the practice sets)" sections were added to notes 01, 02, 03, 04, 05, 06, 07, 09, 10 and 12, with four Mermaid diagrams (vision task choice, SageMaker inference option choice, multilingual call analytics pipeline, multimodal embedding search). 25 original questions (Q101–Q125) were added to [practice questions](practice/practice-questions.md), each followed directly by its answer and explanation.

References for iteration 6:

- Three practice-question PDFs supplied by Ron for iteration 6 (image-only; two labelled "set 2", one labelled "Set III"). Used only as a guide to topics; the PDFs are not committed and no question text is reproduced.
- [Amazon SageMaker Ground Truth Plus](https://docs.aws.amazon.com/sagemaker/latest/dg/gtp.html)
- [SageMaker Neo](https://docs.aws.amazon.com/sagemaker/latest/dg/neo.html)
- [Titan Multimodal Embeddings G1 model card](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-titan-multimodal-embeddings-g1.html)
- [Amazon Q Developer code references](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/code-reference.html)
- [AWS Artifact email notifications](https://aws.amazon.com/about-aws/whats-new/2023/08/aws-artifact-email-notifications/)
- [Bedrock encryption of knowledge base resources](https://docs.aws.amazon.com/bedrock/latest/userguide/encryption-kb.html)
- [Amazon Transcribe custom language models](https://docs.aws.amazon.com/transcribe/latest/dg/custom-language-models.html)

## Iteration 7

Added 35 original questions (Q126–Q160) to [practice questions](practice/practice-questions.md), using one more practice-question PDF supplied by Ron ("Set 4", 10 pages, 26 questions, CloudExpert Solutions bootcamp) as a topic and style guide. No question text from the PDF is reproduced. Each new question is followed directly by its answer and explanation. The file now has 160 questions. Short "Iteration 7 (from practice set 4)" additions were added to notes 09, 10 and 16, including one Mermaid diagram of offline and query-time steps in a RAG pipeline.

References for iteration 7:

- Practice-question PDF "Set 4" supplied by Ron for iteration 7 (CloudExpert Solutions AIF-C01 bootcamp). Used only as a guide to topics and style; the PDF is not committed.
- [Bedrock encryption of custom models](https://docs.aws.amazon.com/bedrock/latest/userguide/encryption-custom-job.html) (fine-tuned models can replay fine-tuning data).

References for iteration 8:

- Service availability: [What is Amazon Fraud Detector?](https://docs.aws.amazon.com/frauddetector/latest/ug/what-is-frauddetector.html), [What Is Amazon Forecast?](https://docs.aws.amazon.com/forecast/latest/dg/what-is-forecast.html), [Amazon Kendra availability change](https://docs.aws.amazon.com/kendra/latest/dg/kendra-availability-change.html), [Using Amazon Augmented AI for Human Review](https://docs.aws.amazon.com/sagemaker/latest/dg/a2i-use-augmented-ai-a2i-human-review-loops.html), [Amazon Q Business availability change](https://docs.aws.amazon.com/amazonq/latest/qbusiness-ug/qbusiness-availability-change.html), [Amazon CodeGuru Reviewer availability change](https://docs.aws.amazon.com/codeguru/latest/reviewer-ug/codeguru-reviewer-availability-change.html), [What is Amazon CodeGuru Profiler?](https://docs.aws.amazon.com/codeguru/latest/profiler-ug/what-is-codeguru-profiler.html), [Amazon DevOps Guru end of support](https://docs.aws.amazon.com/devops-guru/latest/userguide/devops-guru-end-of-support.html).
- Data cards: [The Data Cards Playbook](https://research.google/blog/the-data-cards-playbook-a-toolkit-for-transparency-in-dataset-documentation/).
- Preparation and logistics: [AI Practitioner certification page](https://aws.amazon.com/certification/certified-ai-practitioner/), [Before testing](https://aws.amazon.com/certification/policies/before-testing/), [After testing](https://aws.amazon.com/certification/policies/after-testing/), [AI Practitioner exam prep on Skill Builder](https://skillbuilder.aws/category/exam-prep/ai-practitioner-AIF-C01), [Introducing AWS SimuLearn learning plan badges](https://aws.amazon.com/blogs/training-and-certification/introducing-aws-simulearn-learning-plan-badges-verifiable-proof-of-hands-on-cloud-skills/).
- Labs: [Bedrock playgrounds](https://docs.aws.amazon.com/bedrock/latest/userguide/playgrounds.html), [Create your guardrail](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-components.html), [Create a knowledge base](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-create.html), [PartyRock](https://partyrock.aws/), [Comprehend console analysis](https://docs.aws.amazon.com/comprehend/latest/dg/get-started-console.html).
- AIP-C01: [Generative AI Developer – Professional](https://aws.amazon.com/certification/certified-generative-ai-developer-professional/).

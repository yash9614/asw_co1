# AWS Certified AI Practitioner (AIF-C01) Study Notes and Practice Tests

- Study notes, a study guide, a glossary, a cheat sheet and original practice tests for the **AWS Certified AI Practitioner (AIF-C01)** exam.
- Useful for quick revision before the exam and for coming back to topics you want to review.
- The layout follows the style of the [kananinirav/aws-certified-ai-practitioner-study-notes](https://github.com/kananinirav/aws-certified-ai-practitioner-study-notes) repository. All text, diagrams and questions here are our own.

## Exam overview

| Item | Detail |
|---|---|
| Exam | AWS Certified AI Practitioner (AIF-C01), foundational level |
| Duration | 90 minutes |
| Questions | 65 in total: 50 scored and 15 unscored |
| Question types | Multiple choice and multiple response |
| Scoring | Scaled score from 100 to 1,000; passing score 700; compensatory scoring |
| Cost | USD 100 |
| Delivery | Pearson VUE test center or online proctored |

Sources: [certification page](https://aws.amazon.com/certification/certified-ai-practitioner/), [exam guide 1.2](https://docs.aws.amazon.com/pdfs/aws-certification/latest/ai-practitioner-01/ai-practitioner-01.pdf). More detail, including registration, ID, retakes and accommodations, is in [Study plan, labs and exam logistics](study-plan-labs-and-logistics.md#exam-logistics).

### Exam domains

| Domain | Weight | Main notes |
|---|---|---|
| 1 · Fundamentals of AI and ML | 20% | [AI and ML introduction](section/ai-and-ml/ai-and-ml-introduction.md), [Amazon SageMaker](section/sagemaker/aws-sagemaker.md) |
| 2 · Fundamentals of Generative AI | 24% | [GenAI introduction](section/gen-ai/genai-introduction.md), [AWS managed AI services](section/aws-managed-ai-services/aws-managed-ai-services.md) |
| 3 · Applications of Foundation Models | 28% | [Foundation model applications and prompt engineering](section/gen-ai/foundation-model-applications-and-prompt-engineering.md) |
| 4 · Guidelines for Responsible AI | 14% | [Responsible AI](section/ai-challenges-and-responsibilities/responsible-ai.md) |
| 5 · Security, Compliance, and Governance | 14% | [Security, compliance and governance](section/aws-security-services/security-compliance-and-governance.md) |

## Table of contents

- [AWS Certified AI Practitioner Study Guide](study-guide.md)
  - Every task statement and objective of exam guide 1.2 mapped to the notes, with in-scope and out-of-scope services
- [Introduction to Cloud Computing and the Exam Format](section/cloud-computing/cloud-computing.md)
  - Exam format, question types, cloud computing basics, core services in AI workflows
- **Generative AI and Amazon Bedrock**
  - [GenAI Introduction](section/gen-ai/genai-introduction.md)
    - Core concepts, how LLMs generate text, capabilities and limitations, inference parameters, pricing models
  - [Amazon Bedrock](section/gen-ai/amazon-bedrock.md)
    - Model choice, Knowledge Bases and RAG, Agents, Guardrails, evaluation, customisation, pricing, Amazon Titan and Nova
  - [Applications of Foundation Models and Prompt Engineering](section/gen-ai/foundation-model-applications-and-prompt-engineering.md)
    - Design considerations, prompt engineering techniques, customisation options, fine-tuning terms, evaluation
  - [Amazon Q](section/gen-ai/amazon-q.md)
    - Amazon Q Business, Amazon Q Apps, Amazon Q Developer, Amazon Quick
  - [Vector Stores and GenAI Building Blocks](section/gen-ai/vector-stores-and-genai-building-blocks.md)
    - Tokens, embeddings, context windows, vector stores on AWS, GenAI metrics, cost and latency trade-offs
  - [Agentic AI and New AWS Generative AI Services](section/gen-ai/agentic-ai-and-new-aws-genai-services.md)
    - Agentic AI, MCP, AgentCore, Strands Agents, Kiro, Amazon Quick, Amazon Nova, prompt caching, distillation, LLM-as-a-judge
  - [AI and Machine Learning Introduction](section/ai-and-ml/ai-and-ml-introduction.md)
    - Terminology, data types, learning types, algorithms, feature engineering, bias and variance, inferencing, lifecycle, metrics
- **AWS Managed AI Services**
  - [AWS Managed AI Services](section/aws-managed-ai-services/aws-managed-ai-services.md)
    - Service to use case table, language and speech, vision and documents, recommendations, forecasting, search, human review, fraud, AI hardware, service status flags
- [Amazon SageMaker](section/sagemaker/aws-sagemaker.md)
  - Tools suite, built-in algorithms, inference options, pipelines, monitoring, Clarify, governance
- **AI Challenges and Responsibilities**
  - [Responsible AI](section/ai-challenges-and-responsibilities/responsible-ai.md)
    - Responsible AI dimensions, fairness, transparency and explainability, human-centered design, AWS AI Service Cards
  - [GenAI Capabilities and Challenges](section/ai-challenges-and-responsibilities/genai-challenges.md)
    - Toxicity, hallucinations, plagiarism, prompt misuse
  - [Responsible AI, Security and Governance: Exam Guide Topics](section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md)
    - Inclusivity, sustainability, legal and copyright risks, data cards, dataset characteristics, subgroup analysis, AgentCore Identity and Policy, Generative AI Security Scoping Matrix
- [AWS Security Services, Compliance and Governance](section/aws-security-services/security-compliance-and-governance.md)
  - Shared responsibility, securing AI systems, security services, governance and compliance, MLOps
- [Exam Tips and Traps](exam-tips-and-traps.md)
- [Cheat Sheet and Flashcards](cheat-sheet.md)
  - Includes the [service availability table](cheat-sheet.md#service-availability)
- [Study Plan, Hands-on Labs and Exam Logistics](study-plan-labs-and-logistics.md)
- [Glossary of AWS AI Practitioner Exam](glossary.md)

## Practice tests with answers and explanations

Every practice test question is followed directly by a collapsible **Answer** block with the correct answer and explanation. The mock exams keep an exam-like layout with a separate answer key.

- **[Practice Test List](practice-exam/tests.md)**
  - [Practice Test 1](practice-exam/practice-exam-1.md) (65 questions)
  - [Practice Test 2](practice-exam/practice-exam-2.md) (65 questions)
  - [Practice Test 3](practice-exam/practice-exam-3.md) (65 questions)
  - [Practice Test 4](practice-exam/practice-exam-4.md) (65 questions)
  - [Practice Test 5](practice-exam/practice-exam-5.md) (65 questions)
  - [Practice Test 6](practice-exam/practice-exam-6.md) (50 questions)
  - [Practice Test 7](practice-exam/practice-exam-7.md) (50 questions, plus 5 extra)
- [Mock Exam 1](practice-exam/mock-exam-1.md) (65 questions, 90 minutes), with [answer key and scoring sheet](practice-exam/mock-exam-1-answers.md)
- [Mock Exam 2](practice-exam/mock-exam-2.md) (65 questions, 90 minutes, aligned with exam guide 1.2), with [answer key and scoring sheet](practice-exam/mock-exam-2-answers.md)
- [Exam-style question patterns](practice-exam/exam-style-patterns.md)

In total there are 560 original questions: 430 in the seven practice tests (including 5 extra questions at the end of practice test 7) and 130 in the two mock exams.

## How to use this repo to pass

1. Study the notes by domain, spending the most time on Domains 2 and 3 (52% of the exam together). Follow the [4-week plan or the 2-week fast track](study-plan-labs-and-logistics.md#study-plan-4-weeks), and use the [study guide](study-guide.md) to check that every exam objective is covered.
2. Use the official AWS Skill Builder [exam prep resources](study-plan-labs-and-logistics.md#official-aws-preparation-resources), including the free official practice question set and SimuLearn.
3. Practise with the [practice tests](practice-exam/tests.md) (560 original questions including two mock exams). Try each question before opening its answer.
4. Do the [four hands-on labs](study-plan-labs-and-logistics.md#hands-on-labs): a Bedrock playground with a guardrail, a Bedrock Knowledge Base over S3, PartyRock and Comprehend.
5. Sit the mock exams with 65 questions in 90 minutes. The real pass mark is 700 out of 1000. Review each weak domain afterwards.
6. Do not use exam dumps.

## Sources and references

Four image-based slide PDFs from the course (CloudExpert Solutions AIF-C01 bootcamp):

| PDF | Pages | Topics |
|---|---|---|
| Course outline and AI/ML fundamentals | 42 | Exam domains, algorithms, learning types, feature engineering, metrics, services overview |
| SageMaker deep dive | 34 | SageMaker tools, inference options, Clarify, governance, MLOps |
| AWS AI services | 24 | Comprehend, Translate, Rekognition, Textract, Lex, Polly, Transcribe, Personalize, Forecast, Kendra, A2I, Fraud Detector |
| Prompt engineering and Amazon Q | 21 | Prompt techniques, inference parameters, latency, Amazon Q |

- CloudExpert Solutions AIF-C01 bootcamp slides (four PDFs supplied at the start).
- [kananinirav/aws-certified-ai-practitioner-study-notes](https://github.com/kananinirav/aws-certified-ai-practitioner-study-notes), MIT License, Copyright (c) 2026 kananinirav. Used as a reference for some topics; content here is summarised and rewritten in our own words, and no images were copied. The zip supplied with that request was identical to this repository.
- AWS documentation and the official AIF-C01 exam guide for verification of service details.
- [AWS Certified AI Practitioner (AIF-C01) exam guide, version 1.2](https://docs.aws.amazon.com/pdfs/aws-certification/latest/ai-practitioner-01/ai-practitioner-01.pdf), published October 29, 2026. Used for the coverage map, exam format, service lists). Summarised in our own words; the PDF is not committed.
- [AWS Certified AI Practitioner certification page](https://aws.amazon.com/certification/certified-ai-practitioner/) (exam duration and question count).
- AWS documentation used for exam guide verification and new topics: [SageMaker AI supported inference features](https://docs.aws.amazon.com/sagemaker/latest/dg/model-deploy-feature-matrix.html), [SageMaker serverless inference](https://docs.aws.amazon.com/sagemaker/latest/dg/serverless-endpoints-invoke.html), [What is Amazon SageMaker AI?](https://docs.aws.amazon.com/sagemaker/latest/dg/whatis.html), [Amazon Q Developer pricing](https://aws.amazon.com/q/developer/pricing/), [What is Amazon Forecast?](https://docs.aws.amazon.com/forecast/latest/dg/what-is-forecast.html), [What is Amazon Personalize?](https://docs.aws.amazon.com/personalize/latest/dg/what-is-personalize.html), [AWS CLI changelog](https://github.com/aws/aws-cli/blob/develop/CHANGELOG.rst) (Elastic Inference), [Amazon Bedrock FAQs](https://aws.amazon.com/bedrock/faqs/), [Bedrock custom model inference](https://docs.aws.amazon.com/bedrock/latest/userguide/model-customization-use.html), [Bedrock knowledge base data sources](https://docs.aws.amazon.com/bedrock/latest/userguide/data-source-connectors.html), [Bedrock knowledge base vector stores](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-setup.html), [Amazon S3 Vectors general availability](https://aws.amazon.com/about-aws/whats-new/2025/12/amazon-s3-vectors-generally-available/), [AWS Inferentia](https://aws.amazon.com/machine-learning/inferentia/), [AWS Trainium](https://aws.amazon.com/machine-learning/trainium/), [Amazon Bedrock AgentCore overview](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html), [What is AWS Quick?](https://docs.aws.amazon.com/quicksuite/latest/userguide/what-is.html), [What is Amazon Q Business?](https://docs.aws.amazon.com/amazonq/latest/qbusiness-ug/what-is.html), [What is Amazon Nova?](https://docs.aws.amazon.com/nova/latest/userguide/what-is-nova.html), [What is AWS Transform?](https://docs.aws.amazon.com/transform/latest/userguide/what-is-service.html), [Bedrock prompt caching](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-caching.html), [Bedrock Prompt management](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-management.html), [Generative AI Security Scoping Matrix](https://aws.amazon.com/ai/generative-ai/security/scoping-matrix/), [Kiro documentation](https://kiro.dev/docs/), [Strands Agents documentation](https://strandsagents.com/latest/documentation/docs/).



### Other sources used in later updates

Practice-question PDFs supplied by Ron (bootcamp practice sets) were used only to identify frequently tested topics and question styles. No question text from them is reproduced, and the PDFs are not committed.

- Six practice-question PDFs supplied earlier (practice sets from the AIF-C01 bootcamp provider). Used only as a guide to topic frequency and question style; all questions written from them are original.
- Official AIF-C01 exam guide version 1.2 for the question types used.
- Three practice-question PDFs supplied by Ron earlier (image-only; two labelled "set 2", one labelled "Set III"). Used only as a guide to topics; the PDFs are not committed and no question text is reproduced.
- [Amazon SageMaker Ground Truth Plus](https://docs.aws.amazon.com/sagemaker/latest/dg/gtp.html)
- [SageMaker Neo](https://docs.aws.amazon.com/sagemaker/latest/dg/neo.html)
- [Titan Multimodal Embeddings G1 model card](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-titan-multimodal-embeddings-g1.html)
- [Amazon Q Developer code references](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/code-reference.html)
- [AWS Artifact email notifications](https://aws.amazon.com/about-aws/whats-new/2023/08/aws-artifact-email-notifications/)
- [Bedrock encryption of knowledge base resources](https://docs.aws.amazon.com/bedrock/latest/userguide/encryption-kb.html)
- [Amazon Transcribe custom language models](https://docs.aws.amazon.com/transcribe/latest/dg/custom-language-models.html)
- Practice-question PDF "Set 4" supplied by Ron earlier (CloudExpert Solutions AIF-C01 bootcamp). Used only as a guide to topics and style; the PDF is not committed.
- [Bedrock encryption of custom models](https://docs.aws.amazon.com/bedrock/latest/userguide/encryption-custom-job.html) (fine-tuned models can replay fine-tuning data).
- Service availability: [What is Amazon Fraud Detector?](https://docs.aws.amazon.com/frauddetector/latest/ug/what-is-frauddetector.html), [What Is Amazon Forecast?](https://docs.aws.amazon.com/forecast/latest/dg/what-is-forecast.html), [Amazon Kendra availability change](https://docs.aws.amazon.com/kendra/latest/dg/kendra-availability-change.html), [Using Amazon Augmented AI for Human Review](https://docs.aws.amazon.com/sagemaker/latest/dg/a2i-use-augmented-ai-a2i-human-review-loops.html), [Amazon Q Business availability change](https://docs.aws.amazon.com/amazonq/latest/qbusiness-ug/qbusiness-availability-change.html), [Amazon CodeGuru Reviewer availability change](https://docs.aws.amazon.com/codeguru/latest/reviewer-ug/codeguru-reviewer-availability-change.html), [What is Amazon CodeGuru Profiler?](https://docs.aws.amazon.com/codeguru/latest/profiler-ug/what-is-codeguru-profiler.html), [Amazon DevOps Guru end of support](https://docs.aws.amazon.com/devops-guru/latest/userguide/devops-guru-end-of-support.html).
- Data cards: [The Data Cards Playbook](https://research.google/blog/the-data-cards-playbook-a-toolkit-for-transparency-in-dataset-documentation/).
- Preparation and logistics: [AI Practitioner certification page](https://aws.amazon.com/certification/certified-ai-practitioner/), [Before testing](https://aws.amazon.com/certification/policies/before-testing/), [After testing](https://aws.amazon.com/certification/policies/after-testing/), [AI Practitioner exam prep on Skill Builder](https://skillbuilder.aws/category/exam-prep/ai-practitioner-AIF-C01), [Introducing AWS SimuLearn learning plan badges](https://aws.amazon.com/blogs/training-and-certification/introducing-aws-simulearn-learning-plan-badges-verifiable-proof-of-hands-on-cloud-skills/).
- Labs: [Bedrock playgrounds](https://docs.aws.amazon.com/bedrock/latest/userguide/playgrounds.html), [Create your guardrail](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-components.html), [Create a knowledge base](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-create.html), [PartyRock](https://partyrock.aws/), [Comprehend console analysis](https://docs.aws.amazon.com/comprehend/latest/dg/get-started-console.html).
- AIP-C01: [Generative AI Developer – Professional](https://aws.amazon.com/certification/certified-generative-ai-developer-professional/).

## Credits

- The structure and style of this repository (section folders, a study guide, a glossary, numbered practice tests with collapsible answers) follow [kananinirav/aws-certified-ai-practitioner-study-notes](https://github.com/kananinirav/aws-certified-ai-practitioner-study-notes), MIT License, Copyright (c) 2026 kananinirav. That repository was also a content reference for some topics. Its text, images and questions are not copied; everything here is written in our own words.

# Study Plan, Hands-on Labs and Exam Logistics

Added after an external review pointed out that the repository had no study plan, no hands-on labs and little exam logistics. Exam facts below were checked against official AWS pages on December 24, 2026; links are given next to each fact.

## Contents

- [Study plan: 4 weeks](#study-plan-4-weeks)
- [Fast-track plan: 2 weeks](#fast-track-plan-2-weeks)
- [Official AWS preparation resources](#official-aws-preparation-resources)
- [Hands-on labs](#hands-on-labs)
- [Exam logistics](#exam-logistics)
- [AIF-C01 vs AIP-C01](#aif-c01-vs-aip-c01)

## How the time is weighted

The exam weights the domains differently, so spend more time on the larger ones. Domains 2 and 3 together make up 52% of the exam.

| Domain | Exam weight | Share of study time (approx.) |
|---|---|---|
| 1 · Fundamentals of AI and ML | 20% | 20% |
| 2 · Fundamentals of Generative AI | 24% | 25% |
| 3 · Applications of Foundation Models | 28% | 30% |
| 4 · Guidelines for Responsible AI | 14% | 12.5% |
| 5 · Security, Compliance and Governance for AI Solutions | 14% | 12.5% |

## Study plan: 4 weeks

About 6–8 hours per week. Every question in this repository has its answer and explanation directly below it (except the mock exams, which stay exam-like).

| Week | Study (notes) | Practice | Hands-on |
|---|---|---|---|
| 1 | Domain 1: [AI and ML introduction](section/ai-and-ml/ai-and-ml-introduction.md), [Amazon SageMaker](section/sagemaker/aws-sagemaker.md), [AWS managed AI services](section/aws-managed-ai-services/aws-managed-ai-services.md). Domain 5 start: [Security, compliance and governance](section/aws-security-services/security-compliance-and-governance.md). Cloud basics: [Cloud computing and exam format](section/cloud-computing/cloud-computing.md) | Domain 1 and 5 questions from the [practice tests](practice-exam/tests.md) | [Lab 4 · Comprehend](#lab-4--amazon-comprehend-sentiment-and-entities) |
| 2 | Domain 2: [GenAI introduction](section/gen-ai/genai-introduction.md), [Amazon Bedrock](section/gen-ai/amazon-bedrock.md), [GenAI challenges](section/ai-challenges-and-responsibilities/genai-challenges.md) | Domain 2 questions from the [practice tests](practice-exam/tests.md); official practice question set | [Lab 1 · Bedrock playground and guardrail](#lab-1--amazon-bedrock-playground-with-a-guardrail), [Lab 3 · PartyRock](#lab-3--partyrock-build-a-prompt-driven-app) |
| 3 | Domain 3: [Foundation model applications](section/gen-ai/foundation-model-applications-and-prompt-engineering.md), [Vector stores and GenAI building blocks](section/gen-ai/vector-stores-and-genai-building-blocks.md), [Agentic AI and new AWS services](section/gen-ai/agentic-ai-and-new-aws-genai-services.md). Domain 4: [Responsible AI](section/ai-challenges-and-responsibilities/responsible-ai.md), [Responsible AI and governance guide topics](section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md) | Domain 3 and 4 questions from the [practice tests](practice-exam/tests.md) | [Lab 2 · Knowledge Base over S3](#lab-2--amazon-bedrock-knowledge-base-over-amazon-s3) |
| 4 | Review [Exam tips and traps](exam-tips-and-traps.md), [Cheat sheet](cheat-sheet.md) (including [service availability](cheat-sheet.md#service-availability)) and the [study guide](study-guide.md) | [Mock exam 1](practice-exam/mock-exam-1.md) under timed conditions, review weak domains, then [Mock exam 2](practice-exam/mock-exam-2.md); official practice exam | Repeat any lab whose concepts felt unclear |

## Fast-track plan: 2 weeks

For learners who already know AWS basics. About 10–12 hours per week.

| Days | Plan |
|---|---|
| 1–2 | Domain 1 and 3 notes (the largest block together with Domain 2): [AI and ML introduction](section/ai-and-ml/ai-and-ml-introduction.md), [AWS managed AI services](section/aws-managed-ai-services/aws-managed-ai-services.md), [Foundation model applications](section/gen-ai/foundation-model-applications-and-prompt-engineering.md) |
| 3–4 | Domain 2: [GenAI introduction](section/gen-ai/genai-introduction.md), [Amazon Bedrock](section/gen-ai/amazon-bedrock.md), [Vector stores and GenAI building blocks](section/gen-ai/vector-stores-and-genai-building-blocks.md), [Agentic AI and new AWS services](section/gen-ai/agentic-ai-and-new-aws-genai-services.md). Labs 1 and 3 |
| 5–6 | Domains 4 and 5: [Responsible AI](section/ai-challenges-and-responsibilities/responsible-ai.md), [Responsible AI and governance guide topics](section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md), [Security, compliance and governance](section/aws-security-services/security-compliance-and-governance.md). Lab 2. Practice tests |
| 7–8 | All [practice tests](practice-exam/tests.md); read the explanation of every missed question and revisit the linked note |
| 9–11 | [Mock exam 1](practice-exam/mock-exam-1.md), review weak domains, [Mock exam 2](practice-exam/mock-exam-2.md) |
| 12–14 | Official practice exam, [Exam tips and traps](exam-tips-and-traps.md), [Cheat sheet](cheat-sheet.md) |

## Official AWS preparation resources

The [AIF-C01 certification page](https://aws.amazon.com/certification/certified-ai-practitioner/) describes an exam preparation plan that includes the Official Practice Question Set, the Official Pretest, AWS SimuLearn and the Official Practice Exam.

| Resource | What it is | Link |
|---|---|---|
| Exam prep on AWS Skill Builder | Hub for the AIF-C01 preparation courses | [AI Practitioner exam prep](https://skillbuilder.aws/category/exam-prep/ai-practitioner-AIF-C01) |
| Official Practice Question Set | Free official practice questions in the exam style | [Official Practice Question Set (AIF-C01)](https://skillbuilder.aws/learn/4URFGY63KV/exam-prep-official-practice-question-set-aws-certified-ai-practitioner-aif-c01-english/FVG43Y1PAX) |
| Official Practice Exam | Full-length official practice exam | [Official Practice Exam (AIF-C01)](https://skillbuilder.aws/learn/PWGBM4E8ZM/official-practice-exam-aws-certified-ai-practitioner-aifc01--english/B1MF12M4GE) |
| AWS SimuLearn | Hands-on, scenario-based learning on AWS Skill Builder; "AWS SimuLearn – AI Practitioner" is one of the free SimuLearn learning plans ([AWS blog](https://aws.amazon.com/blogs/training-and-certification/introducing-aws-simulearn-learning-plan-badges-verifiable-proof-of-hands-on-cloud-skills/)) | Via the [exam prep hub](https://skillbuilder.aws/category/exam-prep/ai-practitioner-AIF-C01) |

Use only official or original practice questions. Avoid "exam dumps", which violate the AWS Certification agreement and often contain wrong or outdated answers.

## Hands-on labs

General tips: sign in with an IAM user or role rather than the root user, set an AWS Budgets alert before starting, and complete the cleanup steps so you are not charged later. Console layouts change, so use the linked AWS documentation if a label differs.

### Lab 1 · Amazon Bedrock playground with a guardrail

**Goal:** try a foundation model in the console and see a guardrail block harmful or unwanted content.

1. Open the Amazon Bedrock console in a Region where the model you want is available.
2. Open a playground (chat/text) and choose a model. AWS says to use the playgrounds in the console to experiment with foundation models ([Playgrounds](https://docs.aws.amazon.com/bedrock/latest/userguide/playgrounds.html)).
3. Send a simple prompt, for example "Explain retrieval augmented generation in two sentences", and note the response.
4. Change inference settings such as temperature and send the same prompt again; compare how varied the answers are.
5. In the left navigation, open **Guardrails**, choose **Create guardrail**, give it a name, and configure content filters and a denied topic such as "investment advice" ([Create your guardrail](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-components.html)).
6. Test the guardrail with a prompt on the denied topic and with a harmless prompt ([Test your guardrail](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-test.html)).

**Expected outcome:** the model answers the harmless prompt, and the guardrail blocks or replaces the response for the denied topic.

**Cost:** on-demand inference is charged per input and output token, so a few playground prompts cost very little. Guardrail policies are charged per text unit processed ([Bedrock pricing](https://aws.amazon.com/bedrock/pricing/)).

**Cleanup:** delete the guardrail ([Delete your guardrail](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-delete.html)). Playground sessions create no persistent resources.

### Lab 2 · Amazon Bedrock Knowledge Base over Amazon S3

**Goal:** build a small RAG application that answers questions from your own documents.

1. Create an S3 bucket and upload a few short PDF or text documents, for example product FAQs.
2. Sign in with an IAM identity (not the root user; AWS states that a knowledge base cannot be created with a root user) and open the Amazon Bedrock console.
3. Go to **Knowledge bases**, choose to create a knowledge base with a vector store, and let Amazon Bedrock create the service role ([Create a knowledge base](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-create.html)).
4. Choose **Amazon S3** as the data source and select your bucket.
5. Choose an embeddings model and a vector store. Quick-create options include Amazon OpenSearch Serverless, Amazon Aurora PostgreSQL Serverless, Amazon Neptune Analytics and Amazon S3 Vectors.
6. Create the knowledge base and **sync** the data source so the documents are chunked, embedded and indexed.
7. In the test window, ask a question that is answered in your documents.

**Expected outcome:** the answer is grounded in your documents and cites the source chunks.

**Cost:** this lab can cost money. Embeddings and model responses are charged by usage, and a quick-created vector store such as OpenSearch Serverless can charge while it exists, even when idle. Prefer a low-cost option if offered, and delete everything right after the lab.

**Cleanup:** delete the knowledge base ([Delete a knowledge base](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-delete.html)), delete any vector store collection or database that was created for it, and empty and delete the S3 bucket.

### Lab 3 · PartyRock: build a prompt-driven app

**Goal:** experiment with prompts and generative AI apps without an AWS account.

1. Open [PartyRock](https://partyrock.aws/) and sign in.
2. Create an app from a description, for example "An app that rewrites a product description in a friendly tone".
3. Inspect the widgets (text input, generated text, image) and edit the prompt of a generated widget.
4. Try prompt techniques: add a role, give an example (one-shot), and constrain the output format.

**Expected outcome:** you see how prompt wording changes the output, and how an app chains widgets together.

**Cost:** PartyRock offers free daily use ([AWS announcement](https://aws.amazon.com/about-aws/whats-new/2024/12/partyrock-app-discovery-upcoming-free-daily-use/)).

**Cleanup:** delete apps you no longer need. No AWS resources are created.

### Lab 4 · Amazon Comprehend: sentiment and entities

**Goal:** use a prebuilt AI service without training a model.

1. Open the Amazon Comprehend console.
2. Choose **Real-time analysis** ([Analysis using the Amazon Comprehend console](https://docs.aws.amazon.com/comprehend/latest/dg/get-started-console.html)).
3. Enter a short review, for example "The delivery was late but the support team was very helpful", and run the analysis.
4. Look at the **Entities**, **Key phrases**, **Language** and **Sentiment** results, and try **PII** detection with text that contains an email address.

**Expected outcome:** Comprehend returns detected entities, key phrases, the language, sentiment scores and any PII.

**Cost:** the Comprehend free tier includes a monthly allowance of units per API for eligible new accounts; check the [Comprehend pricing page](https://aws.amazon.com/comprehend/pricing/) for current terms.

**Cleanup:** real-time analysis creates no stored resources. Delete any analysis jobs or custom models if you created them.

## Exam logistics

| Item | Detail | Source |
|---|---|---|
| Level | Foundational | [Certification page](https://aws.amazon.com/certification/certified-ai-practitioner/) |
| Duration | 90 minutes | [Certification page](https://aws.amazon.com/certification/certified-ai-practitioner/) |
| Questions | 65 in total: 50 scored and 15 unscored (unscored questions are not identified) | [Certification page](https://aws.amazon.com/certification/certified-ai-practitioner/); [exam guide](https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/ai-practitioner-01.html) |
| Question types | Multiple choice and multiple response | [Exam guide](https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/ai-practitioner-01.html) |
| Cost | USD 100 | [Certification page](https://aws.amazon.com/certification/certified-ai-practitioner/) |
| Delivery | Pearson VUE test center or online proctored exam | [Certification page](https://aws.amazon.com/certification/certified-ai-practitioner/) |
| Registration | Through your AWS Certification Account; schedule with Pearson VUE | [Before testing](https://aws.amazon.com/certification/policies/before-testing/) |
| ID | Identification requirements differ for online and in-person testing; bring valid, unexpired government-issued photo ID | [Before testing](https://aws.amazon.com/certification/policies/before-testing/) |
| Rescheduling | Reschedule up to 24 hours before the appointment, at most twice | [Before testing](https://aws.amazon.com/certification/policies/before-testing/) |
| Scoring | Scaled score from 100 to 1,000 | [Exam guide](https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/ai-practitioner-01.html) |
| Passing score | 700 (foundational level) | [After testing](https://aws.amazon.com/certification/policies/after-testing/) |
| Scoring model | Compensatory: you do not need to pass each domain, only the exam overall | [Exam guide](https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/ai-practitioner-01.html) |
| Retakes | After a fail, wait 14 calendar days; no limit on attempts, but each attempt is paid | [After testing](https://aws.amazon.com/certification/policies/after-testing/) |
| Retaking a passed exam | Not allowed for two years, unless a new exam version is released | [After testing](https://aws.amazon.com/certification/policies/after-testing/) |
| Accommodations | Reasonable accommodations for documented disabilities must be requested before scheduling; non-native English speakers taking the exam in English can request an ESL +30 minute extension once | [Before testing](https://aws.amazon.com/certification/policies/before-testing/) |

Mock exams in this repository use 65 questions in 90 minutes, like the real exam. Because the real exam passes on the overall score, aim above 700 in mocks rather than trying to be perfect in every domain.

## AIF-C01 vs AIP-C01

This repository prepares for **AWS Certified AI Practitioner (AIF-C01)**, a foundational exam. **AWS Certified Generative AI Developer – Professional (AIP-C01)** is a separate, professional-level exam for developers who build generative AI applications.

| | AIF-C01 | AIP-C01 |
|---|---|---|
| Level | Foundational | Professional |
| Duration | 90 minutes | 180 minutes |
| Questions | 65 | 75, multiple choice or multiple response |
| Cost | USD 100 | USD 300 |
| Focus | Concepts of AI, ML and generative AI, AWS AI services, foundation model use, responsible AI, security and governance | Designing and building production generative AI solutions, with Bedrock, RAG, agents, guardrails and evaluation in depth |
| Link | [AI Practitioner](https://aws.amazon.com/certification/certified-ai-practitioner/) | [Generative AI Developer – Professional](https://aws.amazon.com/certification/certified-generative-ai-developer-professional/), [exam guide](https://docs.aws.amazon.com/aws-certification/latest/ai-professional-01/ai-professional-01.html) |

These notes are not enough preparation for AIP-C01 on their own.

See also the [low-cost hands-on labs](hands-on-labs.md) and the [study roadmap](study-roadmap.md).

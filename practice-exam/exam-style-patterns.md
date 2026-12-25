# Exam-Style Question Patterns

Patterns found in six practice-question PDFs that Ron supplied (practice sets from the bootcamp provider, CloudExpert Solutions; about 170 questions in total). The PDFs were used only to see which topics and question styles come up often. No question, scenario or answer text from them is reproduced here. All questions in [exam-style questions](tests.md) are original.

## What the real exam looks like (guide 1.2)

- 65 questions in 90 minutes; 50 scored and 15 unscored; pass mark 700.
- Only two question types: **multiple choice** (one correct answer, three distractors) and **multiple response** (two or more correct answers out of five or more options).
- Domain weights: Domain 1 20%, Domain 2 24%, Domain 3 28%, Domain 4 14%, Domain 5 14%.

## Common stem patterns

| Stem pattern | What it tests | How to approach it |
|---|---|---|
| "A company wants to … Which solution meets these requirements with the LEAST operational overhead / LEAST effort?" | Managed service vs building your own | Prefer the fully managed AWS service or built-in feature over custom code, self-hosted models or manual processes |
| "A company wants to … MOST cost-effectively" | Pricing and efficiency choices | Look for pay-per-use options, smaller models, fewer tokens, lifecycle rules, caching |
| "Which type of machine learning is most appropriate?" | Supervised vs unsupervised vs reinforcement | Labelled data → supervised; no labels and grouping → clustering; rewards → reinforcement |
| "Which AWS service …" with four service names | Service-to-task mapping | Match the verb in the stem (translate, transcribe, extract, detect objects) to the service |
| "Which metric …" | Metric choice | Tie the metric to the task and to what the business cares about (missed positives → recall) |
| "(Select TWO)" | Multiple response | Read every option; often two features combine, for example a prevention step and a detection step |
| Scenario with a risk (prompt injection, PII, bias) | Mitigation choice | Pick the control built for that risk (Guardrails for content and PII, Clarify for bias) |

## Frequently tested topics in the supplied sets

Approximate, from keyword counts across the six PDFs:

| Topic area | Frequently tested items |
|---|---|
| Generative AI applications (Domain 3) | RAG and Knowledge Bases, fine-tuning vs continued pre-training vs prompting, prompt techniques (few-shot, chain-of-thought, negative prompts), temperature, Bedrock Guardrails |
| Generative AI fundamentals (Domain 2) | Tokens and embeddings, Bedrock as a managed API, hallucinations and non-determinism, agents, MCP, multi-agent patterns, token-based cost |
| AI/ML fundamentals (Domain 1) | Learning types, overfitting and drift, metrics (recall, RMSE, AUC), clustering, AWS AI services (Textract, Transcribe, Translate, Rekognition, Comprehend, Lex) |
| Responsible AI (Domain 4) | Bias across demographic groups, Clarify, Model Cards, transparency, dataset diversity, IP risks |
| Security and governance (Domain 5) | CloudTrail audit trails, Artifact compliance reports, Config, PII protection, data residency and retention, Generative AI Security Scoping Matrix |

## Scenario keywords → likely answer

| Keywords in the stem | Likely answer |
|---|---|
| Speech to text, subtitles, call transcripts | Amazon Transcribe |
| Text to speech, read aloud | Amazon Polly |
| Translate text into other languages | Amazon Translate |
| Forms, tables, key-value pairs from scanned documents | Amazon Textract |
| Objects, faces or content in images and video | Amazon Rekognition |
| Sentiment, entities, key phrases in text | Amazon Comprehend |
| Conversational bot with intents | Amazon Lex |
| Extract and query company documents for answers | RAG with Amazon Bedrock Knowledge Bases |
| Block harmful content, denied topics, PII in prompts or responses | Amazon Bedrock Guardrails |
| Detect hallucinated answers not supported by sources | Guardrails contextual grounding checks |
| Verify answers against formal policy rules | Guardrails Automated Reasoning checks |
| Bias detection, feature importance, explainability | Amazon SageMaker Clarify |
| Human review of low-confidence predictions | Human-in-the-loop review (Amazon A2I previously did this; it is closed to new customers) |
| Label training data with people | Data labelling with human workers (SageMaker Ground Truth previously did this; it is closed to new customers) |
| No-code ML for business analysts | Amazon SageMaker Canvas |
| Document intended use, data, metrics, limitations | Amazon SageMaker Model Cards |
| Intended uses and limitations of an AWS AI service | AWS AI Service Cards |
| Accuracy drops over time while code is unchanged | Data drift; monitor with SageMaker Model Monitor |
| Record of API calls, audit trail | AWS CloudTrail |
| Record of prompts and responses sent to models | Bedrock model invocation logging |
| Download compliance reports | AWS Artifact |
| Check resource configuration compliance over time | AWS Config |
| Find sensitive data such as PII in S3 | Amazon Macie |
| Customer-managed encryption keys | AWS KMS customer managed keys |
| More creative or diverse output | Increase temperature |
| More consistent, deterministic output | Lower temperature |
| Multi-step reasoning, maths word problems | Chain-of-thought prompting |
| Exact output format | Few-shot examples showing the format |
| Exclude unwanted content | Negative prompt |
| Adapt style or domain terms without long prompts | Fine-tuning |
| Keep model current with new unlabelled domain text | Continued pre-training |
| Smaller, cheaper model that imitates a large one | Model distillation |
| Repeated long context increases latency and cost | Prompt caching |
| Track and roll back prompt changes | Amazon Bedrock Prompt Management versions |
| Standard way to connect agents to tools | Model Context Protocol (MCP) |
| Deploy and operate agents at scale | Amazon Bedrock AgentCore |
| Classify generative AI use by ownership | Generative AI Security Scoping Matrix |

## Common distractor patterns

- **Opposite-direction service:** Polly offered when the task is speech to text; Transcribe offered when the task is translation.
- **Right family, wrong job:** Clarify (bias) offered for human review; Model Monitor offered for explainability; CloudWatch offered for API audit trails.
- **Over-powered option:** fine-tuning or pre-training offered when prompting or RAG is enough.
- **Wrong metric family:** classification metrics (F1, AUC) offered for regression or summarisation tasks.
- **Parameter that does not address the problem:** raising temperature offered as a fix for hallucinations, PII leaks or retrieval gaps.
- **Manual or custom build:** custom code or self-managed infrastructure offered where a managed feature exists, when the stem asks for least overhead.

## Traps to remember

- Multiple-response questions are scored only when all correct options are chosen.
- "Respectively" means match each risk to its own control.
- Read qualifiers: LEAST overhead, MOST cost-effective, FIRST step.
- Newer guide topics (agentic AI, MCP, AgentCore, Amazon Quick, prompt caching, LLM-as-a-judge, Scoping Matrix) appear in the supplied practice sets too.

Practice: [practice tests](tests.md) · Tips: [Exam tips and traps](../exam-tips-and-traps.md)

# Mock Exam 2 · Answer Key

Answers and short explanations for [mock exam 2](mock-exam-2.md). Links point to the notes.

| # | Answer | Explanation |
|---|---|---|
| 1 | B | Agentic AI plans and acts across multiple steps using tools and memory. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#agentic-ai) |
| 2 | B | Batch inference scores large datasets offline where latency of minutes to hours is fine. [01](../notes/01-ai-ml-fundamentals.md#inferencing-types) |
| 3 | C | Asynchronous inference handles large payloads (up to 1 GB) and long processing (up to one hour), with results in S3. [03](../notes/03-sagemaker.md#deployment-and-inference-options) |
| 4 | A, B | ML is a subset of AI; deep learning uses multi-layer neural networks. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#agentic-ai) |
| 5 | C | Clustering groups similar unlabelled records. [01](../notes/01-ai-ml-fundamentals.md#learning-types) |
| 6 | A | Rule-based tasks with a fixed outcome do not need prediction. [01](../notes/01-ai-ml-fundamentals.md#when-not-to-use-ml-anti-patterns) |
| 7 | B | Regulatory and explainability needs with structured data favour traditional, interpretable models. [01](../notes/01-ai-ml-fundamentals.md#iteration-4--additions-from-exam-guide-12) |
| 8 | A | Kiro is an AI-powered development environment named in task 1.3. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#aws-services-for-agentic-and-generative-ai-guide-12) |
| 9 | B | Forecasting demand over time uses time-series data. [01](../notes/01-ai-ml-fundamentals.md#types-of-data) |
| 10 | B | Good training performance but poor generalisation is overfitting. [01](../notes/01-ai-ml-fundamentals.md#model-fit-bias-and-variance) |
| 11 | B | Precision = TP / (TP + FP). [01](../notes/01-ai-ml-fundamentals.md#evaluation-metrics) |
| 12 | A, C | ROI and cost per user are business metrics; F1, precision and AUC are model metrics. [01](../notes/01-ai-ml-fundamentals.md#evaluation-metrics) |
| 13 | A | MLOps includes monitoring and retraining, plus repeatable, scalable processes. [01](../notes/01-ai-ml-fundamentals.md#ml-development-lifecycle) |
| 14 | B | A token is a unit of text processed by the model. [02](../notes/02-generative-ai-fundamentals.md#core-concepts) |
| 15 | B | With token-based pricing, fewer input and output tokens reduce cost. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#token-based-pricing) |
| 16 | B | Context engineering manages everything placed in the model's context. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#context-engineering) |
| 17 | B | MCP is an open standard connecting models and agents to tools and data. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#core-agentic-concepts-named-in-the-exam-guide) |
| 18 | A, B, C | Memory management, tool usage and workflow orchestration are agentic concepts; encoding and scaling are data preparation. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#core-agentic-concepts-named-in-the-exam-guide) |
| 19 | A | A supervisor agent delegates to specialised agents. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#core-agentic-concepts-named-in-the-exam-guide) |
| 20 | A | Hallucination is plausible but false output. [12](../notes/12-genai-challenges-and-risks.md#hallucinations) |
| 21 | A | Sampling the next token makes outputs non-deterministic. [02](../notes/02-generative-ai-fundamentals.md#how-llms-generate-text) |
| 22 | A | Customer lifetime value is named as a GenAI business metric in task 2.2. [02](../notes/02-generative-ai-fundamentals.md#iteration-4--additions-from-exam-guide-12) |
| 23 | A | Bedrock provides foundation models through an API without managing infrastructure. [02](../notes/02-generative-ai-fundamentals.md#aws-generative-ai-services) |
| 24 | A | AgentCore builds, deploys and operates agents at scale. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#amazon-bedrock-agentcore) |
| 25 | A | Strands Agents is an open-source agent SDK. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#aws-services-for-agentic-and-generative-ai-guide-12) |
| 26 | A, B | Lower barrier to entry and speed to market are listed advantages. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#why-aws-for-generative-ai) |
| 27 | A | Provisioned throughput reserves capacity for consistent, high-volume workloads. [09](../notes/09-amazon-bedrock.md#throughput-and-pricing) |
| 28 | A | Amazon Nova is Amazon's family of foundation models. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#amazon-nova) |
| 29 | A | Amazon Quick (AWS Quick in the docs) evolved from QuickSight. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#amazon-quick-and-amazon-q) |
| 30 | A | Prompt caching reuses repeated long context to cut latency and input token cost. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#prompt-caching) |
| 31 | A | Few-shot prompting includes a few examples. [05](../notes/05-foundation-model-applications.md#prompt-engineering-32) |
| 32 | A | In-context learning learns from the prompt without changing weights. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#in-context-learning) |
| 33 | A | Distillation trains a smaller student model to imitate a larger teacher. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#model-distillation) |
| 34 | A | RAG retrieves documents and adds them to the prompt. [05](../notes/05-foundation-model-applications.md#customisation-options-general-aws-knowledge) |
| 35 | A, B | The guide names OpenSearch Service, Aurora, Neptune and RDS for PostgreSQL. [10](../notes/10-vector-stores-and-genai-building-blocks.md#vector-stores-on-aws) |
| 36 | A | Prompt Management supports variables, variants and versions. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#prompt-versioning-and-management) |
| 37 | A | "Step by step" signals chain-of-thought. [05](../notes/05-foundation-model-applications.md#prompt-engineering-32) |
| 38 | A | Injected instructions that override the original prompt are prompt injection. [12](../notes/12-genai-challenges-and-risks.md#prompt-misuse) |
| 39 | A | Instruction tuning uses instruction–response pairs. [05](../notes/05-foundation-model-applications.md#training-and-fine-tuning-terms-33-general-aws-knowledge) |
| 40 | A | Continued pre-training uses unlabelled domain text. [09](../notes/09-amazon-bedrock.md#customisation-fine-tuning-vs-continued-pre-training) |
| 41 | A | BLEU evaluates translation. [05](../notes/05-foundation-model-applications.md#evaluating-foundation-models-34-general-aws-knowledge) |
| 42 | A | LLM-as-a-judge uses a model to score another model's outputs. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#llm-as-a-judge) |
| 43 | A | Human reviewers rate outputs in human-in-the-loop evaluation. [09](../notes/09-amazon-bedrock.md#evaluation-details) |
| 44 | A | Task completion rate measures whether the agent achieves its goal. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#evaluating-rag-agents-and-workflows) |
| 45 | A | RAG evaluation checks retrieval relevance and groundedness. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#evaluating-rag-agents-and-workflows) |
| 46 | A | Lower temperature gives more focused output. [02](../notes/02-generative-ai-fundamentals.md#inference-parameters) |
| 47 | A | Tool usage lets agents call external systems. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#core-agentic-concepts-named-in-the-exam-guide) |
| 48 | A | Inclusivity means working for diverse people and needs. [16](../notes/16-responsible-ai-security-governance-additions.md#features-of-responsible-ai) |
| 49 | A | Smaller models that meet requirements use less energy. [16](../notes/16-responsible-ai-security-governance-additions.md#responsible-model-selection-environmental-considerations-and-sustainability) |
| 50 | A | Copying protected work is an intellectual property risk. [16](../notes/16-responsible-ai-security-governance-additions.md#legal-risks-of-working-with-generative-ai) |
| 51 | A, B | Diverse and balanced datasets support fairness. [16](../notes/16-responsible-ai-security-governance-additions.md#characteristics-of-datasets-for-responsible-ai) |
| 52 | A | Subgroup analysis compares performance across groups. [16](../notes/16-responsible-ai-security-governance-additions.md#detecting-and-monitoring-bias-trustworthiness-and-truthfulness) |
| 53 | A | Model Cards document intended use, data, results and limitations. [06](../notes/06-responsible-ai.md#transparency-and-explainability) |
| 54 | A | Safety and transparency can trade off. [16](../notes/16-responsible-ai-security-governance-additions.md#safety-vs-transparency-trade-off) |
| 55 | A | AI decision transparency explains AI involvement and reasoning. [16](../notes/16-responsible-ai-security-governance-additions.md#human-centered-design-for-explainable-ai) |
| 56 | A | Feedback mechanisms let users rate or correct outputs. [16](../notes/16-responsible-ai-security-governance-additions.md#human-centered-design-for-explainable-ai) |
| 57 | A | AgentCore Identity manages agent identity and authentication. [16](../notes/16-responsible-ai-security-governance-additions.md#securing-agents-agentcore-identity-and-policy-in-agentcore) |
| 58 | A | Policy in AgentCore enforces rules on agent actions. [16](../notes/16-responsible-ai-security-governance-additions.md#securing-agents-agentcore-identity-and-policy-in-agentcore) |
| 59 | A | Source citation and lineage document data origins. [16](../notes/16-responsible-ai-security-governance-additions.md#source-citation-and-documenting-data-origins) |
| 60 | A | Macie discovers sensitive data in S3. [07](../notes/07-security-compliance-governance.md#security-service-details) |
| 61 | A, B | RAG grounding and output validation reduce hallucinations. [16](../notes/16-responsible-ai-security-governance-additions.md#hallucination-detection-and-grounding) |
| 62 | A | Confidence scoring identifies answers that need review. [16](../notes/16-responsible-ai-security-governance-additions.md#hallucination-detection-and-grounding) |
| 63 | D | Scope 5 is self-trained models. [16](../notes/16-responsible-ai-security-governance-additions.md#generative-ai-security-scoping-matrix) |
| 64 | B | Scope 3 is building on pre-trained models through an API. [16](../notes/16-responsible-ai-security-governance-additions.md#generative-ai-security-scoping-matrix) |
| 65 | A | AWS Artifact provides compliance reports. [07](../notes/07-security-compliance-governance.md#security-service-details) |

## Scoring sheet

The real exam has 50 scored and 15 unscored questions; in this mock, count all 65. A rough guide: aim for at least 75% overall, and review any domain below 70%.

| Domain | Questions | Number of questions | Correct | Percent | Target |
|---|---|---|---|---|---|
| 1 · Fundamentals of AI and ML (20%) | 1–13 | 13 | | | 70%+ |
| 2 · Fundamentals of GenAI (24%) | 14–29 | 16 | | | 70%+ |
| 3 · Applications of Foundation Models (28%) | 30–47 | 18 | | | 70%+ |
| 4 · Guidelines for Responsible AI (14%) | 48–56 | 9 | | | 70%+ |
| 5 · Security, Compliance, and Governance (14%) | 57–65 | 9 | | | 70%+ |
| **Total** | 1–65 | 65 | | | 75%+ |

Weighted estimate: multiply each domain percentage by its weight and add the results.

Review weak domains with the [domain drills](domain-drills.md) and the [coverage map](../notes/14-exam-guide-coverage-map.md).

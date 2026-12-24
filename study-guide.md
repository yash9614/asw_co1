# AWS Certified AI Practitioner (AIF-C01) Study Guide

Maps every task statement and objective of the official [AWS Certified AI Practitioner (AIF-C01) exam guide](https://docs.aws.amazon.com/pdfs/aws-certification/latest/ai-practitioner-01/ai-practitioner-01.pdf), **version 1.2, published October 29, 2026** (change history: 1.0 on March 26, 2026; 1.1 on April 30, 2026; 1.2 on October 29, 2026), to the notes in this repository. Objectives are paraphrased; the examples in brackets are the guide's own examples, shortened.

**Status key**

- **Covered:** explained well enough to answer exam questions.
- **Thin:** mentioned briefly or only partly.
- **Missing:** not in the notes.

"Before" is the status before the exam guide 1.2 review. "After" is the status after that review. Items that were thin or missing were filled in sections headed "Exam guide 1.2 additions", mainly in [Agentic AI and new AWS services](section/gen-ai/agentic-ai-and-new-aws-genai-services.md) and [Responsible AI and governance guide topics](section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md).

## Summary

| Domain | Objectives | Before: covered / thin / missing | After: covered / thin / missing |
|---|---|---|---|
| 1 · Fundamentals of AI and ML (20%) | 17 | 11 / 5 / 1 | 17 / 0 / 0 |
| 2 · Fundamentals of GenAI (24%) | 14 | 6 / 6 / 2 | 14 / 0 / 0 |
| 3 · Applications of Foundation Models (28%) | 19 | 12 / 6 / 1 | 19 / 0 / 0 |
| 4 · Guidelines for Responsible AI (14%) | 11 | 4 / 6 / 1 | 11 / 0 / 0 |
| 5 · Security, Compliance, and Governance (14%) | 8 | 5 / 3 / 0 | 8 / 0 / 0 |
| **Total** | **69** | **38 / 26 / 5** | **69 / 0 / 0** |

## Domain 1 · Fundamentals of AI and ML

### Task 1.1 · Explain basic AI concepts and terminologies

| Objective | Covered in | Before | After |
|---|---|---|---|
| Define basic AI terms (AI, ML, deep learning, neural networks, computer vision, NLP, model, algorithm, training and inferencing, bias, fairness, fit, LLM, GenAI, agentic AI) | [Key terms](section/ai-and-ml/ai-and-ml-introduction.md#key-terms), [Exam guide additions](section/ai-and-ml/ai-and-ml-introduction.md#exam-guide-12-additions), [Agentic AI](section/gen-ai/agentic-ai-and-new-aws-genai-services.md#agentic-ai) | Thin (agentic AI missing) | Covered |
| Similarities and differences between AI, ML, GenAI, deep learning and agentic AI | [Key terms](section/ai-and-ml/ai-and-ml-introduction.md#key-terms), [Agentic AI](section/gen-ai/agentic-ai-and-new-aws-genai-services.md#agentic-ai) | Thin | Covered |
| Types of inferencing (batch, real-time, asynchronous, serverless) | [Inferencing types](section/ai-and-ml/ai-and-ml-introduction.md#inferencing-types), [Deployment and inference options](section/sagemaker/aws-sagemaker.md#deployment-and-inference-options) | Covered | Covered |
| Types of data (labeled/unlabeled, tabular, time-series, image, text, structured/unstructured) | [Types of data](section/ai-and-ml/ai-and-ml-introduction.md#types-of-data) | Covered | Covered |
| Types of AI/ML learning (supervised, unsupervised, reinforcement learning) | [Learning types](section/ai-and-ml/ai-and-ml-introduction.md#learning-types) | Covered | Covered |

### Task 1.2 · Identify practical use cases for AI

| Objective | Covered in | Before | After |
|---|---|---|---|
| Where AI/ML provides value (assist decisions, scalability, automation) | [When not to use ML](section/ai-and-ml/ai-and-ml-introduction.md#when-not-to-use-ml-anti-patterns), [Why managed AI services](section/aws-managed-ai-services/aws-managed-ai-services.md#why-managed-ai-services) | Covered | Covered |
| When AI/ML is not appropriate (cost-benefit, specific outcome needed instead of a prediction) | [When not to use ML](section/ai-and-ml/ai-and-ml-introduction.md#when-not-to-use-ml-anti-patterns), [Exam guide additions](section/ai-and-ml/ai-and-ml-introduction.md#exam-guide-12-additions) | Thin | Covered |
| Appropriate techniques for use cases (regression, classification, clustering) | [Learning types](section/ai-and-ml/ai-and-ml-introduction.md#learning-types) | Covered | Covered |
| Real-world AI applications (computer vision, NLP, speech recognition, recommendation systems, fraud detection, forecasting, knowledge bases, agentic AI) | [Which service for which use case](section/aws-managed-ai-services/aws-managed-ai-services.md#which-service-for-which-use-case), [Business applications of AI agents](section/gen-ai/agentic-ai-and-new-aws-genai-services.md#business-applications-of-ai-agents) | Thin (agentic AI missing) | Covered |
| Capabilities of AWS managed AI/ML services (SageMaker AI, Transcribe, Translate, Comprehend, Lex, Polly) | [AWS AI services](section/aws-managed-ai-services/aws-managed-ai-services.md), [Amazon SageMaker](section/sagemaker/aws-sagemaker.md) | Covered | Covered |
| When traditional ML models or foundation models are appropriate (regulatory concerns, explainability, operational constraints) | [Exam guide additions](section/ai-and-ml/ai-and-ml-introduction.md#exam-guide-12-additions) | Missing | Covered |

### Task 1.3 · Describe the AI/ML development lifecycle

| Objective | Covered in | Before | After |
|---|---|---|---|
| Components of an AI/ML pipeline | [ML development lifecycle](section/ai-and-ml/ai-and-ml-introduction.md#ml-development-lifecycle), [Pipelines steps](section/sagemaker/aws-sagemaker.md#pipelines-steps) | Covered | Covered |
| Sources of FM models (open source pre-trained models, training custom models) | [ML development lifecycle](section/ai-and-ml/ai-and-ml-introduction.md#ml-development-lifecycle) | Covered | Covered |
| Methods to use a model in production (managed API service, self-hosted API) | [ML development lifecycle](section/ai-and-ml/ai-and-ml-introduction.md#ml-development-lifecycle) | Covered | Covered |
| AWS services and features for each stage of an AI/ML pipeline (Amazon Bedrock, Amazon Quick, Kiro, SageMaker AI) | [Exam guide additions](section/sagemaker/aws-sagemaker.md#naming-and-pipeline-services), [AWS services](section/gen-ai/agentic-ai-and-new-aws-genai-services.md#aws-services-for-agentic-and-generative-ai-guide-12) | Thin (Quick and Kiro missing) | Covered |
| MLOps concepts (experimentation, repeatable processes, scalable systems, technical debt, production readiness, monitoring, re-training) | [ML development lifecycle](section/ai-and-ml/ai-and-ml-introduction.md#ml-development-lifecycle), [MLOps](section/aws-security-services/security-compliance-and-governance.md#mlops) | Covered | Covered |
| Model performance metrics (accuracy, precision, recall, F1) and business metrics (cost per user, development costs, customer feedback, ROI) | [Evaluation metrics](section/ai-and-ml/ai-and-ml-introduction.md#evaluation-metrics) | Covered | Covered |

## Domain 2 · Fundamentals of GenAI

### Task 2.1 · Explain the basic concepts of generative AI

| Objective | Covered in | Before | After |
|---|---|---|---|
| Foundational GenAI concepts (tokens, chunking, embeddings, vectors, prompt engineering, transformer LLMs, FMs, multi-modal models, diffusion models) | [Core concepts](section/gen-ai/genai-introduction.md#core-concepts), [Tokens, embeddings and context windows](section/gen-ai/vector-stores-and-genai-building-blocks.md#tokens-embeddings-and-context-windows), [Transformers, diffusion models and GANs](section/ai-and-ml/ai-and-ml-introduction.md#transformers-diffusion-models-and-gans), [RAG details](section/gen-ai/amazon-bedrock.md#rag-details) | Covered | Covered |
| Use cases for GenAI models (image, video and audio generation, summarization, AI assistants, translation, code generation, customer service agents, search, recommendation engines) | [Capabilities and limitations](section/gen-ai/genai-introduction.md#capabilities-and-limitations), [Amazon Nova](section/gen-ai/agentic-ai-and-new-aws-genai-services.md#amazon-nova) | Covered | Covered |
| The FM lifecycle (data selection, model selection, pre-training, fine-tuning, evaluation, deployment, feedback) | [Training and fine-tuning terms](section/gen-ai/foundation-model-applications-and-prompt-engineering.md#training-and-fine-tuning-terms-33-general-aws-knowledge), [How LLMs generate text](section/gen-ai/genai-introduction.md#how-llms-generate-text) | Covered | Covered |
| Token-based pricing and its effect on cost and performance for inference | [Pricing models](section/gen-ai/genai-introduction.md#pricing-models-general-aws-knowledge), [Token-based pricing](section/gen-ai/agentic-ai-and-new-aws-genai-services.md#token-based-pricing) | Thin | Covered |
| The role of context engineering in FM applications | [Context engineering](section/gen-ai/agentic-ai-and-new-aws-genai-services.md#context-engineering) | Missing | Covered |
| Foundational agentic AI concepts (multi-agent system patterns, MCP, multi-agent communication patterns, memory management, tool usage, workflow orchestration) | [Core agentic concepts](section/gen-ai/agentic-ai-and-new-aws-genai-services.md#core-agentic-concepts-named-in-the-exam-guide) | Missing | Covered |

### Task 2.2 · Capabilities and limitations of GenAI for business problems

| Objective | Covered in | Before | After |
|---|---|---|---|
| Advantages of GenAI (adaptability, responsiveness, conversational capabilities, content generation) | [Capabilities and challenges](section/gen-ai/genai-introduction.md#capabilities-and-challenges-of-generative-ai) | Covered | Covered |
| Disadvantages of GenAI (hallucinations, interpretability, inaccuracy, nondeterminism) | [Capabilities and limitations](section/gen-ai/genai-introduction.md#capabilities-and-limitations), [GenAI challenges and risks](section/ai-challenges-and-responsibilities/genai-challenges.md) | Covered | Covered |
| Factors when selecting GenAI models (model types, performance, capabilities, constraints, compliance, cost, latency, complexity) | [Model choice factors](section/gen-ai/amazon-bedrock.md#model-choice-factors), [Design considerations](section/gen-ai/foundation-model-applications-and-prompt-engineering.md#design-considerations-31) | Covered | Covered |
| Business value and metrics for GenAI applications (cross-domain performance, ROI, efficiency, conversion rate, ARPU, accuracy, customer lifetime value) | [Evaluation metrics](section/ai-and-ml/ai-and-ml-introduction.md#evaluation-metrics), [Exam guide additions](section/gen-ai/genai-introduction.md#exam-guide-12-additions) | Thin (customer lifetime value missing) | Covered |

### Task 2.3 · AWS infrastructure and technologies for building GenAI applications

| Objective | Covered in | Before | After |
|---|---|---|---|
| AWS services and features to develop GenAI applications (Bedrock, SageMaker AI, SageMaker JumpStart, Amazon Quick, Kiro, Strands Agents, Bedrock AgentCore) | [AWS generative AI services](section/gen-ai/genai-introduction.md#aws-generative-ai-services), [AWS services](section/gen-ai/agentic-ai-and-new-aws-genai-services.md#aws-services-for-agentic-and-generative-ai-guide-12) | Thin (Quick, Kiro, Strands, AgentCore missing) | Covered |
| Advantages of using AWS GenAI services (accessibility, lower barrier to entry, efficiency, cost-effectiveness, speed to market, meeting business objectives) | [Why AWS for generative AI](section/gen-ai/agentic-ai-and-new-aws-genai-services.md#why-aws-for-generative-ai), [Why managed AI services](section/aws-managed-ai-services/aws-managed-ai-services.md#why-managed-ai-services) | Thin | Covered |
| Benefits of AWS infrastructure for GenAI applications (security, compliance, responsibility, safety) | [Why AWS for generative AI](section/gen-ai/agentic-ai-and-new-aws-genai-services.md#why-aws-for-generative-ai), [Shared responsibility](section/aws-security-services/security-compliance-and-governance.md#shared-responsibility-for-ai) | Thin | Covered |
| Cost trade-offs of AWS GenAI services (responsiveness, availability, redundancy, performance, regional coverage, token-based pricing, provisioned throughput, custom models) | [Pricing models](section/gen-ai/genai-introduction.md#pricing-models-general-aws-knowledge), [Throughput and pricing](section/gen-ai/amazon-bedrock.md#throughput-and-pricing), [Why AWS for generative AI](section/gen-ai/agentic-ai-and-new-aws-genai-services.md#why-aws-for-generative-ai) | Thin | Covered |

## Domain 3 · Applications of Foundation Models

### Task 3.1 · Design considerations for FM applications

| Objective | Covered in | Before | After |
|---|---|---|---|
| FM selection criteria (cost, modality, latency, multi-lingual, model size, complexity, customization, input/output length, prompt caching) | [Design considerations](section/gen-ai/foundation-model-applications-and-prompt-engineering.md#design-considerations-31), [Prompt caching](section/gen-ai/agentic-ai-and-new-aws-genai-services.md#prompt-caching) | Thin (prompt caching missing) | Covered |
| Effect of inference parameters (temperature, input/output length) | [Inference parameters](section/gen-ai/genai-introduction.md#inference-parameters) | Covered | Covered |
| RAG and its business applications (Bedrock Knowledge Bases) | [Customisation options](section/gen-ai/foundation-model-applications-and-prompt-engineering.md#customisation-options-general-aws-knowledge), [Knowledge Bases](section/gen-ai/amazon-bedrock.md#knowledge-bases-rag) | Covered | Covered |
| AWS services that store embeddings in vector databases (OpenSearch Service, Aurora, Neptune, RDS for PostgreSQL) | [Vector stores on AWS](section/gen-ai/vector-stores-and-genai-building-blocks.md#vector-stores-on-aws), [Exam guide additions](section/gen-ai/vector-stores-and-genai-building-blocks.md#bedrock-knowledge-bases-vector-stores) | Covered | Covered |
| Cost trade-offs of FM customization (pre-training, fine-tuning, in-context learning, RAG, model distillation) | [Exam guide additions](section/gen-ai/foundation-model-applications-and-prompt-engineering.md#exam-guide-12-additions) | Thin (in-context learning missing) | Covered |
| Role of AI agents and their business applications | [Customisation options](section/gen-ai/foundation-model-applications-and-prompt-engineering.md#customisation-options-general-aws-knowledge), [Business applications of AI agents](section/gen-ai/agentic-ai-and-new-aws-genai-services.md#business-applications-of-ai-agents) | Thin | Covered |

### Task 3.2 · Prompt engineering techniques

| Objective | Covered in | Before | After |
|---|---|---|---|
| Concepts and constructs (context, instruction, negative prompts) | [Prompt engineering](section/gen-ai/foundation-model-applications-and-prompt-engineering.md#prompt-engineering-32) | Covered | Covered |
| Techniques (chain-of-thought, zero-shot, single-shot, few-shot, prompt templates) | [Prompt engineering](section/gen-ai/foundation-model-applications-and-prompt-engineering.md#prompt-engineering-32) | Covered | Covered |
| Benefits and best practices (response quality, experimentation, guardrails, discovery, specificity and concision, using multiple comments) | [Prompt engineering](section/gen-ai/foundation-model-applications-and-prompt-engineering.md#prompt-engineering-32), [Practice set points](section/gen-ai/foundation-model-applications-and-prompt-engineering.md#prompt-engineering-worked-example-from-the-slides) | Covered | Covered |
| Risks and limitations (exposure, poisoning, hijacking, jailbreaking) | [Prompt misuse](section/ai-challenges-and-responsibilities/genai-challenges.md#prompt-misuse) | Covered | Covered |
| Prompt versioning and management strategies with Amazon Bedrock Prompt Management | [Prompt versioning and management](section/gen-ai/agentic-ai-and-new-aws-genai-services.md#prompt-versioning-and-management) | Thin | Covered |

### Task 3.3 · Training and fine-tuning process for FMs

| Objective | Covered in | Before | After |
|---|---|---|---|
| Key elements of training an FM (pre-training, fine-tuning, continuous pre-training, distillation) | [Training and fine-tuning terms](section/gen-ai/foundation-model-applications-and-prompt-engineering.md#training-and-fine-tuning-terms-33-general-aws-knowledge), [Model distillation](section/gen-ai/agentic-ai-and-new-aws-genai-services.md#model-distillation) | Thin (distillation only brief) | Covered |
| Fine-tuning methods (instruction tuning, domain adaptation, transfer learning, continuous pre-training) | [Training and fine-tuning terms](section/gen-ai/foundation-model-applications-and-prompt-engineering.md#training-and-fine-tuning-terms-33-general-aws-knowledge), [Fine-tuning data formats](section/gen-ai/amazon-bedrock.md#fine-tuning-data-formats) | Covered | Covered |
| Preparing data to fine-tune an FM (curation, governance, size, labeling, representativeness, RLHF) | [Fine-tuning data formats](section/gen-ai/amazon-bedrock.md#fine-tuning-data-formats), [RLHF](section/ai-and-ml/ai-and-ml-introduction.md#reinforcement-learning-from-human-feedback-rlhf) | Covered | Covered |

### Task 3.4 · Evaluating FM performance

| Objective | Covered in | Before | After |
|---|---|---|---|
| Approaches to evaluate FM performance (human-in-the-loop, benchmark datasets, Bedrock Model Evaluation) | [Evaluating foundation models](section/gen-ai/foundation-model-applications-and-prompt-engineering.md#evaluating-foundation-models-34-general-aws-knowledge), [Evaluation details](section/gen-ai/amazon-bedrock.md#evaluation-details) | Covered | Covered |
| Metrics to assess FM performance (ROUGE, BLEU, BERTScore, LLM-as-a-judge) | [Evaluating foundation models](section/gen-ai/foundation-model-applications-and-prompt-engineering.md#evaluating-foundation-models-34-general-aws-knowledge), [LLM-as-a-judge](section/gen-ai/agentic-ai-and-new-aws-genai-services.md#llm-as-a-judge) | Thin (LLM-as-a-judge missing) | Covered |
| Whether an FM meets business objectives (productivity, user engagement, task engineering) | [Evaluating foundation models](section/gen-ai/foundation-model-applications-and-prompt-engineering.md#evaluating-foundation-models-34-general-aws-knowledge), [Evaluation details](section/gen-ai/amazon-bedrock.md#evaluation-details) | Covered | Covered |
| Evaluating applications built with FMs (RAG, agents, workflows) | [Evaluating RAG, agents and workflows](section/gen-ai/agentic-ai-and-new-aws-genai-services.md#evaluating-rag-agents-and-workflows) | Missing | Covered |
| Business objective alignment metrics (task completion rate, user satisfaction, cost per interaction) | [Evaluating foundation models](section/gen-ai/foundation-model-applications-and-prompt-engineering.md#evaluating-foundation-models-34-general-aws-knowledge), [Evaluating RAG, agents and workflows](section/gen-ai/agentic-ai-and-new-aws-genai-services.md#evaluating-rag-agents-and-workflows) | Covered | Covered |

## Domain 4 · Guidelines for Responsible AI

### Task 4.1 · Development of responsible AI systems

| Objective | Covered in | Before | After |
|---|---|---|---|
| Features of responsible AI (bias, fairness, inclusivity, robustness, safety, veracity) | [Dimensions of responsible AI](section/ai-challenges-and-responsibilities/responsible-ai.md#dimensions-of-responsible-ai-general-aws-knowledge), [Features of responsible AI](section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#features-of-responsible-ai) | Thin (inclusivity missing) | Covered |
| Tools to identify responsible AI features (Bedrock Guardrails) | [AWS services for responsible AI](section/ai-challenges-and-responsibilities/responsible-ai.md#aws-services-for-responsible-ai), [Guardrails](section/gen-ai/amazon-bedrock.md#guardrails) | Covered | Covered |
| Responsible practices to select a model (environmental considerations, sustainability) | [Responsible model selection](section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#responsible-model-selection-environmental-considerations-and-sustainability) | Missing | Covered |
| Legal risks of working with GenAI (IP infringement claims, biased outputs, loss of customer trust, end user risk, hallucinations) | [Legal risks](section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#legal-risks-of-working-with-generative-ai), [GenAI challenges and risks](section/ai-challenges-and-responsibilities/genai-challenges.md) | Thin | Covered |
| Characteristics of datasets (inclusivity, diversity, curated data sources, balanced datasets) | [Characteristics of datasets](section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#characteristics-of-datasets-for-responsible-ai), [Bias and fairness](section/ai-challenges-and-responsibilities/responsible-ai.md#bias-and-fairness) | Thin | Covered |
| Effects of bias and variance (demographic groups, inaccuracy, overfitting, underfitting) | [Model fit, bias and variance](section/ai-and-ml/ai-and-ml-introduction.md#model-fit-bias-and-variance), [Effects of bias and variance](section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#effects-of-bias-and-variance) | Covered | Covered |
| Tools to detect and monitor bias, trustworthiness and truthfulness (label quality, human audits, subgroup analysis) | [Detecting and monitoring bias](section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#detecting-and-monitoring-bias-trustworthiness-and-truthfulness), [Fairness and bias](section/ai-challenges-and-responsibilities/responsible-ai.md#fairness-and-bias) | Thin | Covered |

### Task 4.2 · Transparent and explainable models

| Objective | Covered in | Before | After |
|---|---|---|---|
| Differences between transparent/explainable models and models that are not | [Transparency and explainability](section/ai-challenges-and-responsibilities/responsible-ai.md#transparency-and-explainability), [Transparent vs not](section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#transparent-and-explainable-vs-not) | Covered | Covered |
| Tools to identify transparent and explainable models (SageMaker Model Cards, Bedrock Model Evaluations, open source models, data, licensing) | [Transparency and explainability](section/ai-challenges-and-responsibilities/responsible-ai.md#transparency-and-explainability), [Tools and factors for transparency](section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#tools-and-factors-for-transparency) | Thin (open source, data, licensing missing) | Covered |
| Trade-offs between model safety and transparency (interpretability and performance) | [Transparency and explainability](section/ai-challenges-and-responsibilities/responsible-ai.md#transparency-and-explainability), [Safety vs transparency](section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#safety-vs-transparency-trade-off) | Covered | Covered |
| Human-centered design for explainable AI (user-feedback mechanisms, AI decision transparency) | [Human-centered design](section/ai-challenges-and-responsibilities/responsible-ai.md#human-centered-design-for-explainable-ai), [Human-centered design](section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#human-centered-design-for-explainable-ai) | Thin | Covered |

## Domain 5 · Security, Compliance, and Governance for AI Solutions

### Task 5.1 · Methods to secure AI systems

| Objective | Covered in | Before | After |
|---|---|---|---|
| AWS services and features to secure AI systems (IAM roles, policies and permissions; encryption; Macie; PrivateLink; shared responsibility model; Bedrock AgentCore Identity; Policy in AgentCore; Bedrock Guardrails) | [Securing AI systems](section/aws-security-services/security-compliance-and-governance.md#securing-ai-systems), [Securing agents](section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#securing-agents-agentcore-identity-and-policy-in-agentcore) | Thin (AgentCore Identity and Policy missing) | Covered |
| Source citation and documenting data origins (data lineage, data cataloging, SageMaker Model Cards) | [Governance](section/aws-security-services/security-compliance-and-governance.md#governance), [Governance strategies](section/aws-security-services/security-compliance-and-governance.md#governance-strategies), [Source citation](section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#source-citation-and-documenting-data-origins) | Covered | Covered |
| Secure data engineering (data quality, privacy-enhancing technologies, data access control, data integrity) | [Secure data engineering](section/aws-security-services/security-compliance-and-governance.md#secure-data-engineering) | Covered | Covered |
| Security and privacy considerations (application security, threat detection, vulnerability management, infrastructure protection, prompt injection, encryption, data leakage prevention, output filtering and validation, audit trails and logging for AI interactions, toxicity) | [Generative AI security risks](section/aws-security-services/security-compliance-and-governance.md#generative-ai-security-risks), [Other features and monitoring](section/gen-ai/amazon-bedrock.md#other-features-and-monitoring), [Security and privacy considerations](section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#security-and-privacy-considerations) | Covered | Covered |
| Hallucination detection methods and grounding techniques (RAG grounding, output validation, confidence scoring) | [Hallucinations and toxicity](section/ai-challenges-and-responsibilities/responsible-ai.md#hallucinations-and-toxicity), [Hallucination detection and grounding](section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#hallucination-detection-and-grounding) | Thin (confidence scoring missing) | Covered |

### Task 5.2 · Governance and compliance regulations

| Objective | Covered in | Before | After |
|---|---|---|---|
| AWS services and features for governance and compliance (AWS Config, Amazon Inspector, AWS Artifact, AWS CloudTrail, AWS Trusted Advisor) | [Security services](section/aws-security-services/security-compliance-and-governance.md#security-services), [Security service details](section/aws-security-services/security-compliance-and-governance.md#security-service-details) | Covered | Covered |
| Data governance strategies (lifecycles, logging, residency, monitoring, observation, retention) | [Governance and compliance](section/aws-security-services/security-compliance-and-governance.md#governance-and-compliance), [Governance strategies](section/aws-security-services/security-compliance-and-governance.md#governance-strategies) | Covered | Covered |
| Processes to follow governance protocols (policies, review cadence, review strategies, frameworks such as the Generative AI Security Scoping Matrix, transparency standards, team training) | [Governance strategies](section/aws-security-services/security-compliance-and-governance.md#governance-strategies), [Generative AI Security Scoping Matrix](section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#generative-ai-security-scoping-matrix) | Thin (Scoping Matrix missing) | Covered |

## In-scope AWS services

From guide 1.2 (the list is non-exhaustive).

| Category | Services |
|---|---|
| Analytics | AWS Data Exchange, Amazon EMR, AWS Glue, AWS Glue DataBrew, AWS Lake Formation, Amazon OpenSearch Service, **Amazon Quick**, Amazon Redshift |
| Cloud Financial Management | AWS Budgets, AWS Cost Explorer |
| Compute | Amazon EC2, AWS Lambda |
| Containers | Amazon ECS, Amazon EKS |
| Database | Amazon Aurora, Amazon DocumentDB (with MongoDB compatibility), Amazon DynamoDB, Amazon ElastiCache, Amazon Neptune, Amazon RDS |
| Developer Tools | **Kiro**, **Strands Agents** |
| Machine Learning | Amazon Bedrock, **Amazon Bedrock AgentCore**, Amazon Comprehend, Amazon Lex, **Amazon Nova**, Amazon Personalize, Amazon Polly, Amazon Rekognition, Amazon SageMaker AI, Amazon SageMaker JumpStart, Amazon Textract, Amazon Transcribe, Amazon Translate, **AWS Transform** |
| Management and Governance | AWS CloudTrail, Amazon CloudWatch, AWS Config, AWS Trusted Advisor, AWS Well-Architected Tool |
| Networking and Content Delivery | Amazon CloudFront, Amazon VPC |
| Security, Identity, and Compliance | AWS Artifact, IAM, Amazon Inspector, AWS KMS, Amazon Macie, AWS Secrets Manager |
| Storage | Amazon S3, Amazon S3 Glacier |

## Out-of-scope AWS services

From guide 1.2 (the list is non-exhaustive; services entirely unrelated to the role are excluded from it).

| Category | Services |
|---|---|
| Analytics | AWS Clean Rooms, Amazon CloudSearch, Amazon MSK |
| Application Integration | Amazon AppFlow, Amazon MQ, Amazon SWF |
| Business Applications | Amazon SES, AWS Supply Chain, AWS Wickr |
| Cloud Financial Management | AWS Application Cost Profiler, AWS Billing Conductor |
| Compute | AWS Elastic Beanstalk, EC2 Image Builder, Amazon Lightsail |
| Containers | Red Hat OpenShift Service on AWS (ROSA) |
| Customer Enablement | AWS Managed Services (AMS), AWS re:Post Private, AWS Support |
| Database | Amazon Keyspaces (for Apache Cassandra), Amazon Timestream |
| Developer Tools | AWS AppConfig, AWS Application Composer, AWS CloudShell, AWS Fault Injection Service, AWS X-Ray |
| End User Computing | Amazon AppStream 2.0, Amazon WorkSpaces, Amazon WorkSpaces Thin Client, Amazon WorkSpaces Secure Browser |
| Frontend Web and Mobile | AWS Amplify, AWS Device Farm, Amazon Location Service |
| Internet of Things | AWS IoT Core, AWS IoT Device Defender, AWS IoT Device Management, AWS IoT FleetWise, FreeRTOS, AWS IoT Greengrass, AWS IoT SiteWise, AWS IoT TwinMaker |
| Machine Learning | AWS HealthImaging, AWS HealthOmics |
| Management and Governance | AWS Control Tower, AWS Health Dashboard, AWS Launch Wizard, AWS License Manager, Amazon Managed Grafana, Amazon Managed Service for Prometheus, AWS Resilience Hub, AWS Resource Explorer, AWS Resource Groups, AWS Systems Manager Incident Manager, AWS Service Catalog, Service Quotas, AWS Telco Network Builder, AWS User Notifications |
| Media | AWS Elemental MediaConnect, MediaConvert, MediaLive, MediaPackage, MediaTailor, Amazon IVS |
| Migration and Transfer | AWS Application Discovery Service, AWS Application Migration Service, AWS DMS, AWS DataSync, AWS Mainframe Modernization, AWS Migration Hub, AWS Transfer Family |
| Networking and Content Delivery | AWS Cloud Map, AWS Direct Connect, AWS Global Accelerator, Amazon Route 53, Amazon Route 53 Application Recovery Controller, Amazon VPC IPAM |
| Security, Identity, and Compliance | AWS Certificate Manager, AWS CloudHSM, Amazon Cognito, Amazon Detective, AWS Directory Service, AWS Firewall Manager, **Amazon GuardDuty**, AWS Payment Cryptography, AWS Private CA, AWS RAM, AWS Security Hub, Amazon Security Lake, AWS Shield, AWS Signer, Amazon Verified Permissions, AWS WAF |
| Storage | AWS Backup, AWS Elastic Disaster Recovery |

Notes on services in this repository that are in neither list: Amazon Forecast, Amazon Kendra, Amazon Fraud Detector, Amazon A2I, Amazon Q. They can still appear as background, but guide 1.2 does not list them. Amazon GuardDuty and Amazon MSK are mentioned in older notes but are out of scope.

## Practice

- [Mock exam 2](practice-exam/mock-exam-2.md) with [answers](practice-exam/mock-exam-2-answers.md)
- [Practice tests](practice-exam/tests.md), including the former domain drills, which focused on items that were thin or missing

## More topics from practice sets

Topics raised by the three practice-question PDFs and where they are covered now:

| Topic | Where covered |
|---|---|
| Transfer learning; vision tasks (classification, object detection, segmentation) | [Practice set points](section/ai-and-ml/ai-and-ml-introduction.md#exam-style-points-from-practice-sets) |
| Context window, Amazon Q Developer code references, runtime latency metric | [Practice set points](section/gen-ai/genai-introduction.md#exam-style-points-from-practice-sets) |
| Ground Truth Plus, SageMaker Neo, Model Governance, inference option choice | [Practice set points](section/sagemaker/aws-sagemaker.md#exam-style-points-from-practice-sets) |
| Multilingual call analytics pipeline, Transcribe custom language models | [Practice set points](section/aws-managed-ai-services/aws-managed-ai-services.md#exam-style-points-from-practice-sets) |
| Prompt templates, few-shot classification, consistency, overhead of prompting | [Practice set points](section/gen-ai/foundation-model-applications-and-prompt-engineering.md#exam-style-points-from-practice-sets) |
| Partial dependence plots, bias in generated images, RAG and responsible AI | [Practice set points](section/ai-challenges-and-responsibilities/responsible-ai.md#exam-style-points-from-practice-sets) |
| KMS permissions for Bedrock, PrivateLink, CloudTrail, Artifact notifications | [Practice set points](section/aws-security-services/security-compliance-and-governance.md#exam-style-points-from-practice-sets) |
| Bedrock agents, pricing, customisation trade-offs | [Practice set points](section/gen-ai/amazon-bedrock.md#exam-style-points-from-practice-sets) |
| Multimodal embedding models | [Practice set points](section/gen-ai/vector-stores-and-genai-building-blocks.md#exam-style-points-from-practice-sets) |
| Prompt attack mitigation with prompt templates | [Practice set points](section/ai-challenges-and-responsibilities/genai-challenges.md#exam-style-points-from-practice-sets) |

## Topics checked after an external review

The external review listed topics it believed had no mentions. Most were already covered elsewhere in the notes; the table shows where each is covered now.

| Topic | Where covered | Status now |
|---|---|---|
| Bedrock Agents | [Bedrock Agents recap](section/gen-ai/amazon-bedrock.md#bedrock-agents-recap), [Agentic AI](section/gen-ai/agentic-ai-and-new-aws-genai-services.md#agentic-ai) | Covered (recap added) |
| Vector database options (Aurora/pgvector, Neptune, and others) | [Vector stores on AWS](section/gen-ai/vector-stores-and-genai-building-blocks.md#vector-stores-on-aws) | Covered |
| Amazon Titan and Amazon Nova | [Amazon Titan and Amazon Nova](section/gen-ai/amazon-bedrock.md#amazon-titan-and-amazon-nova), [Amazon Nova](section/gen-ai/agentic-ai-and-new-aws-genai-services.md#amazon-nova) | Covered (recap added) |
| AWS Audit Manager | [Governance and compliance](section/aws-security-services/security-compliance-and-governance.md), [Audit Manager recap](section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#audit-manager-recap) | Covered (recap added) |
| Legal and copyright risk | [Legal risks of GenAI](section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#legal-risks-of-working-with-generative-ai), [Legal and copyright risk in more depth](section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#legal-and-copyright-risk-in-more-depth), [GenAI challenges](section/ai-challenges-and-responsibilities/genai-challenges.md) | Covered (detail added) |
| Data cards vs model cards | [Data cards vs model cards](section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#data-cards-vs-model-cards) | Added (was missing) |
| Sustainability | [Sustainability](section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#responsible-model-selection-environmental-considerations-and-sustainability) | Covered |
| Study plan, labs, exam logistics | [Study plan, hands-on labs and exam logistics](study-plan-labs-and-logistics.md) | Added |
| Service availability | [Service availability](cheat-sheet.md#service-availability), [Service status flags](section/aws-managed-ai-services/aws-managed-ai-services.md#service-status-flags) | Added |

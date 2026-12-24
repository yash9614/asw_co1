# 14 · Exam Guide Coverage Map

**Iteration 4.** Maps every task statement and objective of the official [AWS Certified AI Practitioner (AIF-C01) exam guide](https://docs.aws.amazon.com/pdfs/aws-certification/latest/ai-practitioner-01/ai-practitioner-01.pdf), **version 1.2, published October 29, 2026** (change history: 1.0 on March 26, 2026; 1.1 on April 30, 2026; 1.2 on October 29, 2026), to the notes in this repository. Objectives are paraphrased; the examples in brackets are the guide's own examples, shortened.

**Status key**

- **Covered:** explained well enough to answer exam questions.
- **Thin:** mentioned briefly or only partly.
- **Missing:** not in the notes.

"Before" is the status after iteration 3. "After" is the status after the iteration 4 additions. Items that were thin or missing were filled in sections marked "Iteration 4", mainly in [15](15-agentic-ai-and-new-aws-genai-services.md) and [16](16-responsible-ai-security-governance-additions.md).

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
| Define basic AI terms (AI, ML, deep learning, neural networks, computer vision, NLP, model, algorithm, training and inferencing, bias, fairness, fit, LLM, GenAI, agentic AI) | [01 · Key terms](01-ai-ml-fundamentals.md#key-terms), [01 · Iteration 4](01-ai-ml-fundamentals.md#iteration-4--additions-from-exam-guide-12), [15 · Agentic AI](15-agentic-ai-and-new-aws-genai-services.md#agentic-ai) | Thin (agentic AI missing) | Covered |
| Similarities and differences between AI, ML, GenAI, deep learning and agentic AI | [01 · Key terms](01-ai-ml-fundamentals.md#key-terms), [15 · Agentic AI](15-agentic-ai-and-new-aws-genai-services.md#agentic-ai) | Thin | Covered |
| Types of inferencing (batch, real-time, asynchronous, serverless) | [01 · Inferencing types](01-ai-ml-fundamentals.md#inferencing-types), [03 · Deployment and inference options](03-sagemaker.md#deployment-and-inference-options) | Covered | Covered |
| Types of data (labeled/unlabeled, tabular, time-series, image, text, structured/unstructured) | [01 · Types of data](01-ai-ml-fundamentals.md#types-of-data) | Covered | Covered |
| Types of AI/ML learning (supervised, unsupervised, reinforcement learning) | [01 · Learning types](01-ai-ml-fundamentals.md#learning-types) | Covered | Covered |

### Task 1.2 · Identify practical use cases for AI

| Objective | Covered in | Before | After |
|---|---|---|---|
| Where AI/ML provides value (assist decisions, scalability, automation) | [01 · When not to use ML](01-ai-ml-fundamentals.md#when-not-to-use-ml-anti-patterns), [04 · Why managed AI services](04-aws-ai-services.md#why-managed-ai-services) | Covered | Covered |
| When AI/ML is not appropriate (cost-benefit, specific outcome needed instead of a prediction) | [01 · When not to use ML](01-ai-ml-fundamentals.md#when-not-to-use-ml-anti-patterns), [01 · Iteration 4](01-ai-ml-fundamentals.md#iteration-4--additions-from-exam-guide-12) | Thin | Covered |
| Appropriate techniques for use cases (regression, classification, clustering) | [01 · Learning types](01-ai-ml-fundamentals.md#learning-types) | Covered | Covered |
| Real-world AI applications (computer vision, NLP, speech recognition, recommendation systems, fraud detection, forecasting, knowledge bases, agentic AI) | [04 · Which service for which use case](04-aws-ai-services.md#which-service-for-which-use-case), [15 · Business applications of AI agents](15-agentic-ai-and-new-aws-genai-services.md#business-applications-of-ai-agents) | Thin (agentic AI missing) | Covered |
| Capabilities of AWS managed AI/ML services (SageMaker AI, Transcribe, Translate, Comprehend, Lex, Polly) | [04 · AWS AI services](04-aws-ai-services.md), [03 · Amazon SageMaker](03-sagemaker.md) | Covered | Covered |
| When traditional ML models or foundation models are appropriate (regulatory concerns, explainability, operational constraints) | [01 · Iteration 4](01-ai-ml-fundamentals.md#iteration-4--additions-from-exam-guide-12) | Missing | Covered |

### Task 1.3 · Describe the AI/ML development lifecycle

| Objective | Covered in | Before | After |
|---|---|---|---|
| Components of an AI/ML pipeline | [01 · ML development lifecycle](01-ai-ml-fundamentals.md#ml-development-lifecycle), [03 · Pipelines steps](03-sagemaker.md#pipelines-steps) | Covered | Covered |
| Sources of FM models (open source pre-trained models, training custom models) | [01 · ML development lifecycle](01-ai-ml-fundamentals.md#ml-development-lifecycle) | Covered | Covered |
| Methods to use a model in production (managed API service, self-hosted API) | [01 · ML development lifecycle](01-ai-ml-fundamentals.md#ml-development-lifecycle) | Covered | Covered |
| AWS services and features for each stage of an AI/ML pipeline (Amazon Bedrock, Amazon Quick, Kiro, SageMaker AI) | [03 · Iteration 4](03-sagemaker.md#iteration-4--naming-and-pipeline-services), [15 · AWS services](15-agentic-ai-and-new-aws-genai-services.md#aws-services-for-agentic-and-generative-ai-guide-12) | Thin (Quick and Kiro missing) | Covered |
| MLOps concepts (experimentation, repeatable processes, scalable systems, technical debt, production readiness, monitoring, re-training) | [01 · ML development lifecycle](01-ai-ml-fundamentals.md#ml-development-lifecycle), [07 · MLOps](07-security-compliance-governance.md#mlops) | Covered | Covered |
| Model performance metrics (accuracy, precision, recall, F1) and business metrics (cost per user, development costs, customer feedback, ROI) | [01 · Evaluation metrics](01-ai-ml-fundamentals.md#evaluation-metrics) | Covered | Covered |

## Domain 2 · Fundamentals of GenAI

### Task 2.1 · Explain the basic concepts of generative AI

| Objective | Covered in | Before | After |
|---|---|---|---|
| Foundational GenAI concepts (tokens, chunking, embeddings, vectors, prompt engineering, transformer LLMs, FMs, multi-modal models, diffusion models) | [02 · Core concepts](02-generative-ai-fundamentals.md#core-concepts), [10 · Tokens, embeddings and context windows](10-vector-stores-and-genai-building-blocks.md#tokens-embeddings-and-context-windows), [01 · Transformers, diffusion models and GANs](01-ai-ml-fundamentals.md#transformers-diffusion-models-and-gans), [09 · RAG details](09-amazon-bedrock.md#rag-details) | Covered | Covered |
| Use cases for GenAI models (image, video and audio generation, summarization, AI assistants, translation, code generation, customer service agents, search, recommendation engines) | [02 · Capabilities and limitations](02-generative-ai-fundamentals.md#capabilities-and-limitations), [15 · Amazon Nova](15-agentic-ai-and-new-aws-genai-services.md#amazon-nova) | Covered | Covered |
| The FM lifecycle (data selection, model selection, pre-training, fine-tuning, evaluation, deployment, feedback) | [05 · Training and fine-tuning terms](05-foundation-model-applications.md#training-and-fine-tuning-terms-33-general-aws-knowledge), [02 · How LLMs generate text](02-generative-ai-fundamentals.md#how-llms-generate-text) | Covered | Covered |
| Token-based pricing and its effect on cost and performance for inference | [02 · Pricing models](02-generative-ai-fundamentals.md#pricing-models-general-aws-knowledge), [15 · Token-based pricing](15-agentic-ai-and-new-aws-genai-services.md#token-based-pricing) | Thin | Covered |
| The role of context engineering in FM applications | [15 · Context engineering](15-agentic-ai-and-new-aws-genai-services.md#context-engineering) | Missing | Covered |
| Foundational agentic AI concepts (multi-agent system patterns, MCP, multi-agent communication patterns, memory management, tool usage, workflow orchestration) | [15 · Core agentic concepts](15-agentic-ai-and-new-aws-genai-services.md#core-agentic-concepts-named-in-the-exam-guide) | Missing | Covered |

### Task 2.2 · Capabilities and limitations of GenAI for business problems

| Objective | Covered in | Before | After |
|---|---|---|---|
| Advantages of GenAI (adaptability, responsiveness, conversational capabilities, content generation) | [02 · Capabilities and challenges](02-generative-ai-fundamentals.md#capabilities-and-challenges-of-generative-ai) | Covered | Covered |
| Disadvantages of GenAI (hallucinations, interpretability, inaccuracy, nondeterminism) | [02 · Capabilities and limitations](02-generative-ai-fundamentals.md#capabilities-and-limitations), [12 · GenAI challenges and risks](12-genai-challenges-and-risks.md) | Covered | Covered |
| Factors when selecting GenAI models (model types, performance, capabilities, constraints, compliance, cost, latency, complexity) | [09 · Model choice factors](09-amazon-bedrock.md#model-choice-factors), [05 · Design considerations](05-foundation-model-applications.md#design-considerations-31) | Covered | Covered |
| Business value and metrics for GenAI applications (cross-domain performance, ROI, efficiency, conversion rate, ARPU, accuracy, customer lifetime value) | [01 · Evaluation metrics](01-ai-ml-fundamentals.md#evaluation-metrics), [02 · Iteration 4](02-generative-ai-fundamentals.md#iteration-4--additions-from-exam-guide-12) | Thin (customer lifetime value missing) | Covered |

### Task 2.3 · AWS infrastructure and technologies for building GenAI applications

| Objective | Covered in | Before | After |
|---|---|---|---|
| AWS services and features to develop GenAI applications (Bedrock, SageMaker AI, SageMaker JumpStart, Amazon Quick, Kiro, Strands Agents, Bedrock AgentCore) | [02 · AWS generative AI services](02-generative-ai-fundamentals.md#aws-generative-ai-services), [15 · AWS services](15-agentic-ai-and-new-aws-genai-services.md#aws-services-for-agentic-and-generative-ai-guide-12) | Thin (Quick, Kiro, Strands, AgentCore missing) | Covered |
| Advantages of using AWS GenAI services (accessibility, lower barrier to entry, efficiency, cost-effectiveness, speed to market, meeting business objectives) | [15 · Why AWS for generative AI](15-agentic-ai-and-new-aws-genai-services.md#why-aws-for-generative-ai), [04 · Why managed AI services](04-aws-ai-services.md#why-managed-ai-services) | Thin | Covered |
| Benefits of AWS infrastructure for GenAI applications (security, compliance, responsibility, safety) | [15 · Why AWS for generative AI](15-agentic-ai-and-new-aws-genai-services.md#why-aws-for-generative-ai), [07 · Shared responsibility](07-security-compliance-governance.md#shared-responsibility-for-ai) | Thin | Covered |
| Cost trade-offs of AWS GenAI services (responsiveness, availability, redundancy, performance, regional coverage, token-based pricing, provisioned throughput, custom models) | [02 · Pricing models](02-generative-ai-fundamentals.md#pricing-models-general-aws-knowledge), [09 · Throughput and pricing](09-amazon-bedrock.md#throughput-and-pricing), [15 · Why AWS for generative AI](15-agentic-ai-and-new-aws-genai-services.md#why-aws-for-generative-ai) | Thin | Covered |

## Domain 3 · Applications of Foundation Models

### Task 3.1 · Design considerations for FM applications

| Objective | Covered in | Before | After |
|---|---|---|---|
| FM selection criteria (cost, modality, latency, multi-lingual, model size, complexity, customization, input/output length, prompt caching) | [05 · Design considerations](05-foundation-model-applications.md#design-considerations-31), [15 · Prompt caching](15-agentic-ai-and-new-aws-genai-services.md#prompt-caching) | Thin (prompt caching missing) | Covered |
| Effect of inference parameters (temperature, input/output length) | [02 · Inference parameters](02-generative-ai-fundamentals.md#inference-parameters) | Covered | Covered |
| RAG and its business applications (Bedrock Knowledge Bases) | [05 · Customisation options](05-foundation-model-applications.md#customisation-options-general-aws-knowledge), [09 · Knowledge Bases](09-amazon-bedrock.md#knowledge-bases-rag) | Covered | Covered |
| AWS services that store embeddings in vector databases (OpenSearch Service, Aurora, Neptune, RDS for PostgreSQL) | [10 · Vector stores on AWS](10-vector-stores-and-genai-building-blocks.md#vector-stores-on-aws), [10 · Iteration 4](10-vector-stores-and-genai-building-blocks.md#iteration-4--bedrock-knowledge-bases-vector-stores) | Covered | Covered |
| Cost trade-offs of FM customization (pre-training, fine-tuning, in-context learning, RAG, model distillation) | [05 · Iteration 4](05-foundation-model-applications.md#iteration-4--additions-from-exam-guide-12) | Thin (in-context learning missing) | Covered |
| Role of AI agents and their business applications | [05 · Customisation options](05-foundation-model-applications.md#customisation-options-general-aws-knowledge), [15 · Business applications of AI agents](15-agentic-ai-and-new-aws-genai-services.md#business-applications-of-ai-agents) | Thin | Covered |

### Task 3.2 · Prompt engineering techniques

| Objective | Covered in | Before | After |
|---|---|---|---|
| Concepts and constructs (context, instruction, negative prompts) | [05 · Prompt engineering](05-foundation-model-applications.md#prompt-engineering-32) | Covered | Covered |
| Techniques (chain-of-thought, zero-shot, single-shot, few-shot, prompt templates) | [05 · Prompt engineering](05-foundation-model-applications.md#prompt-engineering-32) | Covered | Covered |
| Benefits and best practices (response quality, experimentation, guardrails, discovery, specificity and concision, using multiple comments) | [05 · Prompt engineering](05-foundation-model-applications.md#prompt-engineering-32), [05 · Iteration 2](05-foundation-model-applications.md#iteration-2--prompt-engineering-detail-from-the-slides) | Covered | Covered |
| Risks and limitations (exposure, poisoning, hijacking, jailbreaking) | [12 · Prompt misuse](12-genai-challenges-and-risks.md#prompt-misuse) | Covered | Covered |
| Prompt versioning and management strategies with Amazon Bedrock Prompt Management | [15 · Prompt versioning and management](15-agentic-ai-and-new-aws-genai-services.md#prompt-versioning-and-management) | Thin | Covered |

### Task 3.3 · Training and fine-tuning process for FMs

| Objective | Covered in | Before | After |
|---|---|---|---|
| Key elements of training an FM (pre-training, fine-tuning, continuous pre-training, distillation) | [05 · Training and fine-tuning terms](05-foundation-model-applications.md#training-and-fine-tuning-terms-33-general-aws-knowledge), [15 · Model distillation](15-agentic-ai-and-new-aws-genai-services.md#model-distillation) | Thin (distillation only brief) | Covered |
| Fine-tuning methods (instruction tuning, domain adaptation, transfer learning, continuous pre-training) | [05 · Training and fine-tuning terms](05-foundation-model-applications.md#training-and-fine-tuning-terms-33-general-aws-knowledge), [09 · Fine-tuning data formats](09-amazon-bedrock.md#fine-tuning-data-formats) | Covered | Covered |
| Preparing data to fine-tune an FM (curation, governance, size, labeling, representativeness, RLHF) | [09 · Fine-tuning data formats](09-amazon-bedrock.md#fine-tuning-data-formats), [01 · RLHF](01-ai-ml-fundamentals.md#reinforcement-learning-from-human-feedback-rlhf) | Covered | Covered |

### Task 3.4 · Evaluating FM performance

| Objective | Covered in | Before | After |
|---|---|---|---|
| Approaches to evaluate FM performance (human-in-the-loop, benchmark datasets, Bedrock Model Evaluation) | [05 · Evaluating foundation models](05-foundation-model-applications.md#evaluating-foundation-models-34-general-aws-knowledge), [09 · Evaluation details](09-amazon-bedrock.md#evaluation-details) | Covered | Covered |
| Metrics to assess FM performance (ROUGE, BLEU, BERTScore, LLM-as-a-judge) | [05 · Evaluating foundation models](05-foundation-model-applications.md#evaluating-foundation-models-34-general-aws-knowledge), [15 · LLM-as-a-judge](15-agentic-ai-and-new-aws-genai-services.md#llm-as-a-judge) | Thin (LLM-as-a-judge missing) | Covered |
| Whether an FM meets business objectives (productivity, user engagement, task engineering) | [05 · Evaluating foundation models](05-foundation-model-applications.md#evaluating-foundation-models-34-general-aws-knowledge), [09 · Evaluation details](09-amazon-bedrock.md#evaluation-details) | Covered | Covered |
| Evaluating applications built with FMs (RAG, agents, workflows) | [15 · Evaluating RAG, agents and workflows](15-agentic-ai-and-new-aws-genai-services.md#evaluating-rag-agents-and-workflows) | Missing | Covered |
| Business objective alignment metrics (task completion rate, user satisfaction, cost per interaction) | [05 · Evaluating foundation models](05-foundation-model-applications.md#evaluating-foundation-models-34-general-aws-knowledge), [15 · Evaluating RAG, agents and workflows](15-agentic-ai-and-new-aws-genai-services.md#evaluating-rag-agents-and-workflows) | Covered | Covered |

## Domain 4 · Guidelines for Responsible AI

### Task 4.1 · Development of responsible AI systems

| Objective | Covered in | Before | After |
|---|---|---|---|
| Features of responsible AI (bias, fairness, inclusivity, robustness, safety, veracity) | [06 · Dimensions of responsible AI](06-responsible-ai.md#dimensions-of-responsible-ai-general-aws-knowledge), [16 · Features of responsible AI](16-responsible-ai-security-governance-additions.md#features-of-responsible-ai) | Thin (inclusivity missing) | Covered |
| Tools to identify responsible AI features (Bedrock Guardrails) | [06 · AWS services for responsible AI](06-responsible-ai.md#aws-services-for-responsible-ai), [09 · Guardrails](09-amazon-bedrock.md#guardrails) | Covered | Covered |
| Responsible practices to select a model (environmental considerations, sustainability) | [16 · Responsible model selection](16-responsible-ai-security-governance-additions.md#responsible-model-selection-environmental-considerations-and-sustainability) | Missing | Covered |
| Legal risks of working with GenAI (IP infringement claims, biased outputs, loss of customer trust, end user risk, hallucinations) | [16 · Legal risks](16-responsible-ai-security-governance-additions.md#legal-risks-of-working-with-generative-ai), [12 · GenAI challenges and risks](12-genai-challenges-and-risks.md) | Thin | Covered |
| Characteristics of datasets (inclusivity, diversity, curated data sources, balanced datasets) | [16 · Characteristics of datasets](16-responsible-ai-security-governance-additions.md#characteristics-of-datasets-for-responsible-ai), [06 · Bias and fairness](06-responsible-ai.md#bias-and-fairness) | Thin | Covered |
| Effects of bias and variance (demographic groups, inaccuracy, overfitting, underfitting) | [01 · Model fit, bias and variance](01-ai-ml-fundamentals.md#model-fit-bias-and-variance), [16 · Effects of bias and variance](16-responsible-ai-security-governance-additions.md#effects-of-bias-and-variance) | Covered | Covered |
| Tools to detect and monitor bias, trustworthiness and truthfulness (label quality, human audits, subgroup analysis) | [16 · Detecting and monitoring bias](16-responsible-ai-security-governance-additions.md#detecting-and-monitoring-bias-trustworthiness-and-truthfulness), [06 · Fairness and bias](06-responsible-ai.md#fairness-and-bias) | Thin | Covered |

### Task 4.2 · Transparent and explainable models

| Objective | Covered in | Before | After |
|---|---|---|---|
| Differences between transparent/explainable models and models that are not | [06 · Transparency and explainability](06-responsible-ai.md#transparency-and-explainability), [16 · Transparent vs not](16-responsible-ai-security-governance-additions.md#transparent-and-explainable-vs-not) | Covered | Covered |
| Tools to identify transparent and explainable models (SageMaker Model Cards, Bedrock Model Evaluations, open source models, data, licensing) | [06 · Transparency and explainability](06-responsible-ai.md#transparency-and-explainability), [16 · Tools and factors for transparency](16-responsible-ai-security-governance-additions.md#tools-and-factors-for-transparency) | Thin (open source, data, licensing missing) | Covered |
| Trade-offs between model safety and transparency (interpretability and performance) | [06 · Transparency and explainability](06-responsible-ai.md#transparency-and-explainability), [16 · Safety vs transparency](16-responsible-ai-security-governance-additions.md#safety-vs-transparency-trade-off) | Covered | Covered |
| Human-centered design for explainable AI (user-feedback mechanisms, AI decision transparency) | [06 · Human-centered design](06-responsible-ai.md#human-centered-design-for-explainable-ai), [16 · Human-centered design](16-responsible-ai-security-governance-additions.md#human-centered-design-for-explainable-ai) | Thin | Covered |

## Domain 5 · Security, Compliance, and Governance for AI Solutions

### Task 5.1 · Methods to secure AI systems

| Objective | Covered in | Before | After |
|---|---|---|---|
| AWS services and features to secure AI systems (IAM roles, policies and permissions; encryption; Macie; PrivateLink; shared responsibility model; Bedrock AgentCore Identity; Policy in AgentCore; Bedrock Guardrails) | [07 · Securing AI systems](07-security-compliance-governance.md#securing-ai-systems), [16 · Securing agents](16-responsible-ai-security-governance-additions.md#securing-agents-agentcore-identity-and-policy-in-agentcore) | Thin (AgentCore Identity and Policy missing) | Covered |
| Source citation and documenting data origins (data lineage, data cataloging, SageMaker Model Cards) | [07 · Governance](07-security-compliance-governance.md#governance), [07 · Governance strategies](07-security-compliance-governance.md#governance-strategies), [16 · Source citation](16-responsible-ai-security-governance-additions.md#source-citation-and-documenting-data-origins) | Covered | Covered |
| Secure data engineering (data quality, privacy-enhancing technologies, data access control, data integrity) | [07 · Secure data engineering](07-security-compliance-governance.md#secure-data-engineering) | Covered | Covered |
| Security and privacy considerations (application security, threat detection, vulnerability management, infrastructure protection, prompt injection, encryption, data leakage prevention, output filtering and validation, audit trails and logging for AI interactions, toxicity) | [07 · Generative AI security risks](07-security-compliance-governance.md#generative-ai-security-risks), [09 · Other features and monitoring](09-amazon-bedrock.md#other-features-and-monitoring), [16 · Security and privacy considerations](16-responsible-ai-security-governance-additions.md#security-and-privacy-considerations) | Covered | Covered |
| Hallucination detection methods and grounding techniques (RAG grounding, output validation, confidence scoring) | [06 · Hallucinations and toxicity](06-responsible-ai.md#hallucinations-and-toxicity), [16 · Hallucination detection and grounding](16-responsible-ai-security-governance-additions.md#hallucination-detection-and-grounding) | Thin (confidence scoring missing) | Covered |

### Task 5.2 · Governance and compliance regulations

| Objective | Covered in | Before | After |
|---|---|---|---|
| AWS services and features for governance and compliance (AWS Config, Amazon Inspector, AWS Artifact, AWS CloudTrail, AWS Trusted Advisor) | [07 · Security services](07-security-compliance-governance.md#security-services), [07 · Security service details](07-security-compliance-governance.md#security-service-details) | Covered | Covered |
| Data governance strategies (lifecycles, logging, residency, monitoring, observation, retention) | [07 · Governance and compliance](07-security-compliance-governance.md#governance-and-compliance), [07 · Governance strategies](07-security-compliance-governance.md#governance-strategies) | Covered | Covered |
| Processes to follow governance protocols (policies, review cadence, review strategies, frameworks such as the Generative AI Security Scoping Matrix, transparency standards, team training) | [07 · Governance strategies](07-security-compliance-governance.md#governance-strategies), [16 · Generative AI Security Scoping Matrix](16-responsible-ai-security-governance-additions.md#generative-ai-security-scoping-matrix) | Thin (Scoping Matrix missing) | Covered |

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

- [Mock exam 2](../practice/mock-exam-2.md) with [answers](../practice/mock-exam-2-answers.md)
- [Domain drills](../practice/domain-drills.md) focused on items that were thin or missing

## Iteration 6 additions

Topics raised by the three practice-question PDFs and where they are covered now:

| Topic | Where covered |
|---|---|
| Transfer learning; vision tasks (classification, object detection, segmentation) | [01 · Iteration 6](01-ai-ml-fundamentals.md#iteration-6-from-the-practice-sets) |
| Context window, Amazon Q Developer code references, runtime latency metric | [02 · Iteration 6](02-generative-ai-fundamentals.md#iteration-6-from-the-practice-sets) |
| Ground Truth Plus, SageMaker Neo, Model Governance, inference option choice | [03 · Iteration 6](03-sagemaker.md#iteration-6-from-the-practice-sets) |
| Multilingual call analytics pipeline, Transcribe custom language models | [04 · Iteration 6](04-aws-ai-services.md#iteration-6-from-the-practice-sets) |
| Prompt templates, few-shot classification, consistency, overhead of prompting | [05 · Iteration 6](05-foundation-model-applications.md#iteration-6-from-the-practice-sets) |
| Partial dependence plots, bias in generated images, RAG and responsible AI | [06 · Iteration 6](06-responsible-ai.md#iteration-6-from-the-practice-sets) |
| KMS permissions for Bedrock, PrivateLink, CloudTrail, Artifact notifications | [07 · Iteration 6](07-security-compliance-governance.md#iteration-6-from-the-practice-sets) |
| Bedrock agents, pricing, customisation trade-offs | [09 · Iteration 6](09-amazon-bedrock.md#iteration-6-from-the-practice-sets) |
| Multimodal embedding models | [10 · Iteration 6](10-vector-stores-and-genai-building-blocks.md#iteration-6-from-the-practice-sets) |
| Prompt attack mitigation with prompt templates | [12 · Iteration 6](12-genai-challenges-and-risks.md#iteration-6-from-the-practice-sets) |

## Iteration 8 review follow-up

The external review listed topics it believed had no mentions. Most were already covered by earlier iterations; the table shows where each is covered now.

| Topic | Where covered | Status after iteration 8 |
|---|---|---|
| Bedrock Agents | [09 · Bedrock Agents recap](09-amazon-bedrock.md#bedrock-agents-recap), [15 · Agentic AI](15-agentic-ai-and-new-aws-genai-services.md#agentic-ai) | Covered (recap added) |
| Vector database options (Aurora/pgvector, Neptune, and others) | [10 · Vector stores on AWS](10-vector-stores-and-genai-building-blocks.md#vector-stores-on-aws) | Covered |
| Amazon Titan and Amazon Nova | [09 · Amazon Titan and Amazon Nova](09-amazon-bedrock.md#amazon-titan-and-amazon-nova), [15 · Amazon Nova](15-agentic-ai-and-new-aws-genai-services.md#amazon-nova) | Covered (recap added) |
| AWS Audit Manager | [07 · Governance and compliance](07-security-compliance-governance.md), [16 · Audit Manager recap](16-responsible-ai-security-governance-additions.md#audit-manager-recap) | Covered (recap added) |
| Legal and copyright risk | [16 · Legal risks of GenAI](16-responsible-ai-security-governance-additions.md#legal-risks-of-working-with-generative-ai), [16 · Legal and copyright risk in more depth](16-responsible-ai-security-governance-additions.md#legal-and-copyright-risk-in-more-depth), [12 · GenAI challenges](12-genai-challenges-and-risks.md) | Covered (detail added) |
| Data cards vs model cards | [16 · Data cards vs model cards](16-responsible-ai-security-governance-additions.md#data-cards-vs-model-cards) | Added (was missing) |
| Sustainability | [16 · Sustainability](16-responsible-ai-security-governance-additions.md#responsible-model-selection-environmental-considerations-and-sustainability) | Covered |
| Study plan, labs, exam logistics | [17 · Study plan, hands-on labs and exam logistics](17-study-plan-labs-and-logistics.md) | Added |
| Service availability | [11 · Service availability](11-cheat-sheet.md#service-availability-iteration-8), [04 · Service status flags](04-aws-ai-services.md#service-status-flags) | Added |

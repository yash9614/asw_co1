# Domain Drills

**Iteration 4.** Five short drills of 10 original questions, one per exam domain, focused on the exam guide 1.2 items that were thin or missing before this iteration (see the [coverage map](../notes/14-exam-guide-coverage-map.md)). Each drill mixes multiple choice and multiple response, the two question types in guide 1.2. Each question is followed directly by its answer and explanation.

## Drill 1 · Fundamentals of AI and ML

### D1.1. What distinguishes agentic AI from a typical generative AI assistant?

- A. It generates text or images from a prompt but does not act on its own
- B. It only answers questions from a fixed knowledge base
- C. It requires labelled data for every task it performs
- D. It plans and carries out multi-step actions using tools and memory to reach a goal

**Answer:** D
**Explanation:** Agentic AI plans and carries out multi-step actions with tools and memory to reach a goal, whereas a typical generative AI assistant mainly produces a response to a prompt. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#agentic-ai)

---

### D1.2. Which inferencing types are named in task 1.1 of the exam guide? (Select TWO.)

- A. Edge
- B. Serverless
- C. Interactive
- D. Streaming
- E. Asynchronous

**Answer:** B, E
**Explanation:** Task 1.1 of the exam guide names batch, real-time, asynchronous and serverless inferencing. Serverless and asynchronous are the two in this list; edge and streaming are not in that list. [01](../notes/01-ai-ml-fundamentals.md#inferencing-types)

---

### D1.3. A company needs an exact result from fixed business rules and is comparing costs. Which conclusion is best?

- A. Use an unsupervised clustering model
- B. Always use a foundation model
- C. AI/ML may not be appropriate when a specific outcome is needed instead of a prediction, or when a cost-benefit analysis does not justify it
- D. Use reinforcement learning with rewards

**Answer:** C
**Explanation:** When a task needs a fixed, exact outcome defined by rules, or when a cost-benefit analysis does not justify it, AI/ML may not be the right choice. [01](../notes/01-ai-ml-fundamentals.md#when-not-to-use-ml-anti-patterns)

---

### D1.4. A bank must explain each credit decision to regulators and uses structured data. Which is most appropriate?

- A. A traditional, interpretable ML model
- B. A large generative model whose reasoning cannot be inspected
- C. A deep neural network with millions of parameters
- D. A gradient boosted ensemble with no explanation method

**Answer:** A
**Explanation:** A traditional, interpretable model such as logistic regression or a decision tree lets the bank explain each decision. Large generative models and deep networks are harder to interpret. [16](../notes/16-responsible-ai-security-governance-additions.md#transparent-and-explainable-vs-not)

---

### D1.5. Which service named in the exam guide for AI/ML pipeline stages helps business users analyse data and automate work through natural-language chat?

- A. Amazon SageMaker Ground Truth
- B. Amazon Quick
- C. Kiro
- D. AWS Transform

**Answer:** B
**Explanation:** Amazon Quick is the AI assistant for work that lets business users analyse data and automate tasks through natural-language chat, and it is named in the exam guide for AI/ML pipeline stages. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#aws-services-for-agentic-and-generative-ai-guide-12)

---

### D1.6. Which is an example of a real-world agentic AI application?

- A. A chatbot that answers a single question with one response
- B. A dashboard that displays sales figures
- C. A scheduled batch job that scores records overnight
- D. An agent that checks an order, issues a refund through an API and emails the customer

**Answer:** D
**Explanation:** An agent that checks an order, calls an API to issue a refund and emails the customer carries out several steps with tools, which is agentic behaviour. The other options are single-step or non-AI tasks. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#business-applications-of-ai-agents)

---

### D1.7. Which statement about AI, ML and deep learning is correct?

- A. Deep learning is a subset of ML, which is a subset of AI
- B. AI is a subset of deep learning
- C. ML and AI are unrelated
- D. Deep learning does not use neural networks

**Answer:** A
**Explanation:** Deep learning is a subset of machine learning, and machine learning is a subset of AI. [01](../notes/01-ai-ml-fundamentals.md#key-terms)

---

### D1.8. Which AWS service, formerly called Amazon SageMaker, is used to build, train and deploy ML models?

- A. Amazon Bedrock
- B. Amazon SageMaker AI
- C. Amazon SageMaker JumpStart
- D. Amazon Quick

**Answer:** B
**Explanation:** Amazon SageMaker was renamed Amazon SageMaker AI; it is the service for building, training and deploying ML models. JumpStart is a hub of pre-trained models inside it. [03](../notes/03-sagemaker.md#iteration-4--naming-and-pipeline-services)

---

### D1.9. Which is a business metric rather than a model performance metric?

- A. F1 score
- B. Recall
- C. Customer feedback
- D. Precision

**Answer:** C
**Explanation:** Customer feedback is a business metric. F1, recall and precision measure model performance. [01](../notes/01-ai-ml-fundamentals.md#iteration-4--additions-from-exam-guide-12)

---

### D1.10. Which model source lets a team start from an existing model trained by others?

- A. A model trained from scratch on the team's own data
- B. Open-source pre-trained models
- C. Random initialisation of model weights
- D. A rule-based system written by hand

**Answer:** B
**Explanation:** Open-source pre-trained models let a team start from a model that others have already trained and adapt it. [01](../notes/01-ai-ml-fundamentals.md#iteration-4--additions-from-exam-guide-12)

---

## Drill 2 · Fundamentals of GenAI

### D2.1. What does context engineering involve?

- A. Choosing which foundation model to fine-tune
- B. Compressing prompts to reduce token cost
- C. Labelling data for instruction tuning
- D. Choosing the right information to place in the model's context, such as instructions, retrieved documents, history and tool results

**Answer:** D
**Explanation:** Context engineering is the practice of choosing and arranging the information in the model's context, such as instructions, retrieved documents, history and tool results. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#context-engineering)

---

### D2.2. Under token-based pricing, which change most directly lowers the cost of a summarisation application?

- A. Requesting shorter summaries
- B. Adding more examples to every prompt
- C. Raising temperature
- D. Increasing top-k

**Answer:** A
**Explanation:** With token-based pricing, shorter outputs use fewer output tokens and so cost less. More examples add input tokens, and temperature and top-k do not change the token count. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#token-based-pricing)

---

### D2.3. What does MCP provide?

- A. A labelling workforce for training data
- B. A pricing model for model inference
- C. A standard way to connect agents to external tools and data
- D. A vector database for storing embeddings

**Answer:** C
**Explanation:** The Model Context Protocol (MCP) is an open standard that connects AI models and agents to external tools and data sources through a common interface. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#core-agentic-concepts-named-in-the-exam-guide)

---

### D2.4. Which type of agent memory keeps information across sessions?

- A. CPU cache
- B. Short-term memory within the current session
- C. The model's context window only
- D. Long-term memory

**Answer:** D
**Explanation:** Long-term memory keeps information across sessions; short-term memory holds the current session only. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#core-agentic-concepts-named-in-the-exam-guide)

---

### D2.5. Which AWS services are named in task 2.3 for developing generative AI applications? (Select TWO.)

- A. Amazon Comprehend
- B. Amazon Rekognition
- C. Amazon Bedrock AgentCore
- D. Strands Agents
- E. Amazon Textract

**Answer:** C, D
**Explanation:** Task 2.3 lists services for developing generative AI applications, including Amazon Bedrock AgentCore and Strands Agents. Comprehend, Rekognition and Textract are pre-trained AI services for specific tasks. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#aws-services-for-agentic-and-generative-ai-guide-12)

---

### D2.6. Which is an advantage of using AWS generative AI services?

- A. A requirement to train models from scratch
- B. The need to manage all underlying servers
- C. Lower barrier to entry
- D. A single pricing option for every workload

**Answer:** C
**Explanation:** AWS generative AI services lower the barrier to entry because teams can use foundation models without training them or managing infrastructure. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#why-aws-for-generative-ai)

---

### D2.7. Which benefits of AWS infrastructure for generative AI are named in the exam guide? (Select TWO.)

- A. Unlimited free usage
- B. Compliance
- C. No shared responsibility for customers
- D. Security
- E. Guaranteed accuracy of every output

**Answer:** B, D
**Explanation:** The exam guide names security and compliance among the benefits of AWS infrastructure for generative AI applications. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#why-aws-for-generative-ai)

---

### D2.8. Which business metric is named in task 2.2 for generative AI applications?

- A. Customer lifetime value
- B. BLEU
- C. BERTScore
- D. ROUGE

**Answer:** A
**Explanation:** Customer lifetime value is a business metric. BLEU, BERTScore and ROUGE measure the quality of generated text. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#why-aws-for-generative-ai)

---

### D2.9. Which Amazon family of foundation models is accessed through Amazon Bedrock and includes models for understanding, image and video generation, and speech?

- A. Amazon Titan Image Generator only
- B. Amazon Nova
- C. Amazon Q Developer
- D. Kiro

**Answer:** B
**Explanation:** Amazon Nova is Amazon's family of foundation models, available through Amazon Bedrock, with models for understanding and for image, video and speech generation. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#aws-services-for-agentic-and-generative-ai-guide-12)

---

### D2.10. Which cost trade-off applies to generative AI on AWS?

- A. All options cost the same
- B. Larger models are always cheaper
- C. Longer outputs are always free
- D. Provisioned throughput gives consistent capacity at a committed cost, while token-based on-demand pricing suits variable workloads

**Answer:** D
**Explanation:** Provisioned throughput gives consistent capacity at a committed cost, while token-based on-demand pricing suits variable workloads; this is a cost trade-off. [02](../notes/02-generative-ai-fundamentals.md#pricing-models-general-aws-knowledge)

---

## Drill 3 · Applications of Foundation Models

### D3.1. Which FM selection criterion reduces latency and input token cost when the same long context is reused?

- A. Larger batch size
- B. Prompt caching
- C. More output tokens
- D. Higher temperature

**Answer:** B
**Explanation:** Prompt caching reuses a previously processed prompt prefix, which lowers latency and input token cost when the same long context is sent repeatedly. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#prompt-caching)

---

### D3.2. Which approach is usually the cheapest to start with when adapting an FM to a task?

- A. In-context learning with examples in the prompt
- B. Pre-training from scratch
- C. Continued pre-training
- D. Fine-tuning on millions of examples

**Answer:** A
**Explanation:** In-context learning with examples in the prompt needs no training, so it is usually the cheapest way to start adapting a model. Fine-tuning, continued pre-training and pre-training from scratch need training runs. [05](../notes/05-foundation-model-applications.md#customisation-options-general-aws-knowledge)

---

### D3.3. What is the main benefit of model distillation?

- A. More training data
- B. Larger context windows
- C. A smaller model with similar quality for a task, at lower cost and latency
- D. Higher temperature

**Answer:** C
**Explanation:** Distillation trains a smaller model to mimic a larger one, keeping similar quality for a task at lower cost and latency. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#model-distillation)

---

### D3.4. Which feature supports prompt versioning and management in Amazon Bedrock?

- A. Prompt Management
- B. Knowledge Bases
- C. Model evaluation
- D. Guardrails

**Answer:** A
**Explanation:** Amazon Bedrock Prompt Management lets teams create, version, compare and share prompts. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#prompt-versioning-and-management)

---

### D3.5. Which evaluation metric uses a language model to judge outputs?

- A. RMSE
- B. LLM-as-a-judge
- C. MAE
- D. AUC

**Answer:** B
**Explanation:** LLM-as-a-judge uses a language model to score the outputs of another model. RMSE, MAE and AUC are metrics for traditional ML models. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#llm-as-a-judge)

---

### D3.6. Which should be evaluated for a RAG application? (Select TWO.)

- A. The latency of the embedding step only
- B. Whether answers are grounded in the retrieved sources
- C. Relevance of retrieved passages
- D. The size of the foundation model only
- E. The number of users of the application

**Answer:** B, C
**Explanation:** For a RAG application, check whether the retrieved passages are relevant and whether the answers are grounded in the retrieved sources. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#evaluating-rag-agents-and-workflows)

---

### D3.7. Which metrics show whether an AI application meets business objectives? (Select TWO.)

- A. GPU count
- B. Number of parameters
- C. Cost per interaction
- D. Token vocabulary size
- E. Task completion rate

**Answer:** C, E
**Explanation:** Cost per interaction and task completion rate measure whether an application meets business objectives. GPU count, parameter count and vocabulary size describe the model or infrastructure. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#evaluating-rag-agents-and-workflows)

---

### D3.8. Which describes the role of an AI agent?

- A. It only answers with text and never takes actions
- B. It only stores and encrypts data
- C. It plans steps and uses tools to complete tasks on behalf of a user
- D. It only retrieves documents from a vector store

**Answer:** C
**Explanation:** An AI agent plans steps and uses tools to complete tasks on behalf of a user. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#business-applications-of-ai-agents)

---

### D3.9. Which AWS databases are named in the exam guide for storing embeddings? (Select TWO.)

- A. Amazon RDS for PostgreSQL
- B. Amazon Neptune
- C. Amazon DynamoDB
- D. Amazon Redshift
- E. Amazon ElastiCache

**Answer:** A, B
**Explanation:** The exam guide names databases such as Amazon RDS for PostgreSQL (with pgvector) and Amazon Neptune for storing embeddings. DynamoDB, Redshift and ElastiCache are not named for this. [10](../notes/10-vector-stores-and-genai-building-blocks.md)

---

### D3.10. A team wants to keep track of prompt changes and roll back to an earlier prompt. What should it use?

- A. Amazon Bedrock model invocation logging
- B. Amazon Bedrock Guardrails
- C. Amazon S3 versioning on the prompt files
- D. Prompt versions in Amazon Bedrock Prompt Management

**Answer:** D
**Explanation:** Prompt versions in Amazon Bedrock Prompt Management keep a history of prompt changes and let a team roll back. Invocation logging records inputs and outputs but does not manage prompt versions. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#prompt-versioning-and-management)

---

## Drill 4 · Guidelines for Responsible AI

### D4.1. Which feature of responsible AI is about serving people with different abilities and backgrounds?

- A. Inclusivity
- B. Robustness
- C. Veracity
- D. Safety

**Answer:** A
**Explanation:** Inclusivity means an AI system should work well for people of different backgrounds, languages, abilities and needs. [16](../notes/16-responsible-ai-security-governance-additions.md#features-of-responsible-ai)

---

### D4.2. Which consideration is part of responsible model selection?

- A. Only the lowest price per token
- B. Environmental impact and sustainability
- C. Only the largest context window available
- D. Only the popularity of the model provider

**Answer:** B
**Explanation:** Responsible model selection considers environmental impact and sustainability, for example by choosing the smallest model that meets the quality requirement. [16](../notes/16-responsible-ai-security-governance-additions.md#responsible-model-selection-environmental-considerations-and-sustainability)

---

### D4.3. Which are legal risks of working with generative AI? (Select TWO.)

- A. Lower inference latency
- B. Reduced token costs
- C. Intellectual property infringement claims
- D. Faster model training
- E. Loss of customer trust

**Answer:** C, E
**Explanation:** Intellectual property infringement claims and loss of customer trust are legal and business risks of generative AI listed in the exam guide. [16](../notes/16-responsible-ai-security-governance-additions.md#legal-risks-of-working-with-generative-ai)

---

### D4.4. Which dataset characteristic means data comes from reviewed, trusted sources?

- A. Random sampling only
- B. Unlabelled noise
- C. Duplicated records
- D. Curated data sources

**Answer:** D
**Explanation:** Curated data sources are data sources that have been reviewed and selected for quality and trustworthiness. [16](../notes/16-responsible-ai-security-governance-additions.md#characteristics-of-datasets-for-responsible-ai)

---

### D4.5. Which method checks whether labels used for training are correct and consistent?

- A. Prompt caching
- B. Hyperparameter tuning
- C. Analysing label quality
- D. Batch transform

**Answer:** C
**Explanation:** Analysing label quality checks whether training labels are correct and consistent. [16](../notes/16-responsible-ai-security-governance-additions.md#detecting-and-monitoring-bias-trustworthiness-and-truthfulness)

---

### D4.6. Which method uses people to review data, labels or model outputs?

- A. Automatic evaluation with ROUGE
- B. Subgroup analysis by an algorithm only
- C. Benchmark scoring with BLEU
- D. Human audits

**Answer:** D
**Explanation:** Human audits use people to review data, labels or model outputs. [16](../notes/16-responsible-ai-security-governance-additions.md#detecting-and-monitoring-bias-trustworthiness-and-truthfulness)

---

### D4.7. Which factors support identifying transparent and explainable models? (Select TWO.)

- A. Hidden training data
- B. Licensing information
- C. No documentation
- D. Open source models whose details can be inspected
- E. Secret evaluation results

**Answer:** B, D
**Explanation:** Licensing information and open-source models whose details can be inspected support transparency. Hidden data, missing documentation and secret results reduce it. [16](../notes/16-responsible-ai-security-governance-additions.md#tools-and-factors-for-transparency)

---

### D4.8. Which AWS tool documents model details such as intended use and limitations?

- A. Amazon SageMaker Model Cards
- B. AWS AI Service Cards
- C. Amazon SageMaker Clarify
- D. Amazon SageMaker Model Dashboard

**Answer:** A
**Explanation:** Amazon SageMaker Model Cards document a model's intended use, training details, evaluation results and limitations. AWS AI Service Cards describe AWS AI services rather than a customer's own model. [16](../notes/16-responsible-ai-security-governance-additions.md#tools-and-factors-for-transparency)

---

### D4.9. Which human-centered design principle keeps users informed about AI involvement and reasons for outcomes?

- A. Provisioned throughput
- B. AI decision transparency
- C. User-feedback mechanisms
- D. Model distillation

**Answer:** B
**Explanation:** AI decision transparency keeps users informed that AI is involved and why an outcome was produced. User-feedback mechanisms are a related but different principle. [16](../notes/16-responsible-ai-security-governance-additions.md#human-centered-design-for-explainable-ai)

---

### D4.10. Which effect can biased training data have?

- A. Lower storage cost only
- B. Faster networking
- C. Unfair or inaccurate outcomes for some demographic groups
- D. Guaranteed fairness

**Answer:** C
**Explanation:** Biased training data can lead to unfair or inaccurate outcomes for some demographic groups. [16](../notes/16-responsible-ai-security-governance-additions.md#effects-of-bias-and-variance)

---

## Drill 5 · Security, Compliance, and Governance

### D5.1. Which capability manages identity and access for AI agents in Amazon Bedrock AgentCore?

- A. AgentCore Gateway
- B. Policy in AgentCore
- C. AgentCore Runtime
- D. AgentCore Identity

**Answer:** D
**Explanation:** Amazon Bedrock AgentCore Identity manages identity and credentials for AI agents. Policy in AgentCore controls what an agent may do. [16](../notes/16-responsible-ai-security-governance-additions.md#securing-agents-agentcore-identity-and-policy-in-agentcore)

---

### D5.2. Which capability applies deterministic rules to limit what an agent can do?

- A. Policy in AgentCore
- B. AgentCore Identity
- C. AgentCore Memory
- D. Amazon Bedrock Guardrails

**Answer:** A
**Explanation:** Policy in AgentCore applies deterministic, fine-grained rules to limit the actions and tools an agent can use. [16](../notes/16-responsible-ai-security-governance-additions.md#securing-agents-agentcore-identity-and-policy-in-agentcore)

---

### D5.3. Which practice documents where data originated and how it changed?

- A. Data augmentation
- B. Data lineage
- C. Data retention
- D. Prompt caching

**Answer:** B
**Explanation:** Data lineage documents where data came from and how it changed over time. [16](../notes/16-responsible-ai-security-governance-additions.md#source-citation-and-documenting-data-origins)

---

### D5.4. Which techniques help detect hallucinations? (Select TWO.)

- A. Increasing temperature
- B. Disabling guardrails
- C. Confidence scoring
- D. Output validation
- E. Removing sources

**Answer:** C, D
**Explanation:** Confidence scoring and output validation help detect hallucinations. Raising temperature, disabling guardrails and removing sources make them more likely. [16](../notes/16-responsible-ai-security-governance-additions.md#hallucination-detection-and-grounding)

---

### D5.5. Which grounding technique gives a model trusted documents so answers rely on them?

- A. Data augmentation
- B. Prompt caching
- C. RAG grounding
- D. Model distillation

**Answer:** C
**Explanation:** RAG grounding gives the model trusted documents so that answers rely on them. [16](../notes/16-responsible-ai-security-governance-additions.md#hallucination-detection-and-grounding)

---

### D5.6. Which requirement helps investigate AI interactions after an incident?

- A. Sharing credentials between services
- B. Deleting logs after each session
- C. Audit trails and logging of AI interactions
- D. Disabling CloudTrail to reduce cost

**Answer:** C
**Explanation:** Audit trails and logging of AI interactions let teams investigate what happened after an incident. [07](../notes/07-security-compliance-governance.md#generative-ai-security-risks)

---

### D5.7. In the Generative AI Security Scoping Matrix, which scope is a public third-party generative AI service used by employees?

- A. Scope 1: Consumer app
- B. Scope 3: Pre-trained models
- C. Scope 4: Fine-tuned models
- D. Scope 5: Self-trained models

**Answer:** A
**Explanation:** A public third-party generative AI service used by employees is Scope 1: Consumer app, the scope with the least ownership. [16](../notes/16-responsible-ai-security-governance-additions.md#generative-ai-security-scoping-matrix)

---

### D5.8. Which scope describes fine-tuning an existing foundation model with company data?

- A. Scope 1
- B. Scope 4: Fine-tuned models
- C. Scope 5
- D. Scope 2

**Answer:** B
**Explanation:** Fine-tuning an existing foundation model with company data is Scope 4: Fine-tuned models. [16](../notes/16-responsible-ai-security-governance-additions.md#generative-ai-security-scoping-matrix)

---

### D5.9. As an organisation moves from Scope 1 to Scope 5, what happens to its security responsibility?

- A. It moves entirely to the model provider
- B. It stays zero
- C. It disappears
- D. It increases as ownership of the solution increases

**Answer:** D
**Explanation:** As ownership of the solution increases from Scope 1 to Scope 5, the organisation's security responsibility increases. [16](../notes/16-responsible-ai-security-governance-additions.md#generative-ai-security-scoping-matrix)

---

### D5.10. Which AWS service scans workloads for software vulnerabilities?

- A. Amazon Macie
- B. AWS Config
- C. AWS CloudTrail
- D. Amazon Inspector

**Answer:** D
**Explanation:** Amazon Inspector scans workloads such as EC2 instances, container images and Lambda functions for software vulnerabilities. [07](../notes/07-security-compliance-governance.md#security-services)

---

Next: [Mock exam 2](mock-exam-2.md)

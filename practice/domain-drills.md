# Domain Drills

**Iteration 4.** Five short drills of 10 original questions, one per exam domain, focused on the exam guide 1.2 items that were thin or missing before this iteration (see the [coverage map](../notes/14-exam-guide-coverage-map.md)). Each drill mixes multiple choice and multiple response, the two question types in guide 1.2. Answers follow each drill.

## Drill 1 · Fundamentals of AI and ML

**D1.1** What distinguishes agentic AI from a typical generative AI assistant?  
A. It cannot use language models  
B. It only classifies images  
C. It requires labelled tabular data  
D. It plans and carries out multi-step actions using tools and memory to reach a goal

**D1.2** Which inferencing types are named in task 1.1 of the exam guide? (Select TWO)  
A. Quantum  
B. Serverless  
C. Manual  
D. Paper-based  
E. Asynchronous

**D1.3** A company needs an exact result from fixed business rules and is comparing costs. Which conclusion is best?  
A. Use clustering  
B. Always use a foundation model  
C. AI/ML may not be appropriate when a specific outcome is needed instead of a prediction, or when a cost-benefit analysis does not justify it  
D. Use reinforcement learning

**D1.4** A bank must explain each credit decision to regulators and uses structured data. Which is most appropriate?  
A. A traditional, interpretable ML model  
B. A large generative model with no explanations  
C. An image generation model  
D. A speech synthesis model

**D1.5** Which service named in the exam guide for AI/ML pipeline stages helps business users analyse data and automate work through natural-language chat?  
A. Amazon GuardDuty  
B. Amazon Quick  
C. AWS X-Ray  
D. Amazon CloudSearch

**D1.6** Which is an example of a real-world agentic AI application?  
A. A spreadsheet formula that adds a column  
B. A static web page  
C. A file backup schedule  
D. An agent that checks an order, issues a refund through an API and emails the customer

**D1.7** Which statement about AI, ML and deep learning is correct?  
A. Deep learning is a subset of ML, which is a subset of AI  
B. AI is a subset of deep learning  
C. ML and AI are unrelated  
D. Deep learning does not use neural networks

**D1.8** Which AWS service, formerly called Amazon SageMaker, is used to build, train and deploy ML models?  
A. Amazon Macie  
B. Amazon SageMaker AI  
C. Amazon Polly  
D. AWS Artifact

**D1.9** Which is a business metric rather than a model performance metric?  
A. F1 score  
B. Recall  
C. Customer feedback  
D. Precision

**D1.10** Which model source lets a team start from an existing model trained by others?  
A. Spreadsheet macros  
B. Open-source pre-trained models  
C. Random initialisation only  
D. Manual rules

**Answers:** D1.1 D · D1.2 B, E · D1.3 C · D1.4 A · D1.5 B · D1.6 D · D1.7 A · D1.8 B · D1.9 C · D1.10 B. Review [01 · Iteration 4](../notes/01-ai-ml-fundamentals.md#iteration-4--additions-from-exam-guide-12) and [15](../notes/15-agentic-ai-and-new-aws-genai-services.md).

## Drill 2 · Fundamentals of GenAI

**D2.1** What does context engineering involve?  
A. Encrypting S3 buckets  
B. Building data centres  
C. Labelling images  
D. Choosing the right information to place in the model's context, such as instructions, retrieved documents, history and tool results

**D2.2** Under token-based pricing, which change most directly lowers the cost of a summarisation application?  
A. Requesting shorter summaries  
B. Adding more examples to every prompt  
C. Raising temperature  
D. Increasing top-k

**D2.3** What does MCP provide?  
A. A labelling workforce  
B. A pricing discount  
C. A standard way to connect agents to external tools and data  
D. A compression format for images

**D2.4** Which type of agent memory keeps information across sessions?  
A. CPU cache  
B. Short-term memory only  
C. Browser cookies only  
D. Long-term memory

**D2.5** Which AWS services are named in task 2.3 for developing generative AI applications? (Select TWO)  
A. Amazon GuardDuty  
B. AWS Backup  
C. Amazon Bedrock AgentCore  
D. Strands Agents  
E. Amazon Route 53

**D2.6** Which is an advantage of using AWS generative AI services?  
A. Requirement to train models from scratch  
B. Need to manage all servers yourself  
C. Lower barrier to entry  
D. No pricing options

**D2.7** Which benefits of AWS infrastructure for generative AI are named in the exam guide? (Select TWO)  
A. Unlimited free usage  
B. Compliance  
C. No shared responsibility  
D. Security  
E. Guaranteed accuracy

**D2.8** Which business metric is named in task 2.2 for generative AI applications?  
A. Customer lifetime value  
B. BLEU  
C. BERTScore  
D. ROUGE

**D2.9** Which Amazon family of foundation models is accessed through Amazon Bedrock and includes models for understanding, image and video generation, and speech?  
A. Kiro  
B. Amazon Nova  
C. Amazon Quick  
D. AWS Transform

**D2.10** Which cost trade-off applies to generative AI on AWS?  
A. All options cost the same  
B. Larger models are always cheaper  
C. Longer outputs are always free  
D. Provisioned throughput gives consistent capacity at a committed cost, while token-based on-demand pricing suits variable workloads

**Answers:** D2.1 D · D2.2 A · D2.3 C · D2.4 D · D2.5 C, D · D2.6 C · D2.7 B, D · D2.8 A · D2.9 B · D2.10 D. Review [02 · Iteration 4](../notes/02-generative-ai-fundamentals.md#iteration-4--additions-from-exam-guide-12) and [15](../notes/15-agentic-ai-and-new-aws-genai-services.md).

## Drill 3 · Applications of Foundation Models

**D3.1** Which FM selection criterion reduces latency and input token cost when the same long context is reused?  
A. Larger batch size  
B. Prompt caching  
C. More output tokens  
D. Higher temperature

**D3.2** Which approach is usually the cheapest to start with when adapting an FM to a task?  
A. In-context learning with examples in the prompt  
B. Pre-training from scratch  
C. Continued pre-training  
D. Fine-tuning on millions of examples

**D3.3** What is the main benefit of model distillation?  
A. More training data  
B. Larger context windows  
C. A smaller model with similar quality for a task, at lower cost and latency  
D. Higher temperature

**D3.4** Which feature supports prompt versioning and management in Amazon Bedrock?  
A. Prompt Management  
B. AWS Artifact  
C. Amazon Polly  
D. Amazon Macie

**D3.5** Which evaluation metric uses a language model to judge outputs?  
A. RMSE  
B. LLM-as-a-judge  
C. MAE  
D. AUC

**D3.6** Which should be evaluated for a RAG application? (Select TWO)  
A. The office location  
B. Whether answers are grounded in the retrieved sources  
C. Relevance of retrieved passages  
D. The colour scheme of the app  
E. The number of employees

**D3.7** Which metrics show whether an AI application meets business objectives? (Select TWO)  
A. GPU count  
B. Number of parameters  
C. Cost per interaction  
D. Token vocabulary size  
E. Task completion rate

**D3.8** Which describes the role of an AI agent?  
A. It only renders dashboards  
B. It only encrypts data  
C. It plans steps and uses tools to complete tasks on behalf of a user  
D. It only stores files

**D3.9** Which AWS databases are named in the exam guide for storing embeddings? (Select TWO)  
A. Amazon RDS for PostgreSQL  
B. Amazon Neptune  
C. AWS Backup  
D. Amazon CloudSearch  
E. Amazon GuardDuty

**D3.10** A team wants to keep track of prompt changes and roll back to an earlier prompt. What should it use?  
A. AWS Budgets  
B. Amazon Translate  
C. Amazon S3 Glacier restore  
D. Prompt versions in Amazon Bedrock Prompt Management

**Answers:** D3.1 B · D3.2 A · D3.3 C · D3.4 A · D3.5 B · D3.6 B, C · D3.7 C, E · D3.8 C · D3.9 A, B · D3.10 D. Review [05 · Iteration 4](../notes/05-foundation-model-applications.md#iteration-4--additions-from-exam-guide-12) and [15](../notes/15-agentic-ai-and-new-aws-genai-services.md).

## Drill 4 · Guidelines for Responsible AI

**D4.1** Which feature of responsible AI is about serving people with different abilities and backgrounds?  
A. Inclusivity  
B. Latency  
C. Throughput  
D. Elasticity

**D4.2** Which consideration is part of responsible model selection?  
A. The colour of the console  
B. Environmental impact and sustainability  
C. The number of dashboards  
D. The length of the model name

**D4.3** Which are legal risks of working with generative AI? (Select TWO)  
A. Better compression  
B. Lower token cost  
C. Intellectual property infringement claims  
D. Faster inference  
E. Loss of customer trust

**D4.4** Which dataset characteristic means data comes from reviewed, trusted sources?  
A. Random sampling only  
B. Unlabelled noise  
C. Duplicated records  
D. Curated data sources

**D4.5** Which method checks whether labels used for training are correct and consistent?  
A. Prompt caching  
B. Temperature tuning  
C. Analysing label quality  
D. Batch transform

**D4.6** Which method uses people to review data, labels or model outputs?  
A. Auto scaling  
B. One-hot encoding  
C. Tokenization  
D. Human audits

**D4.7** Which factors support identifying transparent and explainable models? (Select TWO)  
A. Hidden training data  
B. Licensing information  
C. No documentation  
D. Open source models whose details can be inspected  
E. Secret evaluation results

**D4.8** Which AWS tool documents model details such as intended use and limitations?  
A. Amazon SageMaker Model Cards  
B. Amazon Translate  
C. AWS Budgets  
D. Amazon Polly

**D4.9** Which human-centered design principle keeps users informed about AI involvement and reasons for outcomes?  
A. Provisioned throughput  
B. AI decision transparency  
C. Prompt caching  
D. Model distillation

**D4.10** Which effect can biased training data have?  
A. Lower storage cost only  
B. Faster networking  
C. Unfair or inaccurate outcomes for some demographic groups  
D. Guaranteed fairness

**Answers:** D4.1 A · D4.2 B · D4.3 C, E · D4.4 D · D4.5 C · D4.6 D · D4.7 B, D · D4.8 A · D4.9 B · D4.10 C. Review [16 · Domain 4](../notes/16-responsible-ai-security-governance-additions.md#domain-4--guidelines-for-responsible-ai).

## Drill 5 · Security, Compliance, and Governance

**D5.1** Which capability manages identity and access for AI agents in Amazon Bedrock AgentCore?  
A. AWS Glue  
B. Amazon Quick Sight  
C. Amazon Polly  
D. AgentCore Identity

**D5.2** Which capability applies deterministic rules to limit what an agent can do?  
A. Policy in AgentCore  
B. Amazon Textract  
C. AWS Budgets  
D. Amazon Translate

**D5.3** Which practice documents where data originated and how it changed?  
A. Token sampling  
B. Data lineage  
C. Temperature adjustment  
D. Prompt caching

**D5.4** Which techniques help detect hallucinations? (Select TWO)  
A. Increasing temperature  
B. Disabling guardrails  
C. Confidence scoring  
D. Output validation  
E. Removing sources

**D5.5** Which grounding technique gives a model trusted documents so answers rely on them?  
A. Data augmentation  
B. One-hot encoding  
C. RAG grounding  
D. Spot instances

**D5.6** Which requirement helps investigate AI interactions after an incident?  
A. Sharing credentials  
B. Deleting all logs  
C. Audit trails and logging of AI interactions  
D. Disabling CloudTrail

**D5.7** In the Generative AI Security Scoping Matrix, which scope is a public third-party generative AI service used by employees?  
A. Scope 1: Consumer app  
B. Scope 3: Pre-trained models  
C. Scope 4: Fine-tuned models  
D. Scope 5: Self-trained models

**D5.8** Which scope describes fine-tuning an existing foundation model with company data?  
A. Scope 1  
B. Scope 4: Fine-tuned models  
C. Scope 5  
D. Scope 2

**D5.9** As an organisation moves from Scope 1 to Scope 5, what happens to its security responsibility?  
A. It moves entirely to the model provider  
B. It stays zero  
C. It disappears  
D. It increases as ownership of the solution increases

**D5.10** Which AWS service scans workloads for software vulnerabilities?  
A. Amazon Translate  
B. Amazon Personalize  
C. Amazon Polly  
D. Amazon Inspector

**Answers:** D5.1 D · D5.2 A · D5.3 B · D5.4 C, D · D5.5 C · D5.6 C · D5.7 A · D5.8 B · D5.9 D · D5.10 D. Review [16 · Domain 5](../notes/16-responsible-ai-security-governance-additions.md#domain-5--security).

Next: [Mock exam 2](mock-exam-2.md)

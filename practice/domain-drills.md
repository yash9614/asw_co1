# Domain Drills

**Iteration 4.** Five short drills of 10 original questions, one per exam domain, focused on the exam guide 1.2 items that were thin or missing before this iteration (see the [coverage map](../notes/14-exam-guide-coverage-map.md)). Each drill mixes multiple choice and multiple response, the two question types in guide 1.2. Answers follow each drill.

## Drill 1 · Fundamentals of AI and ML

**D1.1** What distinguishes agentic AI from a typical generative AI assistant?  
A. It only classifies images  
B. It plans and carries out multi-step actions using tools and memory to reach a goal  
C. It cannot use language models  
D. It requires labelled tabular data

**D1.2** Which inferencing types are named in task 1.1 of the exam guide? (Select TWO)  
A. Asynchronous  
B. Serverless  
C. Manual  
D. Paper-based  
E. Quantum

**D1.3** A company needs an exact result from fixed business rules and is comparing costs. Which conclusion is best?  
A. Always use a foundation model  
B. AI/ML may not be appropriate when a specific outcome is needed instead of a prediction, or when a cost-benefit analysis does not justify it  
C. Use clustering  
D. Use reinforcement learning

**D1.4** A bank must explain each credit decision to regulators and uses structured data. Which is most appropriate?  
A. A traditional, interpretable ML model  
B. A large generative model with no explanations  
C. An image generation model  
D. A speech synthesis model

**D1.5** Which service named in the exam guide for AI/ML pipeline stages helps business users analyse data and automate work through natural-language chat?  
A. Amazon Quick  
B. Amazon GuardDuty  
C. AWS X-Ray  
D. Amazon CloudSearch

**D1.6** Which is an example of a real-world agentic AI application?  
A. An agent that checks an order, issues a refund through an API and emails the customer  
B. A spreadsheet formula that adds a column  
C. A static web page  
D. A file backup schedule

**D1.7** Which statement about AI, ML and deep learning is correct?  
A. Deep learning is a subset of ML, which is a subset of AI  
B. AI is a subset of deep learning  
C. ML and AI are unrelated  
D. Deep learning does not use neural networks

**D1.8** Which AWS service, formerly called Amazon SageMaker, is used to build, train and deploy ML models?  
A. Amazon SageMaker AI  
B. Amazon Polly  
C. AWS Artifact  
D. Amazon Macie

**D1.9** Which is a business metric rather than a model performance metric?  
A. Customer feedback  
B. Recall  
C. F1 score  
D. Precision

**D1.10** Which model source lets a team start from an existing model trained by others?  
A. Open-source pre-trained models  
B. Random initialisation only  
C. Manual rules  
D. Spreadsheet macros

**Answers:** D1.1 B · D1.2 A, B · D1.3 B · D1.4 A · D1.5 A · D1.6 A · D1.7 A · D1.8 A · D1.9 A · D1.10 A. Review [01 · Iteration 4](../notes/01-ai-ml-fundamentals.md#iteration-4--additions-from-exam-guide-12) and [15](../notes/15-agentic-ai-and-new-aws-genai-services.md).

## Drill 2 · Fundamentals of GenAI

**D2.1** What does context engineering involve?  
A. Choosing the right information to place in the model's context, such as instructions, retrieved documents, history and tool results  
B. Building data centres  
C. Encrypting S3 buckets  
D. Labelling images

**D2.2** Under token-based pricing, which change most directly lowers the cost of a summarisation application?  
A. Requesting shorter summaries  
B. Raising temperature  
C. Adding more examples to every prompt  
D. Increasing top-k

**D2.3** What does MCP provide?  
A. A standard way to connect agents to external tools and data  
B. A compression format for images  
C. A pricing discount  
D. A labelling workforce

**D2.4** Which type of agent memory keeps information across sessions?  
A. Long-term memory  
B. CPU cache  
C. Short-term memory only  
D. Browser cookies only

**D2.5** Which AWS services are named in task 2.3 for developing generative AI applications? (Select TWO)  
A. Strands Agents  
B. Amazon Bedrock AgentCore  
C. Amazon GuardDuty  
D. AWS Backup  
E. Amazon Route 53

**D2.6** Which is an advantage of using AWS generative AI services?  
A. Lower barrier to entry  
B. Need to manage all servers yourself  
C. Requirement to train models from scratch  
D. No pricing options

**D2.7** Which benefits of AWS infrastructure for generative AI are named in the exam guide? (Select TWO)  
A. Security  
B. Compliance  
C. Unlimited free usage  
D. Guaranteed accuracy  
E. No shared responsibility

**D2.8** Which business metric is named in task 2.2 for generative AI applications?  
A. Customer lifetime value  
B. BLEU  
C. ROUGE  
D. BERTScore

**D2.9** Which Amazon family of foundation models is accessed through Amazon Bedrock and includes models for understanding, image and video generation, and speech?  
A. Amazon Nova  
B. Amazon Quick  
C. AWS Transform  
D. Kiro

**D2.10** Which cost trade-off applies to generative AI on AWS?  
A. Provisioned throughput gives consistent capacity at a committed cost, while token-based on-demand pricing suits variable workloads  
B. All options cost the same  
C. Larger models are always cheaper  
D. Longer outputs are always free

**Answers:** D2.1 A · D2.2 A · D2.3 A · D2.4 A · D2.5 A, B · D2.6 A · D2.7 A, B · D2.8 A · D2.9 A · D2.10 A. Review [02 · Iteration 4](../notes/02-generative-ai-fundamentals.md#iteration-4--additions-from-exam-guide-12) and [15](../notes/15-agentic-ai-and-new-aws-genai-services.md).

## Drill 3 · Applications of Foundation Models

**D3.1** Which FM selection criterion reduces latency and input token cost when the same long context is reused?  
A. Prompt caching  
B. Higher temperature  
C. More output tokens  
D. Larger batch size

**D3.2** Which approach is usually the cheapest to start with when adapting an FM to a task?  
A. In-context learning with examples in the prompt  
B. Pre-training from scratch  
C. Continued pre-training  
D. Fine-tuning on millions of examples

**D3.3** What is the main benefit of model distillation?  
A. A smaller model with similar quality for a task, at lower cost and latency  
B. Larger context windows  
C. More training data  
D. Higher temperature

**D3.4** Which feature supports prompt versioning and management in Amazon Bedrock?  
A. Prompt Management  
B. Amazon Macie  
C. AWS Artifact  
D. Amazon Polly

**D3.5** Which evaluation metric uses a language model to judge outputs?  
A. LLM-as-a-judge  
B. RMSE  
C. AUC  
D. MAE

**D3.6** Which should be evaluated for a RAG application? (Select TWO)  
A. Relevance of retrieved passages  
B. Whether answers are grounded in the retrieved sources  
C. The colour scheme of the app  
D. The number of employees  
E. The office location

**D3.7** Which metrics show whether an AI application meets business objectives? (Select TWO)  
A. Task completion rate  
B. Cost per interaction  
C. Number of parameters  
D. Token vocabulary size  
E. GPU count

**D3.8** Which describes the role of an AI agent?  
A. It plans steps and uses tools to complete tasks on behalf of a user  
B. It only stores files  
C. It only encrypts data  
D. It only renders dashboards

**D3.9** Which AWS databases are named in the exam guide for storing embeddings? (Select TWO)  
A. Amazon Neptune  
B. Amazon RDS for PostgreSQL  
C. Amazon GuardDuty  
D. AWS Backup  
E. Amazon CloudSearch

**D3.10** A team wants to keep track of prompt changes and roll back to an earlier prompt. What should it use?  
A. Prompt versions in Amazon Bedrock Prompt Management  
B. Amazon S3 Glacier restore  
C. AWS Budgets  
D. Amazon Translate

**Answers:** D3.1 A · D3.2 A · D3.3 A · D3.4 A · D3.5 A · D3.6 A, B · D3.7 A, B · D3.8 A · D3.9 A, B · D3.10 A. Review [05 · Iteration 4](../notes/05-foundation-model-applications.md#iteration-4--additions-from-exam-guide-12) and [15](../notes/15-agentic-ai-and-new-aws-genai-services.md).

## Drill 4 · Guidelines for Responsible AI

**D4.1** Which feature of responsible AI is about serving people with different abilities and backgrounds?  
A. Inclusivity  
B. Latency  
C. Throughput  
D. Elasticity

**D4.2** Which consideration is part of responsible model selection?  
A. Environmental impact and sustainability  
B. The colour of the console  
C. The number of dashboards  
D. The length of the model name

**D4.3** Which are legal risks of working with generative AI? (Select TWO)  
A. Intellectual property infringement claims  
B. Loss of customer trust  
C. Faster inference  
D. Lower token cost  
E. Better compression

**D4.4** Which dataset characteristic means data comes from reviewed, trusted sources?  
A. Curated data sources  
B. Random sampling only  
C. Unlabelled noise  
D. Duplicated records

**D4.5** Which method checks whether labels used for training are correct and consistent?  
A. Analysing label quality  
B. Prompt caching  
C. Temperature tuning  
D. Batch transform

**D4.6** Which method uses people to review data, labels or model outputs?  
A. Human audits  
B. Tokenization  
C. One-hot encoding  
D. Auto scaling

**D4.7** Which factors support identifying transparent and explainable models? (Select TWO)  
A. Open source models whose details can be inspected  
B. Licensing information  
C. Hidden training data  
D. No documentation  
E. Secret evaluation results

**D4.8** Which AWS tool documents model details such as intended use and limitations?  
A. Amazon SageMaker Model Cards  
B. Amazon Polly  
C. Amazon Translate  
D. AWS Budgets

**D4.9** Which human-centered design principle keeps users informed about AI involvement and reasons for outcomes?  
A. AI decision transparency  
B. Model distillation  
C. Prompt caching  
D. Provisioned throughput

**D4.10** Which effect can biased training data have?  
A. Unfair or inaccurate outcomes for some demographic groups  
B. Guaranteed fairness  
C. Lower storage cost only  
D. Faster networking

**Answers:** D4.1 A · D4.2 A · D4.3 A, B · D4.4 A · D4.5 A · D4.6 A · D4.7 A, B · D4.8 A · D4.9 A · D4.10 A. Review [16 · Domain 4](../notes/16-responsible-ai-security-governance-additions.md#domain-4--guidelines-for-responsible-ai).

## Drill 5 · Security, Compliance, and Governance

**D5.1** Which capability manages identity and access for AI agents in Amazon Bedrock AgentCore?  
A. AgentCore Identity  
B. Amazon Quick Sight  
C. AWS Glue  
D. Amazon Polly

**D5.2** Which capability applies deterministic rules to limit what an agent can do?  
A. Policy in AgentCore  
B. Amazon Translate  
C. Amazon Textract  
D. AWS Budgets

**D5.3** Which practice documents where data originated and how it changed?  
A. Data lineage  
B. Prompt caching  
C. Temperature adjustment  
D. Token sampling

**D5.4** Which techniques help detect hallucinations? (Select TWO)  
A. Output validation  
B. Confidence scoring  
C. Increasing temperature  
D. Removing sources  
E. Disabling guardrails

**D5.5** Which grounding technique gives a model trusted documents so answers rely on them?  
A. RAG grounding  
B. One-hot encoding  
C. Data augmentation  
D. Spot instances

**D5.6** Which requirement helps investigate AI interactions after an incident?  
A. Audit trails and logging of AI interactions  
B. Deleting all logs  
C. Disabling CloudTrail  
D. Sharing credentials

**D5.7** In the Generative AI Security Scoping Matrix, which scope is a public third-party generative AI service used by employees?  
A. Scope 1: Consumer app  
B. Scope 3: Pre-trained models  
C. Scope 4: Fine-tuned models  
D. Scope 5: Self-trained models

**D5.8** Which scope describes fine-tuning an existing foundation model with company data?  
A. Scope 2  
B. Scope 4: Fine-tuned models  
C. Scope 1  
D. Scope 5

**D5.9** As an organisation moves from Scope 1 to Scope 5, what happens to its security responsibility?  
A. It increases as ownership of the solution increases  
B. It disappears  
C. It stays zero  
D. It moves entirely to the model provider

**D5.10** Which AWS service scans workloads for software vulnerabilities?  
A. Amazon Inspector  
B. Amazon Polly  
C. Amazon Translate  
D. Amazon Personalize

**Answers:** D5.1 A · D5.2 A · D5.3 A · D5.4 A, B · D5.5 A · D5.6 A · D5.7 A · D5.8 B · D5.9 A · D5.10 A. Review [16 · Domain 5](../notes/16-responsible-ai-security-governance-additions.md#domain-5--security).

Next: [Mock exam 2](mock-exam-2.md)

# Mock Exam 2 · AWS Certified AI Practitioner (AIF-C01)

65 original questions aligned with the official AIF-C01 exam guide version 1.2 (October 29, 2026), weighted by domain: Domain 1: 13, Domain 2: 16, Domain 3: 18, Domain 4: 9, Domain 5: 9. Questions are original and were not taken from any practice test or exam dump.

- **Time:** 90 minutes.
- **Question types:** guide 1.2 lists only **multiple choice** (one correct answer) and **multiple response** (two or more correct answers; marked "Select TWO" or "Select THREE"). This mock uses both.
- **Scoring:** a multiple-response question counts only if all correct options are selected. Record results on the [scoring sheet](mock-exam-2-answers.md#scoring-sheet).

## Domain 1 · Fundamentals of AI and ML (questions 1–13)

**1.** Which term describes AI systems that plan and carry out multi-step tasks with some autonomy, using tools and memory to reach a goal?  
A. Supervised learning  
B. Agentic AI  
C. Batch inference  
D. Dimensionality reduction

**2.** A company needs a prediction for each customer every night from a file of millions of records. Latency of a few hours is acceptable. Which inferencing type fits best?  
A. Batch inference  
B. Streaming speech recognition  
C. Edge inference on a wearable  
D. Real-time inference

**3.** An application sends large documents (hundreds of MB) for processing, and each request can take up to an hour. Results can be collected later from Amazon S3. Which SageMaker AI inference option fits best?  
A. Serverless inference  
B. A rule-based Lambda function  
C. Asynchronous inference  
D. Real-time inference

**4.** Which statements correctly compare AI, ML, deep learning, generative AI and agentic AI? (Select TWO.)  
A. Deep learning uses multi-layer neural networks  
B. Agentic AI never uses generative models  
C. ML is a subset of AI that learns patterns from data  
D. Generative AI is only a type of unsupervised clustering  
E. Deep learning is broader than AI

**5.** A retailer wants to group customers with similar buying behaviour, and no labels exist. Which technique fits?  
A. Regression  
B. Reinforcement learning with rewards  
C. Binary classification  
D. Clustering

**6.** When is an AI/ML solution NOT appropriate?  
A. When the task needs a fixed, exact outcome defined by rules, such as calculating sales tax  
B. When recommendations should be personalised  
C. When there is lots of labelled historical data for prediction  
D. When patterns must be discovered in unstructured text

**7.** A regulated lender must be able to explain exactly why each loan decision was made, and the data is structured and tabular. Which choice is most appropriate?  
A. A very large generative foundation model with no explanation  
B. An image diffusion model  
C. A multi-agent system  
D. A traditional, interpretable ML model such as logistic regression or a decision tree

**8.** Which AWS service is named in the exam guide as an example of a service used in the AI/ML pipeline and is an AI-powered development environment for building software?  
A. AWS Backup  
B. Amazon CloudSearch  
C. Kiro  
D. Amazon Route 53

**9.** Which data type is most suitable for forecasting next month's electricity demand?  
A. Source code  
B. Time-series data  
C. Unstructured images  
D. Audio recordings

**10.** A model performs very well on training data but poorly on new data. What is this called?  
A. Tokenization  
B. Data labelling  
C. Underfitting  
D. Overfitting

**11.** Which metric is the proportion of predicted positives that are actually positive?  
A. Precision  
B. RMSE  
C. Recall  
D. R-squared

**12.** Which of the following are business metrics for evaluating an ML solution? (Select TWO.)  
A. Cost per user  
B. F1 score  
C. Precision  
D. AUC  
E. Return on investment (ROI)

**13.** Which practice belongs to MLOps?  
A. Avoiding repeatable training processes  
B. Removing version control from model code  
C. Monitoring deployed models and retraining when performance drops  
D. Manually editing predictions in production

## Domain 2 · Fundamentals of GenAI (questions 14–29)

**14.** What is a token in the context of large language models?  
A. A database index  
B. A unit of text, such as a word or sub-word, that the model processes  
C. A GPU core  
D. A security credential

**15.** A generative AI application is billed mainly by the number of input and output tokens. What is the most direct way to reduce inference cost for long conversations?  
A. Reduce the length of prompts and limit output length  
B. Increase the temperature  
C. Add more few-shot examples  
D. Increase top-k

**16.** What is context engineering?  
A. Labelling training data  
B. Designing the hardware that runs a model  
C. Encrypting prompts  
D. Designing and managing all the information placed in the model's context, such as instructions, retrieved documents, history, memory and tool results

**17.** What is the role of the Model Context Protocol (MCP)?  
A. It is a billing model  
B. It is an open standard for connecting AI models and agents to external tools and data sources through a common interface  
C. It is a type of neural network layer  
D. It compresses model weights

**18.** Which of the following are foundational agentic AI concepts named in the exam guide? (Select THREE.)  
A. Tool usage  
B. Memory management  
C. Min-max scaling  
D. Workflow orchestration  
E. One-hot encoding

**19.** In a multi-agent system, one agent breaks a task into parts and assigns them to specialised agents, then combines their results. What is this agent commonly called?  
A. Tokenizer  
B. Discriminator  
C. Supervisor (orchestrator) agent  
D. Embedding model

**20.** Which disadvantage of generative AI describes producing plausible but false information?  
A. Determinism  
B. Elasticity  
C. Hallucination  
D. Scalability

**21.** Which characteristic of LLMs means the same prompt can produce different outputs?  
A. Linearity  
B. Non-determinism  
C. Normalisation  
D. Idempotence

**22.** Which business metric measures the total value a customer is expected to bring over the whole relationship?  
A. Customer lifetime value  
B. Perplexity  
C. Recall  
D. BLEU

**23.** A company wants to build a custom generative AI application using foundation models through an API, without managing infrastructure. Which service fits best?  
A. Amazon EC2 with self-managed model hosting  
B. Amazon SageMaker AI training jobs from scratch  
C. Amazon Route 53  
D. Amazon Bedrock

**24.** Which service is an agentic platform for deploying and operating AI agents securely at scale, working with any framework and foundation model?  
A. Amazon SageMaker AI Pipelines  
B. Amazon Bedrock AgentCore  
C. Amazon Q Developer  
D. AWS Step Functions

**25.** Which is an open-source SDK for building AI agents, listed under Developer Tools in the exam guide?  
A. Kiro  
B. Amazon Bedrock Agents  
C. Strands Agents  
D. Amazon Q Developer

**26.** Which of the following are advantages of using AWS generative AI services? (Select TWO.)  
A. No need for any security controls  
B. Faster time to market  
C. Lower barrier to entry  
D. Guaranteed correctness of every output  
E. Requirement to train every model from scratch

**27.** A team needs steady, guaranteed throughput for a high-volume generative AI workload. Which Bedrock pricing option fits best?  
A. Free tier only  
B. Spot instances for Lambda  
C. Pay per API key  
D. Provisioned throughput

**28.** Amazon's own family of foundation models, including models for text, images, video and speech, and accessed through Amazon Bedrock, is called:  
A. Amazon Nova  
B. AWS Transform  
C. Amazon Kendra  
D. Amazon Quick

**29.** Which AI-powered assistant for work automates tasks, analyses data, builds apps and conducts research through natural-language chat, and evolved from Amazon QuickSight?  
A. Amazon Q Developer  
B. Amazon Quick  
C. Amazon Bedrock  
D. AWS Transform

## Domain 3 · Applications of Foundation Models (questions 30–47)

**30.** A chatbot repeatedly sends the same long policy document with every user question. Which feature can reduce latency and input token costs?  
A. Prompt caching  
B. Increasing temperature  
C. One-hot encoding  
D. Data augmentation

**31.** Which prompt engineering technique gives the model a few examples of the task in the prompt?  
A. Zero-shot prompting  
B. Negative prompting  
C. Few-shot prompting  
D. Stop sequences

**32.** Including examples in a prompt so the model performs a task without changing its weights is called:  
A. Distillation  
B. Continued pre-training  
C. Pre-training from scratch  
D. In-context learning

**33.** A company wants a smaller, cheaper model that keeps most of the quality of a large model for one task. Which approach fits best?  
A. Raising top-p  
B. Increasing the context window  
C. Adding more output tokens  
D. Model distillation

**34.** Which approach adds current company documents to the model's prompt at query time without changing model weights?  
A. Continued pre-training  
B. Retrieval Augmented Generation (RAG)  
C. Fine-tuning  
D. Pre-training

**35.** Which AWS services are named in the exam guide as options for storing embeddings in vector databases? (Select TWO.)  
A. Amazon DynamoDB  
B. Amazon ElastiCache  
C. Amazon Aurora  
D. Amazon Redshift  
E. Amazon OpenSearch Service

**36.** Which feature of Amazon Bedrock lets teams create reusable prompts with variables, compare variants and save versions?  
A. Prompt Management  
B. Batch inference  
C. Watermark detection  
D. Model invocation logging

**37.** A prompt says "Think step by step and explain your reasoning." Which technique is this?  
A. Prompt injection  
B. Negative prompting  
C. Chain-of-thought prompting  
D. Zero-shot classification only

**38.** An attacker hides instructions in a document that an LLM application reads, causing the model to ignore its original instructions. What is this attack called?  
A. Overfitting  
B. Tokenization  
C. Prompt injection  
D. Chunking

**39.** Which fine-tuning method trains a model on instruction and response pairs so it follows instructions better?  
A. Clustering  
B. Instruction tuning  
C. Prompt caching  
D. Dimensionality reduction

**40.** Which customisation method adapts a model to a domain using a large corpus of unlabelled domain text?  
A. Temperature adjustment  
B. Zero-shot prompting  
C. RAG  
D. Continued pre-training

**41.** Which metric is commonly used to evaluate the quality of generated summaries against reference summaries?  
A. ROUGE  B. RMSE  C. AUC  D. Precision
B. RMSE  
C. Recall at k for fraud  
D. AUC

**42.** A team uses a strong language model to score the answers produced by another model for helpfulness and correctness. What is this evaluation approach called?  
A. Hyperparameter tuning  
B. A/B deployment  
C. Confusion matrix  
D. LLM-as-a-judge

**43.** Which evaluation approach uses human reviewers to rate model outputs?  
A. Automatic token counting  
B. Data partitioning  
C. Human-in-the-loop evaluation  
D. Feature scaling

**44.** A company deploys an agent that books meetings. Which metric best measures whether the agent meets its business goal?  
A. Task completion rate  
B. GPU memory  
C. Number of model parameters  
D. Size of the training dataset

**45.** When evaluating a RAG application, which aspect should be checked?  
A. Only the size of the embedding model  B. Whether retrieved passages are relevant and the answer is grounded in them  C. Only the number of documents stored  D. Only the latency of the user interface

**46.** Which inference parameter controls randomness, where lower values make output more focused and deterministic?  
A. Temperature  
B. Epochs  
C. Batch size  
D. Learning rate

**47.** An AI agent is asked to resolve a customer issue. Which capability lets it look up the order in a backend system?  
A. Tokenization  
B. Data labelling  
C. Tool usage  
D. Normalisation

## Domain 4 · Guidelines for Responsible AI (questions 48–56)

**48.** Which feature of responsible AI means a system should work well for people of different backgrounds, languages, abilities and needs?  
A. Latency  
B. Inclusivity  
C. Elasticity  
D. Throughput

**49.** A team wants to choose a model responsibly with environmental impact in mind. Which practice is most appropriate?  
A. Always choose the largest available model  
B. Retrain from scratch for every request  
C. Ignore energy use  
D. Use the smallest model that meets the quality requirement

**50.** A generative AI tool produces an image that closely copies a copyrighted artwork. Which legal risk does this illustrate?  
A. Intellectual property infringement  
B. Underfitting  
C. Cold start  
D. Data drift

**51.** Which dataset characteristics support responsible AI? (Select TWO.)  
A. Diverse data  
B. Unreviewed labels of unknown quality  
C. Balanced representation of groups  
D. Data that excludes minority groups  
E. Data from a single narrow source only

**52.** Which method measures model performance separately for different demographic subgroups to find disparities?  
A. Token counting  
B. Subgroup analysis  
C. Batch transform  
D. Prompt caching

**53.** Which AWS tool documents a model's intended use, training data, evaluation results and limitations to support transparency?  
A. AWS AI Service Cards  
B. Amazon SageMaker Clarify  
C. Amazon SageMaker Model Dashboard  
D. Amazon SageMaker Model Cards

**54.** Why might a company limit how much detail it reveals about a model's safety rules?  
A. Safety rules cannot be documented  
B. Transparency is never useful  
C. Revealing too much can help attackers bypass protections, so safety and transparency must be balanced  
D. Laws require hiding all model information

**55.** Which human-centered design practice helps users understand why an AI system produced a result?  
A. Disabling user feedback  
B. AI decision transparency  
C. Increasing model size  
D. Removing all explanations

**56.** Which mechanism lets users rate or correct AI outputs so the system can improve?  
A. Data encryption  
B. Stop sequences  
C. User-feedback mechanisms  
D. Provisioned throughput

## Domain 5 · Security, Compliance, and Governance for AI Solutions (questions 57–65)

**57.** Which AgentCore capability manages identity, access and authentication for AI agents?  
A. Amazon Bedrock AgentCore Identity  
B. AWS Artifact  
C. Amazon Inspector  
D. AWS Trusted Advisor

**58.** Which AgentCore capability enforces deterministic, fine-grained rules about which actions or tools an agent may use?  
A. AgentCore Identity  
B. AgentCore Gateway  
C. Amazon Bedrock Guardrails  
D. Policy in AgentCore

**59.** Which practice records where training data came from, including licences?  
A. Temperature tuning  
B. Tokenization  
C. Source citation and data lineage  
D. Prompt caching

**60.** Which AWS service discovers sensitive data such as personally identifiable information in Amazon S3?  
A. Amazon Macie  
B. Amazon Comprehend PII detection  
C. Amazon Inspector  
D. AWS Config

**61.** Which of the following help detect or reduce hallucinations? (Select TWO.)  
A. Validating outputs against trusted sources  
B. Grounding answers with RAG  
C. Raising temperature to maximum  
D. Removing all retrieved context  
E. Disabling logging

**62.** Low-confidence answers from an AI assistant are sent to a human reviewer. Which hallucination-related technique does this use?  
A. Prompt caching  
B. Confidence scoring  
C. One-hot encoding  
D. Model distillation

**63.** According to the Generative AI Security Scoping Matrix, which scope describes an organisation that builds and trains its own generative AI model from scratch?  
A. Scope 3: Pre-trained models  
B. Scope 2: Enterprise app  
C. Scope 1: Consumer app  
D. Scope 5: Self-trained models

**64.** A company builds its own application on top of an existing foundation model accessed through Amazon Bedrock APIs, without fine-tuning. Which scope of the Generative AI Security Scoping Matrix is this?  
A. Scope 4  
B. Scope 1  
C. Scope 3: Pre-trained models  
D. Scope 5

**65.** A security team wants to confirm that its AWS resources, including SageMaker AI resources, follow configuration rules, and to see how configurations changed over time. Which AWS service fits?  
A. AWS Artifact  B. Amazon Inspector  C. AWS CloudTrail  D. AWS Config
B. AWS Config  
C. AWS CloudTrail  
D. AWS Artifact

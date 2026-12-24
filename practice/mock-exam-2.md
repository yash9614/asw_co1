# Mock Exam 2 · AWS Certified AI Practitioner (AIF-C01)

**Iteration 4.** 65 original questions aligned with the official AIF-C01 exam guide version 1.2 (October 29, 2026), weighted by domain: Domain 1: 13, Domain 2: 16, Domain 3: 18, Domain 4: 9, Domain 5: 9. Questions are original and were not taken from any practice test or exam dump.

- **Time:** 90 minutes.
- **Question types:** guide 1.2 lists only **multiple choice** (one correct answer) and **multiple response** (two or more correct answers; marked "Select TWO" or "Select THREE"). This mock uses both.
- **Scoring:** a multiple-response question counts only if all correct options are selected. Record results on the [scoring sheet](mock-exam-2-answers.md#scoring-sheet).

## Domain 1 · Fundamentals of AI and ML (questions 1–13)

**1.** Which term describes AI systems that plan and carry out multi-step tasks with some autonomy, using tools and memory to reach a goal?  
A. Supervised learning  
B. Agentic AI  
C. Dimensionality reduction  
D. Batch inference

**2.** A company needs a prediction for each customer every night from a file of millions of records. Latency of a few hours is acceptable. Which inferencing type fits best?  
A. Real-time inference  
B. Batch inference  
C. Streaming speech recognition  
D. Edge inference on a wearable

**3.** An application sends large documents (hundreds of MB) for processing, and each request can take up to an hour. Results can be collected later from Amazon S3. Which SageMaker AI inference option fits best?  
A. Real-time inference  
B. Serverless inference  
C. Asynchronous inference  
D. A rule-based Lambda function

**4.** Which statements correctly compare AI, ML, deep learning, generative AI and agentic AI? (Select TWO)  
A. ML is a subset of AI that learns patterns from data  
B. Deep learning uses multi-layer neural networks  
C. Generative AI is a type of unsupervised clustering only  
D. Agentic AI never uses generative models  
E. Deep learning is broader than AI

**5.** A retailer wants to group customers with similar buying behaviour, and no labels exist. Which technique fits?  
A. Regression  
B. Binary classification  
C. Clustering  
D. Reinforcement learning with rewards

**6.** When is an AI/ML solution NOT appropriate?  
A. When the task needs a fixed, exact outcome defined by rules, such as calculating sales tax  
B. When there is lots of labelled historical data for prediction  
C. When patterns must be discovered in unstructured text  
D. When recommendations should be personalised

**7.** A regulated lender must be able to explain exactly why each loan decision was made, and the data is structured and tabular. Which choice is most appropriate?  
A. A very large generative foundation model with no explanation  
B. A traditional, interpretable ML model such as logistic regression or a decision tree  
C. An image diffusion model  
D. A multi-agent system

**8.** Which AWS service is named in the exam guide as an example of a service used in the AI/ML pipeline and is an AI-powered development environment for building software?  
A. Kiro  
B. Amazon Route 53  
C. AWS Backup  
D. Amazon CloudSearch

**9.** Which data type is most suitable for forecasting next month's electricity demand?  
A. Unstructured images  
B. Time-series data  
C. Audio recordings  
D. Source code

**10.** A model performs very well on training data but poorly on new data. What is this called?  
A. Underfitting  
B. Overfitting  
C. Data labelling  
D. Tokenization

**11.** Which metric is the proportion of predicted positives that are actually positive?  
A. Recall  
B. Precision  
C. RMSE  
D. R-squared

**12.** Which of the following are business metrics for evaluating an ML solution? (Select TWO)  
A. Return on investment (ROI)  
B. F1 score  
C. Cost per user  
D. Precision  
E. AUC

**13.** Which practice belongs to MLOps?  
A. Monitoring deployed models and retraining when performance drops  
B. Manually editing predictions in production  
C. Removing version control from model code  
D. Avoiding repeatable training processes

## Domain 2 · Fundamentals of GenAI (questions 14–29)

**14.** What is a token in the context of large language models?  
A. A security credential  
B. A unit of text, such as a word or sub-word, that the model processes  
C. A database index  
D. A GPU core

**15.** A generative AI application is billed mainly by the number of input and output tokens. What is the most direct way to reduce inference cost for long conversations?  
A. Increase the temperature  
B. Reduce the length of prompts and limit output length  
C. Increase top-k  
D. Add more few-shot examples

**16.** What is context engineering?  
A. Designing the hardware that runs a model  
B. Designing and managing all the information placed in the model's context, such as instructions, retrieved documents, history, memory and tool results  
C. Encrypting prompts  
D. Labelling training data

**17.** What is the role of the Model Context Protocol (MCP)?  
A. It compresses model weights  
B. It is an open standard for connecting AI models and agents to external tools and data sources through a common interface  
C. It is a billing model  
D. It is a type of neural network layer

**18.** Which of the following are foundational agentic AI concepts named in the exam guide? (Select THREE)  
A. Memory management  
B. Tool usage  
C. Workflow orchestration  
D. One-hot encoding  
E. Min-max scaling

**19.** In a multi-agent system, one agent breaks a task into parts and assigns them to specialised agents, then combines their results. What is this agent commonly called?  
A. Supervisor (orchestrator) agent  
B. Embedding model  
C. Tokenizer  
D. Discriminator

**20.** Which disadvantage of generative AI describes producing plausible but false information?  
A. Hallucination  
B. Elasticity  
C. Scalability  
D. Determinism

**21.** Which characteristic of LLMs means the same prompt can produce different outputs?  
A. Non-determinism  
B. Idempotence  
C. Normalisation  
D. Linearity

**22.** Which business metric measures the total value a customer is expected to bring over the whole relationship?  
A. Customer lifetime value  
B. BLEU  
C. Perplexity  
D. Recall

**23.** A company wants to build a custom generative AI application using foundation models through an API, without managing infrastructure. Which service fits best?  
A. Amazon Bedrock  
B. Amazon EC2 bare metal  
C. AWS Backup  
D. Amazon Route 53

**24.** Which service is an agentic platform for deploying and operating AI agents securely at scale, working with any framework and foundation model?  
A. Amazon Bedrock AgentCore  
B. Amazon S3 Glacier  
C. AWS Budgets  
D. Amazon Polly

**25.** Which is an open-source SDK for building AI agents, listed under Developer Tools in the exam guide?  
A. Strands Agents  
B. AWS Config  
C. Amazon Macie  
D. AWS Artifact

**26.** Which of the following are advantages of using AWS generative AI services? (Select TWO)  
A. Lower barrier to entry  
B. Faster time to market  
C. Requirement to train every model from scratch  
D. No need for any security controls  
E. Guaranteed correctness of every output

**27.** A team needs steady, guaranteed throughput for a high-volume generative AI workload. Which Bedrock pricing option fits best?  
A. Provisioned throughput  
B. Free tier only  
C. Spot instances for Lambda  
D. Pay per API key

**28.** Amazon's own family of foundation models, including models for text, images, video and speech, and accessed through Amazon Bedrock, is called:  
A. Amazon Nova  
B. Amazon Quick  
C. AWS Transform  
D. Amazon Kendra

**29.** Which AI-powered assistant for work automates tasks, analyses data, builds apps and conducts research through natural-language chat, and evolved from Amazon QuickSight?  
A. Amazon Quick  
B. Amazon Textract  
C. Amazon Translate  
D. AWS Glue

## Domain 3 · Applications of Foundation Models (questions 30–47)

**30.** A chatbot repeatedly sends the same long policy document with every user question. Which feature can reduce latency and input token costs?  
A. Prompt caching  
B. Increasing temperature  
C. Data augmentation  
D. One-hot encoding

**31.** Which prompt engineering technique gives the model a few examples of the task in the prompt?  
A. Few-shot prompting  
B. Zero-shot prompting  
C. Negative prompting  
D. Stop sequences

**32.** Including examples in a prompt so the model performs a task without changing its weights is called:  
A. In-context learning  
B. Continued pre-training  
C. Distillation  
D. Pre-training from scratch

**33.** A company wants a smaller, cheaper model that keeps most of the quality of a large model for one task. Which approach fits best?  
A. Model distillation  
B. Increasing the context window  
C. Raising top-p  
D. Adding more output tokens

**34.** Which approach adds current company documents to the model's prompt at query time without changing model weights?  
A. Retrieval Augmented Generation (RAG)  
B. Fine-tuning  
C. Continued pre-training  
D. Pre-training

**35.** Which AWS services are named in the exam guide as options for storing embeddings in vector databases? (Select TWO)  
A. Amazon OpenSearch Service  
B. Amazon Aurora  
C. Amazon GuardDuty  
D. AWS Backup  
E. Amazon Route 53

**36.** Which feature of Amazon Bedrock lets teams create reusable prompts with variables, compare variants and save versions?  
A. Prompt Management  
B. Model invocation logging  
C. Watermark detection  
D. Batch inference

**37.** A prompt says "Think step by step and explain your reasoning." Which technique is this?  
A. Chain-of-thought prompting  
B. Negative prompting  
C. Zero-shot classification only  
D. Prompt injection

**38.** An attacker hides instructions in a document that an LLM application reads, causing the model to ignore its original instructions. What is this attack called?  
A. Prompt injection  
B. Overfitting  
C. Tokenization  
D. Chunking

**39.** Which fine-tuning method trains a model on instruction and response pairs so it follows instructions better?  
A. Instruction tuning  
B. Clustering  
C. Dimensionality reduction  
D. Prompt caching

**40.** Which customisation method adapts a model to a domain using a large corpus of unlabelled domain text?  
A. Continued pre-training  
B. Zero-shot prompting  
C. RAG  
D. Temperature adjustment

**41.** Which metric is commonly used to evaluate machine translation quality?  
A. BLEU  
B. RMSE  
C. AUC  
D. Recall at k for fraud

**42.** A team uses a strong language model to score the answers produced by another model for helpfulness and correctness. What is this evaluation approach called?  
A. LLM-as-a-judge  
B. A/B deployment  
C. Confusion matrix  
D. Hyperparameter tuning

**43.** Which evaluation approach uses human reviewers to rate model outputs?  
A. Human-in-the-loop evaluation  
B. Automatic token counting  
C. Data partitioning  
D. Feature scaling

**44.** A company deploys an agent that books meetings. Which metric best measures whether the agent meets its business goal?  
A. Task completion rate  
B. Number of model parameters  
C. Size of the training dataset  
D. GPU memory

**45.** When evaluating a RAG application, which aspect should be checked?  
A. Whether retrieved passages are relevant and the answer is grounded in them  
B. Only the number of documents stored  
C. Only the colour of the user interface  
D. Only the size of the embedding model

**46.** Which inference parameter controls randomness, where lower values make output more focused and deterministic?  
A. Temperature  
B. Batch size  
C. Learning rate  
D. Epochs

**47.** An AI agent is asked to resolve a customer issue. Which capability lets it look up the order in a backend system?  
A. Tool usage  
B. Tokenization  
C. Normalisation  
D. Data labelling

## Domain 4 · Guidelines for Responsible AI (questions 48–56)

**48.** Which feature of responsible AI means a system should work well for people of different backgrounds, languages, abilities and needs?  
A. Inclusivity  
B. Throughput  
C. Latency  
D. Elasticity

**49.** A team wants to choose a model responsibly with environmental impact in mind. Which practice is most appropriate?  
A. Use the smallest model that meets the quality requirement  
B. Always choose the largest available model  
C. Retrain from scratch for every request  
D. Ignore energy use

**50.** A generative AI tool produces an image that closely copies a copyrighted artwork. Which legal risk does this illustrate?  
A. Intellectual property infringement  
B. Underfitting  
C. Cold start  
D. Data drift

**51.** Which dataset characteristics support responsible AI? (Select TWO)  
A. Diverse data  
B. Balanced representation of groups  
C. Data from a single narrow source only  
D. Unreviewed labels of unknown quality  
E. Data that excludes minority groups

**52.** Which method measures model performance separately for different demographic subgroups to find disparities?  
A. Subgroup analysis  
B. Token counting  
C. Prompt caching  
D. Batch transform

**53.** Which AWS tool documents a model's intended use, training data, evaluation results and limitations to support transparency?  
A. Amazon SageMaker Model Cards  
B. Amazon Polly  
C. AWS Budgets  
D. Amazon Translate

**54.** Why might a company limit how much detail it reveals about a model's safety rules?  
A. Revealing too much can help attackers bypass protections, so safety and transparency must be balanced  
B. Transparency is never useful  
C. Safety rules cannot be documented  
D. Laws require hiding all model information

**55.** Which human-centered design practice helps users understand why an AI system produced a result?  
A. AI decision transparency  
B. Increasing model size  
C. Removing all explanations  
D. Disabling user feedback

**56.** Which mechanism lets users rate or correct AI outputs so the system can improve?  
A. User-feedback mechanisms  
B. Provisioned throughput  
C. Stop sequences  
D. Data encryption

## Domain 5 · Security, Compliance, and Governance for AI Solutions (questions 57–65)

**57.** Which AgentCore capability manages identity, access and authentication for AI agents?  
A. Amazon Bedrock AgentCore Identity  
B. Amazon S3 Glacier  
C. AWS Cost Explorer  
D. Amazon Polly

**58.** Which AgentCore capability enforces deterministic, fine-grained rules about which actions or tools an agent may use?  
A. Policy in AgentCore  
B. Amazon Quick Sight  
C. Amazon Rekognition  
D. AWS Glue DataBrew

**59.** Which practice records where training data came from, including licences?  
A. Source citation and data lineage  
B. Prompt caching  
C. Temperature tuning  
D. Tokenization

**60.** Which AWS service discovers sensitive data such as personally identifiable information in Amazon S3?  
A. Amazon Macie  
B. Amazon Polly  
C. Amazon Lex  
D. AWS Lambda

**61.** Which of the following help detect or reduce hallucinations? (Select TWO)  
A. Grounding answers with RAG  
B. Validating outputs against trusted sources  
C. Raising temperature to maximum  
D. Removing all retrieved context  
E. Disabling logging

**62.** Low-confidence answers from an AI assistant are sent to a human reviewer. Which hallucination-related technique does this use?  
A. Confidence scoring  
B. Prompt caching  
C. One-hot encoding  
D. Model distillation

**63.** According to the Generative AI Security Scoping Matrix, which scope describes an organisation that builds and trains its own generative AI model from scratch?  
A. Scope 1: Consumer app  
B. Scope 2: Enterprise app  
C. Scope 3: Pre-trained models  
D. Scope 5: Self-trained models

**64.** A company builds its own application on top of an existing foundation model accessed through Amazon Bedrock APIs, without fine-tuning. Which scope of the Generative AI Security Scoping Matrix is this?  
A. Scope 1  
B. Scope 3: Pre-trained models  
C. Scope 4  
D. Scope 5

**65.** Which AWS service lets you download compliance reports such as SOC and ISO reports?  
A. AWS Artifact  
B. Amazon Transcribe  
C. Amazon Kendra  
D. Amazon Personalize

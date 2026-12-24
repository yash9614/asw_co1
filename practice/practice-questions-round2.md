# Practice Questions — Round 2

More original AIF-C01-style questions, including **multiple response** (choose two or more), **ordering** and **matching** items like those on the exam. Try them before reading the [answers](#answers).

| Section | Questions | Domain |
|---|---|---|
| [AI and ML fundamentals](#ai-and-ml-fundamentals) | R1–R11 | Domain 1 |
| [Generative AI fundamentals](#generative-ai-fundamentals) | R12–R24 | Domain 2 |
| [Foundation model applications](#foundation-model-applications) | R25–R39 | Domain 3 |
| [Responsible AI](#responsible-ai) | R40–R47 | Domain 4 |
| [Security, compliance and governance](#security-compliance-and-governance) | R48–R55 | Domain 5 |

## AI and ML fundamentals

**R1.** Which SageMaker built-in algorithm is designed for anomaly detection on tabular data?  
A. K-means  B. Random Cut Forest  C. DeepAR  D. PCA

**R2.** Which SageMaker built-in algorithm forecasts time series?  
A. DeepAR  B. Linear Learner  C. Semantic segmentation  D. Sequence-to-sequence

**R3.** A model labels every pixel in an image as road, car or pedestrian. Which problem type is this?  
A. Image classification  B. Object detection  C. Semantic segmentation  D. Clustering

**R4. (Multiple response)** Which TWO are examples of unsupervised learning tasks?  
A. Customer segmentation  B. Spam classification  C. Dimensionality reduction  D. House price prediction  E. Next-word generation with labels

**R5. (Multiple response)** Which TWO describe small language models as presented in the course?  
A. Lower compute and memory needs  B. Best for the most complex reasoning tasks  C. Suitable for mobile and edge devices  D. Always more accurate than LLMs

**R6. (Ordering)** Put these ML workflow stages in order.  
1. Model deployment  2. Data collection  3. Model training and tuning  4. Data preparation  5. Monitoring

**R7.** A phone survey reports higher satisfaction than an online form for the same service. Which bias is most likely?  
A. Measurement bias  B. Selection bias  C. Confirmation bias  D. Sampling only

**R8.** Which metric is most useful when large prediction errors are especially costly?  
A. MAE  B. RMSE  C. Accuracy  D. R²

**R9.** A model has high bias and low variance. What does this usually mean?  
A. Overfitting  B. Underfitting  C. Perfect fit  D. Data leakage

**R10. (Matching)** Match each learning type to its description.  
1. Reinforcement learning  2. Semi-supervised learning  3. Self-supervised learning  
A. Generates its own labels from the data (pretext task)  B. Learns from rewards in an environment  C. Uses a small labelled set plus many unlabeled records

**R11.** Which SageMaker feature runs many training jobs with different hyperparameter values to optimise an objective metric?  
A. Automatic Model Tuning  B. Model Monitor  C. Feature Store  D. Ground Truth

## Generative AI fundamentals

**R12.** What is an embedding?  
A. A numeric vector representing meaning  B. A type of GPU  C. A prompt template  D. A guardrail policy

**R13.** What does the context window limit?  
A. Number of users  B. Tokens the model can consider in one request  C. Number of models  D. Storage size

**R14.** Which AWS option is commonly used as a vector store for semantic search at scale?  
A. Amazon OpenSearch Service  B. Amazon Polly  C. AWS Artifact  D. Amazon Transcribe

**R15.** A team already uses PostgreSQL and wants to store embeddings next to relational data. Which option fits?  
A. Aurora PostgreSQL with pgvector  B. Amazon Kendra  C. Amazon Lex  D. AWS Glue

**R16. (Multiple response)** Which TWO usually increase the cost of a Bedrock on-demand request?  
A. More input tokens  B. Lower temperature  C. More output tokens  D. Changing top-k

**R17.** Which pricing option suits steady, high-volume Bedrock traffic that needs guaranteed throughput?  
A. On-demand  B. Provisioned throughput  C. Free tier only  D. Spot instances

**R18.** Which statement about RAG is correct?  
A. It retrains the model on company data  B. It retrieves relevant documents and adds them to the prompt  C. It only works for images  D. It removes the need for a foundation model

**R19. (Ordering)** Put the RAG steps in order for answering a question.  
1. Foundation model generates an answer  2. Embed the user question  3. Retrieve similar chunks  4. Build a prompt with retrieved context

**R20.** What do Bedrock Agents add?  
A. Ability to plan steps and call APIs or functions to complete tasks  B. Speech synthesis  C. Image labelling only  D. Data warehouse storage

**R21. (Multiple response)** Which TWO are Bedrock Guardrails capabilities?  
A. Denied topics  B. Automatic model retraining  C. Sensitive information (PII) filters  D. Cluster autoscaling

**R22.** Which no-code playground lets you build small generative AI apps?  
A. PartyRock  B. Amazon Fraud Detector  C. AWS Config  D. Amazon Forecast

**R23. (Matching)** Match Amazon Q variants to uses.  
1. Amazon Q Business  2. Amazon Q Developer  3. Amazon Q in QuickSight  
A. Code completion and troubleshooting  B. Natural-language questions and visuals in BI dashboards  C. Answers from enterprise data with permissions

**R24.** Which feature of Amazon Q Business lets admins control responses for specific topics?  
A. Topic-level admin controls  B. Lexicons  C. Recipes  D. Model Cards

## Foundation model applications

**R25.** Which prompt component sets constraints such as "keep the answer under 200 words"?  
A. Output indicator  B. Context  C. Input data  D. Negative prompt

**R26.** Which technique tells the model what to avoid, such as technical jargon?  
A. Negative prompting  B. Zero-shot  C. RAG  D. Distillation

**R27.** Which prompting technique gives no examples?  
A. Zero-shot  B. One-shot  C. Few-shot  D. Fine-tuning

**R28.** Providing exactly one example in a prompt is called:  
A. One-shot (single-shot)  B. Zero-shot  C. Chain-of-thought  D. Continued pre-training

**R29. (Multiple response)** Which TWO inference parameters control output diversity?  
A. Temperature  B. Top-p  C. Region  D. IAM role

**R30.** A company has a large unlabelled corpus of legal documents and wants the model to learn legal language. Which customisation fits best?  
A. Continued pre-training  B. Zero-shot prompting  C. Lowering top-k  D. Batch transform

**R31.** Which approach creates a smaller, faster model that mimics a larger one?  
A. Distillation  B. RAG  C. Prompt templates  D. Guardrails

**R32.** Which metric is commonly used for summarisation quality?  
A. ROUGE  B. BLEU  C. RMSE  D. AUC

**R33.** Which metric measures semantic similarity using embeddings?  
A. BERTScore  B. MAPE  C. Accuracy  D. F1 only

**R34.** Lower perplexity generally indicates:  
A. Better language modelling  B. Worse language modelling  C. Higher latency  D. More bias

**R35. (Ordering)** Order these customisation approaches from least to most effort in typical cases.  
1. Fine-tuning  2. Prompt engineering  3. Continued pre-training

**R36. (Matching)** Match the evaluation method to its description.  
1. Automatic evaluation  2. Human evaluation  3. Business metrics  
A. Reviewers rate outputs  B. Metrics computed on benchmark or custom datasets  C. Measures such as user satisfaction or conversion

**R37.** Which Bedrock feature lets you compare models using automatic or human evaluation?  
A. Model evaluation  B. Knowledge Bases  C. PartyRock  D. Guardrails

**R38.** Which is a benefit of prompt templates?  
A. Consistent prompts across tasks  B. Automatic fine-tuning  C. Free inference  D. Removing hallucinations completely

**R39. (Multiple response)** Which TWO help reduce hallucinations?  
A. Grounding answers with RAG  B. Raising temperature to maximum  C. Guardrails with grounding checks  D. Removing all context

## Responsible AI

**R40. (Multiple response)** Which TWO are dimensions of responsible AI?  
A. Fairness  B. Explainability  C. Vendor lock-in  D. Instance size

**R41.** Which AWS documents describe intended uses, limitations and responsible AI design of AWS AI services?  
A. AWS AI Service Cards  B. AWS pricing pages  C. CloudFormation templates  D. IAM policies

**R42.** Which Clarify output explains a single prediction?  
A. Local explanation  B. Global explanation  C. Model Card  D. Recipe

**R43.** Which plot shows how changing a feature value affects model predictions?  
A. Partial dependence plot  B. Confusion matrix  C. ROC curve  D. Histogram only

**R44.** Which service routes low-confidence predictions to human reviewers?  
A. Amazon A2I  B. Amazon Polly  C. Amazon Translate  D. AWS KMS

**R45. (Multiple response)** Which TWO help detect or monitor bias?  
A. SageMaker Clarify  B. SageMaker Model Monitor bias drift  C. Amazon Polly lexicons  D. Amazon Translate custom terminology

**R46.** Which model type is generally easier to interpret directly?  
A. Decision tree  B. Deep neural network  C. Large ensemble  D. LLM

**R47. (Matching)** Match the term.  
1. Toxicity  2. Hallucination  3. Transparency  
A. Fabricated but plausible output  B. Harmful or offensive output  C. Sharing information about how a system works and its limits

## Security, compliance and governance

**R48.** Which service discovers sensitive data such as PII in Amazon S3?  
A. Amazon Macie  B. Amazon Kendra  C. Amazon Lex  D. Amazon Forecast

**R49.** Which service automates evidence collection for audits?  
A. AWS Audit Manager  B. Amazon Rekognition  C. Amazon Personalize  D. PartyRock

**R50.** Which service tracks resource configuration changes for compliance?  
A. AWS Config  B. Amazon Transcribe  C. Amazon Q Apps  D. Amazon Comprehend

**R51.** Which service lets you connect privately to AWS services without traversing the public internet?  
A. AWS PrivateLink  B. Amazon Polly  C. Amazon Translate  D. AWS Artifact

**R52.** A prompt from a user tries to make a chatbot ignore its safety instructions. What is this attack called?  
A. Prompt injection  B. Overfitting  C. Data drift  D. Tokenization

**R53. (Multiple response)** Which TWO are customer responsibilities under the shared responsibility model for managed AI services?  
A. Managing IAM access to data  B. Physical security of data centres  C. Classifying and protecting customer data  D. Maintaining AWS global network hardware

**R54. (Multiple response)** Which TWO help protect data used by AI systems?  
A. Encryption at rest with KMS  B. Public S3 buckets  C. Least-privilege IAM policies  D. Sharing credentials in prompts

**R55. (Matching)** Match the governance need to the tool.  
1. Download compliance reports  2. Record API activity  3. Track ML artifact lineage  
A. AWS CloudTrail  B. SageMaker ML Lineage Tracking  C. AWS Artifact

---

## Answers

| Q | Answer | Explanation |
|---|---|---|
| R1 | B | Random Cut Forest detects anomalies. [03](../notes/03-sagemaker.md) |
| R2 | A | DeepAR is for time-series forecasting. |
| R3 | C | Pixel-level labelling is semantic segmentation. |
| R4 | A, C | Segmentation (clustering) and dimensionality reduction use unlabeled data. |
| R5 | A, C | SLMs are lightweight and suited to mobile/edge. [01](../notes/01-ai-ml-fundamentals.md) |
| R6 | 2 → 4 → 3 → 1 → 5 | Collect, prepare, train/tune, deploy, monitor. |
| R7 | A | Different collection methods causing different results is measurement bias. |
| R8 | B | RMSE penalises large errors more. |
| R9 | B | High bias, low variance is underfitting. |
| R10 | 1-B, 2-C, 3-A | Definitions of each learning type. |
| R11 | A | AMT optimises hyperparameters. |
| R12 | A | Embeddings are vectors representing meaning. [10](../notes/10-vector-stores-and-genai-building-blocks.md) |
| R13 | B | Context window is measured in tokens. |
| R14 | A | OpenSearch supports vector search. |
| R15 | A | pgvector adds vector search to PostgreSQL. |
| R16 | A, C | On-demand pricing is based on input and output tokens. [09](../notes/09-amazon-bedrock.md) |
| R17 | B | Provisioned throughput gives committed capacity. |
| R18 | B | RAG retrieves context without retraining. |
| R19 | 2 → 3 → 4 → 1 | Embed question, retrieve, build prompt, generate. |
| R20 | A | Agents plan and call actions. |
| R21 | A, C | Guardrails include denied topics and sensitive information filters. |
| R22 | A | PartyRock is a no-code GenAI playground. |
| R23 | 1-C, 2-A, 3-B | Q variants. [02](../notes/02-generative-ai-fundamentals.md) |
| R24 | A | Admin controls include topic-level controls. |
| R25 | A | Output indicator specifies format or length. [05](../notes/05-foundation-model-applications.md) |
| R26 | A | Negative prompts state what to avoid. |
| R27 | A | Zero-shot uses no examples. |
| R28 | A | One example is one-shot. |
| R29 | A, B | Temperature and top-p affect diversity. |
| R30 | A | Continued pre-training uses unlabelled domain data. |
| R31 | A | Distillation trains a smaller model from a larger one. |
| R32 | A | ROUGE for summarisation. |
| R33 | A | BERTScore uses embeddings. |
| R34 | A | Lower perplexity is better. |
| R35 | 2 → 1 → 3 | Prompting is least effort; continued pre-training needs large corpora. |
| R36 | 1-B, 2-A, 3-C | Evaluation methods. |
| R37 | A | Bedrock model evaluation supports automatic and human evaluation. |
| R38 | A | Templates give consistency. |
| R39 | A, C | Grounding reduces hallucinations. [06](../notes/06-responsible-ai.md) |
| R40 | A, B | Fairness and explainability are responsible AI dimensions. |
| R41 | A | AI Service Cards document responsible AI details. |
| R42 | A | Local explanations explain one prediction. |
| R43 | A | Partial dependence plots. |
| R44 | A | A2I adds human review. |
| R45 | A, B | Clarify and bias drift monitoring. |
| R46 | A | Trees are relatively interpretable. |
| R47 | 1-B, 2-A, 3-C | Definitions. |
| R48 | A | Macie finds sensitive data in S3. [07](../notes/07-security-compliance-governance.md) |
| R49 | A | Audit Manager collects audit evidence. |
| R50 | A | Config tracks configuration compliance. |
| R51 | A | PrivateLink provides private connectivity. |
| R52 | A | Prompt injection manipulates model instructions. |
| R53 | A, C | Customers manage access and their data. |
| R54 | A, C | Encryption and least privilege. |
| R55 | 1-C, 2-A, 3-B | Artifact, CloudTrail, lineage tracking. |

Back to [practice questions round 1](practice-questions.md) · [mock exam](mock-exam.md)

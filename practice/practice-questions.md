# Practice Questions (AIF-C01 style)

Original practice questions written for this repo, not exam dumps. Try each one before opening the answer. Review links point to the notes.

| Section | Questions |
|---|---|
| [Domain 1 · AI and ML fundamentals](#domain-1--ai-and-ml-fundamentals) | Q1–Q12 |
| [Domain 2 · Generative AI fundamentals](#domain-2--generative-ai-fundamentals) | Q13–Q20 |
| [Domain 3 · Foundation model applications](#domain-3--foundation-model-applications) | Q21–Q29 |
| [Domain 4 · Responsible AI](#domain-4--responsible-ai) | Q30–Q34 |
| [Domain 5 · Security, compliance and governance](#domain-5--security-compliance-and-governance) | Q35–Q40 |

## Domain 1 · AI and ML fundamentals

**Q1.** Which option correctly orders the terms from broadest to narrowest?  
A. ML → AI → deep learning  B. AI → ML → deep learning  C. Deep learning → ML → AI  D. AI → deep learning → ML

**Q2.** A retailer wants to group customers by purchasing behaviour without predefined labels. Which learning type fits?  
A. Supervised classification  B. Regression  C. Unsupervised clustering  D. Reinforcement learning

**Q3.** A model predicts house prices. Which metric measures the average absolute error?  
A. Accuracy  B. MAE  C. F1  D. AUC

**Q4.** A model scores 99% on training data but 70% on new data. What is the most likely issue?  
A. Underfitting  B. Overfitting  C. Data leakage in test set only  D. High bias

**Q5.** Which dataset split is used to tune hyperparameters?  
A. Training  B. Validation  C. Test  D. Production

**Q6.** A fraud team needs predictions on each transaction within milliseconds. Which inference type fits?  
A. Batch  B. Real-time  C. Offline reporting  D. Scheduled ETL

**Q7.** A company wants to calculate sales tax, which follows a fixed formula. What is the best approach?  
A. Train a regression model  B. Use a foundation model  C. Use rule-based logic  D. Use clustering

**Q8.** Which technique lets a model learn from data by creating its own labels, as BERT does by predicting masked words?  
A. Self-supervised learning  B. Reinforcement learning  C. Supervised regression  D. Clustering

**Q9.** Which SageMaker feature helps business analysts build ML models without code?  
A. SageMaker Canvas  B. SageMaker Ground Truth  C. SageMaker Pipelines  D. SageMaker Role Manager

**Q10.** Which SageMaker inference option is best for large payloads up to 1 GB with processing times up to an hour, with near real-time needs?  
A. Real-time  B. Serverless  C. Asynchronous  D. Batch transform

**Q11.** Which service monitors deployed models for data drift and model quality drift?  
A. SageMaker Model Monitor  B. SageMaker Data Wrangler  C. Amazon Textract  D. Amazon Polly

**Q12.** Out of 100 predictions: TP = 40, FP = 10, FN = 20, TN = 30. What is recall?  
A. 0.80  B. 0.67  C. 0.70  D. 0.57

## Domain 2 · Generative AI fundamentals

**Q13.** Why can the same prompt produce different answers from an LLM?  
A. The model retrains each time  B. Next tokens are sampled from a probability distribution  C. The prompt changes automatically  D. The model stores previous answers

**Q14.** Which parameter most directly controls randomness of generated output?  
A. Temperature  B. Max tokens only  C. Stop sequence  D. Batch size

**Q15.** A company wants to build a generative AI chatbot using foundation models from several providers through an API, without managing infrastructure. Which service fits?  
A. Amazon Bedrock  B. Amazon Rekognition  C. Amazon Forecast  D. AWS Glue

**Q16.** Employees want conversational answers from internal documents, respecting their access permissions. Which service fits best?  
A. Amazon Q Developer  B. Amazon Q Business  C. Amazon Polly  D. Amazon Translate

**Q17.** Which statement about hallucinations is correct?  
A. They are always caused by low temperature  B. They are plausible but incorrect outputs  C. They occur only in image models  D. They are the same as latency

**Q18.** Which model family generates images by learning to reverse a process of adding noise?  
A. Diffusion models  B. Linear regression  C. K-means  D. Decision trees

**Q19.** Which factor does **not** influence prompt latency, according to the course notes?  
A. Model size  B. Number of output tokens  C. Temperature  D. Number of input tokens

**Q20.** Which AWS offering is a no-code playground for experimenting with generative AI apps?  
A. PartyRock  B. Amazon Textract  C. Amazon Kendra  D. AWS Artifact

## Domain 3 · Foundation model applications

**Q21.** A prompt includes three examples of input and desired output. Which technique is this?  
A. Zero-shot  B. Few-shot  C. Negative prompting  D. Fine-tuning

**Q22.** A prompt says "Think through the problem step by step." Which technique is this?  
A. Chain-of-thought  B. Zero-shot  C. One-shot  D. Embedding

**Q23.** A support bot must answer using the latest product manuals stored in S3, with citations, without retraining the model. What is the best approach?  
A. Continued pre-training  B. Retrieval Augmented Generation  C. Increase temperature  D. Fine-tune on old manuals

**Q24.** A company wants the model to consistently write in its brand voice and has thousands of labelled examples. Which approach fits best?  
A. Zero-shot prompting only  B. Fine-tuning  C. Lowering max tokens  D. Batch inference

**Q25.** Which metric is commonly used to evaluate machine translation quality?  
A. BLEU  B. RMSE  C. Silhouette score  D. Recall only

**Q26.** Which metric is commonly used to evaluate summarisation?  
A. ROUGE  B. AUC  C. MAE  D. Accuracy

**Q27.** Which prompt component tells the model what **not** to include?  
A. Negative prompt  B. Input data  C. Context  D. Stop sequence

**Q28.** Which prompt component describes the audience, such as "for 10th grade students"?  
A. Context  B. Output indicator  C. Negative prompt  D. Token

**Q29.** Which evaluation method uses people to rate outputs for helpfulness and safety?  
A. Human evaluation  B. Confusion matrix only  C. Cross-validation  D. Hyperparameter tuning

## Domain 4 · Responsible AI

**Q30.** A facial recognition model is trained mostly on one demographic group. Which bias is this?  
A. Sampling bias  B. Measurement bias  C. Confirmation bias  D. No bias

**Q31.** Which SageMaker feature detects bias and explains predictions using SHAP values?  
A. SageMaker Clarify  B. SageMaker Canvas  C. SageMaker Studio  D. SageMaker JumpStart

**Q32.** Which tool documents a model's intended use, risk rating, training details and limitations for audits?  
A. SageMaker Model Cards  B. Amazon Polly  C. Amazon Translate  D. AWS Lambda

**Q33.** A bank wants low-confidence loan decisions reviewed by people before final approval. Which service helps?  
A. Amazon A2I  B. Amazon Forecast  C. Amazon Kendra  D. Amazon Comprehend

**Q34.** Which statement describes a trade-off of complex deep learning models?  
A. They are always easy to explain  B. They can be accurate but harder to interpret  C. They cannot be biased  D. They need no data

## Domain 5 · Security, compliance and governance

**Q35.** Which service manages encryption keys for data at rest?  
A. AWS KMS  B. Amazon Polly  C. Amazon Kendra  D. AWS Glue

**Q36.** Which service records API calls for auditing?  
A. AWS CloudTrail  B. Amazon Transcribe  C. Amazon Personalize  D. Amazon Lex

**Q37.** Which service helps download AWS compliance reports?  
A. AWS Artifact  B. Amazon Rekognition  C. Amazon Forecast  D. Amazon Q Apps

**Q38.** Which feature helps block harmful content and denied topics in Bedrock applications?  
A. Guardrails for Amazon Bedrock  B. SageMaker Feature Store  C. Amazon Translate  D. AWS Batch

**Q39.** How does Amazon Q Business ensure users only receive answers from content they are allowed to see?  
A. It ignores permissions  B. It uses user identity and permissions, managed through IAM Identity Center  C. It encrypts all answers  D. It uses batch inference

**Q40.** Which principle means granting only the permissions needed to perform a task?  
A. Least privilege  B. High availability  C. Eventual consistency  D. Elasticity

---

## Answers

| Q | Answer | Explanation |
|---|---|---|
| 1 | B | AI contains ML, and ML contains deep learning. [01](../notes/01-ai-ml-fundamentals.md#key-terms) |
| 2 | C | Grouping unlabeled data by similarity is clustering. [01](../notes/01-ai-ml-fundamentals.md#learning-types) |
| 3 | B | MAE is the average absolute error; accuracy, F1 and AUC are classification metrics. [01](../notes/01-ai-ml-fundamentals.md#evaluation-metrics) |
| 4 | B | Great training performance with poor generalisation is overfitting (high variance). |
| 5 | B | Validation data tunes hyperparameters; test data is for final evaluation. |
| 6 | B | Real-time inference serves low-latency predictions. |
| 7 | C | Fixed rules do not need ML. |
| 8 | A | Self-supervised learning creates labels from the data itself. |
| 9 | A | SageMaker Canvas is no-code ML. [03](../notes/03-sagemaker.md) |
| 10 | C | Asynchronous inference supports large payloads and long processing. |
| 11 | A | Model Monitor tracks data quality, model quality, bias and feature attribution drift. |
| 12 | B | Recall = TP/(TP+FN) = 40/60 ≈ 0.67. |
| 13 | B | Token sampling makes generation non-deterministic. [02](../notes/02-generative-ai-fundamentals.md) |
| 14 | A | Temperature controls randomness. |
| 15 | A | Bedrock provides managed access to foundation models via API. |
| 16 | B | Amazon Q Business answers from enterprise data respecting permissions. |
| 17 | B | Hallucinations are plausible but incorrect outputs. |
| 18 | A | Diffusion models denoise from random noise. |
| 19 | C | The notes state latency is not influenced by temperature, top-p or top-k. |
| 20 | A | PartyRock is a no-code generative AI playground. |
| 21 | B | A few examples means few-shot prompting. [05](../notes/05-foundation-model-applications.md) |
| 22 | A | Step-by-step reasoning is chain-of-thought. |
| 23 | B | RAG retrieves current documents without retraining. |
| 24 | B | Fine-tuning on labelled examples adapts style and behaviour. |
| 25 | A | BLEU evaluates translation. |
| 26 | A | ROUGE evaluates summarisation. |
| 27 | A | Negative prompts specify what to avoid. |
| 28 | A | Context gives background such as the audience. |
| 29 | A | Human evaluation rates outputs subjectively. |
| 30 | A | Under-representation of groups is sampling bias. [06](../notes/06-responsible-ai.md) |
| 31 | A | Clarify detects bias and explains predictions. |
| 32 | A | Model Cards document models for governance. |
| 33 | A | Amazon A2I routes predictions to human reviewers. |
| 34 | B | Complex models can be accurate but less interpretable. |
| 35 | A | KMS manages encryption keys. [07](../notes/07-security-compliance-governance.md) |
| 36 | A | CloudTrail logs API activity. |
| 37 | A | Artifact provides compliance reports. |
| 38 | A | Bedrock Guardrails filter content and block topics. |
| 39 | B | Q Business respects user permissions via IAM Identity Center. |
| 40 | A | Least privilege limits access to what is needed. |

Next: [round 2 questions](practice-questions-round2.md) · [mock exam](mock-exam.md)

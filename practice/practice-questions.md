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
A. AI → deep learning → ML  B. ML → AI → deep learning  C. Deep learning → ML → AI  D. AI → ML → deep learning

**Q2.** A retailer wants to group customers by purchasing behaviour without predefined labels. Which learning type fits?  
A. Unsupervised clustering  B. Supervised classification  C. Reinforcement learning  D. Regression

**Q3.** A model predicts house prices. Which metric measures the average absolute error?  
A. F1  B. MAE  C. AUC  D. Accuracy

**Q4.** A model scores 99% on training data but 70% on new data. What is the most likely issue?  
A. Data leakage in test set only  B. Underfitting  C. Overfitting  D. High bias

**Q5.** Which dataset split is used to tune hyperparameters?  
A. Production  B. Test  C. Training  D. Validation

**Q6.** A fraud team needs predictions on each transaction within milliseconds. Which inference type fits?  
A. Real-time  B. Offline reporting  C. Scheduled ETL  D. Batch

**Q7.** A company wants to calculate sales tax, which follows a fixed formula. What is the best approach?  
A. Train a regression model  B. Use clustering  C. Use rule-based logic  D. Use a foundation model

**Q8.** Which technique lets a model learn from data by creating its own labels, as BERT does by predicting masked words?  
A. Supervised regression  B. Self-supervised learning  C. Reinforcement learning  D. Clustering

**Q9.** Which SageMaker feature helps business analysts build ML models without code?  
A. SageMaker Role Manager  B. SageMaker Canvas  C. SageMaker Ground Truth  D. SageMaker Pipelines

**Q10.** Which SageMaker inference option is best for large payloads up to 1 GB with processing times up to an hour, with near real-time needs?  
A. Serverless  B. Real-time  C. Batch transform  D. Asynchronous

**Q11.** Which service monitors deployed models for data drift and model quality drift?  
A. Amazon Textract  B. SageMaker Data Wrangler  C. SageMaker Model Monitor  D. Amazon Polly

**Q12.** Out of 100 predictions: TP = 40, FP = 10, FN = 20, TN = 30. What is recall?  
A. 0.67  B. 0.80  C. 0.57  D. 0.70

## Domain 2 · Generative AI fundamentals

**Q13.** Why can the same prompt produce different answers from an LLM?  
A. The model retrains each time  B. Next tokens are sampled from a probability distribution  C. The prompt changes automatically  D. The model stores previous answers

**Q14.** Which parameter most directly controls randomness of generated output?  
A. Stop sequence  B. Max tokens only  C. Batch size  D. Temperature

**Q15.** A company wants to build a generative AI chatbot using foundation models from several providers through an API, without managing infrastructure. Which service fits?  
A. Amazon Bedrock  B. Amazon Rekognition  C. AWS Glue  D. Amazon Forecast

**Q16.** Employees want conversational answers from internal documents, respecting their access permissions. Which service fits best?  
A. Amazon Q Developer  B. Amazon Polly  C. Amazon Q Business  D. Amazon Translate

**Q17.** Which statement about hallucinations is correct?  
A. They occur only in image models  B. They are always caused by low temperature  C. They are the same as latency  D. They are plausible but incorrect outputs

**Q18.** Which model family generates images by learning to reverse a process of adding noise?  
A. Linear regression  B. Diffusion models  C. K-means  D. Decision trees

**Q19.** Which factor does **not** influence prompt latency, according to the course notes?  
A. Number of output tokens  B. Model size  C. Temperature  D. Number of input tokens

**Q20.** Which AWS offering is a no-code playground for experimenting with generative AI apps?  
A. PartyRock  B. Amazon Kendra  C. Amazon Textract  D. AWS Artifact

## Domain 3 · Foundation model applications

**Q21.** A prompt includes three examples of input and desired output. Which technique is this?  
A. Zero-shot  B. Negative prompting  C. Fine-tuning  D. Few-shot

**Q22.** A prompt says "Think through the problem step by step." Which technique is this?  
A. Embedding  B. One-shot  C. Chain-of-thought  D. Zero-shot

**Q23.** A support bot must answer using the latest product manuals stored in S3, with citations, without retraining the model. What is the best approach?  
A. Fine-tune on old manuals  B. Retrieval Augmented Generation  C. Continued pre-training  D. Increase temperature

**Q24.** A company wants the model to consistently write in its brand voice and has thousands of labelled examples. Which approach fits best?  
A. Fine-tuning  B. Zero-shot prompting only  C. Lowering max tokens  D. Batch inference

**Q25.** Which metric is commonly used to evaluate machine translation quality?  
A. RMSE  B. BLEU  C. Recall only  D. Silhouette score

**Q26.** Which metric is commonly used to evaluate summarisation?  
A. Accuracy  B. AUC  C. ROUGE  D. MAE

**Q27.** Which prompt component tells the model what **not** to include?  
A. Input data  B. Context  C. Stop sequence  D. Negative prompt

**Q28.** Which prompt component describes the audience, such as "for 10th grade students"?  
A. Context  B. Output indicator  C. Negative prompt  D. Token

**Q29.** Which evaluation method uses people to rate outputs for helpfulness and safety?  
A. Human evaluation  B. Hyperparameter tuning  C. Cross-validation  D. Confusion matrix only

## Domain 4 · Responsible AI

**Q30.** A facial recognition model is trained mostly on one demographic group. Which bias is this?  
A. Confirmation bias  B. Sampling bias  C. No bias  D. Measurement bias

**Q31.** Which SageMaker feature detects bias and explains predictions using SHAP values?  
A. SageMaker JumpStart  B. SageMaker Canvas  C. SageMaker Studio  D. SageMaker Clarify

**Q32.** Which tool documents a model's intended use, risk rating, training details and limitations for audits?  
A. Amazon Polly  B. Amazon Translate  C. SageMaker Model Cards  D. AWS Lambda

**Q33.** A bank wants low-confidence loan decisions reviewed by people before final approval. Which service helps?  
A. Amazon Kendra  B. Amazon Comprehend  C. Amazon A2I  D. Amazon Forecast

**Q34.** Which statement describes a trade-off of complex deep learning models?  
A. They cannot be biased  B. They need no data  C. They are always easy to explain  D. They can be accurate but harder to interpret

## Domain 5 · Security, compliance and governance

**Q35.** Which service manages encryption keys for data at rest?  
A. AWS Glue  B. AWS KMS  C. Amazon Polly  D. Amazon Kendra

**Q36.** Which service records API calls for auditing?  
A. AWS CloudTrail  B. Amazon Lex  C. Amazon Personalize  D. Amazon Transcribe

**Q37.** Which service helps download AWS compliance reports?  
A. Amazon Forecast  B. AWS Artifact  C. Amazon Rekognition  D. Amazon Q Apps

**Q38.** Which feature helps block harmful content and denied topics in Bedrock applications?  
A. Amazon Translate  B. AWS Batch  C. SageMaker Feature Store  D. Guardrails for Amazon Bedrock

**Q39.** How does Amazon Q Business ensure users only receive answers from content they are allowed to see?  
A. It encrypts all answers  B. It ignores permissions  C. It uses user identity and permissions, managed through IAM Identity Center  D. It uses batch inference

**Q40.** Which principle means granting only the permissions needed to perform a task?  
A. Least privilege  B. Eventual consistency  C. Elasticity  D. High availability

---

## Answers

| Q | Answer | Explanation |
|---|---|---|
| 1 | D | AI contains ML, and ML contains deep learning. [01](../notes/01-ai-ml-fundamentals.md#key-terms) |
| 2 | A | Grouping unlabeled data by similarity is clustering. [01](../notes/01-ai-ml-fundamentals.md#learning-types) |
| 3 | B | MAE is the average absolute error; accuracy, F1 and AUC are classification metrics. [01](../notes/01-ai-ml-fundamentals.md#evaluation-metrics) |
| 4 | C | Great training performance with poor generalisation is overfitting (high variance). |
| 5 | D | Validation data tunes hyperparameters; test data is for final evaluation. |
| 6 | A | Real-time inference serves low-latency predictions. |
| 7 | C | Fixed rules do not need ML. |
| 8 | B | Self-supervised learning creates labels from the data itself. |
| 9 | B | SageMaker Canvas is no-code ML. [03](../notes/03-sagemaker.md) |
| 10 | D | Asynchronous inference supports large payloads and long processing. |
| 11 | C | Model Monitor tracks data quality, model quality, bias and feature attribution drift. |
| 12 | A | Recall = TP/(TP+FN) = 40/60 ≈ 0.67. |
| 13 | B | Token sampling makes generation non-deterministic. [02](../notes/02-generative-ai-fundamentals.md) |
| 14 | D | Temperature controls randomness. |
| 15 | A | Bedrock provides managed access to foundation models via API. |
| 16 | C | Amazon Q Business answers from enterprise data respecting permissions. |
| 17 | D | Hallucinations are plausible but incorrect outputs. |
| 18 | B | Diffusion models denoise from random noise. |
| 19 | C | The notes state latency is not influenced by temperature, top-p or top-k. |
| 20 | A | PartyRock is a no-code generative AI playground. |
| 21 | D | A few examples means few-shot prompting. [05](../notes/05-foundation-model-applications.md) |
| 22 | C | Step-by-step reasoning is chain-of-thought. |
| 23 | B | RAG retrieves current documents without retraining. |
| 24 | A | Fine-tuning on labelled examples adapts style and behaviour. |
| 25 | B | BLEU evaluates translation. |
| 26 | C | ROUGE evaluates summarisation. |
| 27 | D | Negative prompts specify what to avoid. |
| 28 | A | Context gives background such as the audience. |
| 29 | A | Human evaluation rates outputs subjectively. |
| 30 | B | Under-representation of groups is sampling bias. [06](../notes/06-responsible-ai.md) |
| 31 | D | Clarify detects bias and explains predictions. |
| 32 | C | Model Cards document models for governance. |
| 33 | C | Amazon A2I routes predictions to human reviewers. |
| 34 | D | Complex models can be accurate but less interpretable. |
| 35 | B | KMS manages encryption keys. [07](../notes/07-security-compliance-governance.md) |
| 36 | A | CloudTrail logs API activity. |
| 37 | B | Artifact provides compliance reports. |
| 38 | D | Bedrock Guardrails filter content and block topics. |
| 39 | C | Q Business respects user permissions via IAM Identity Center. |
| 40 | A | Least privilege limits access to what is needed. |

Next: [round 2 questions](practice-questions-round2.md) · [mock exam](mock-exam.md)

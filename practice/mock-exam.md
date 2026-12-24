# Mock Exam · AWS Certified AI Practitioner (AIF-C01)

65 original questions, weighted roughly like the exam: Domain 1: 13, Domain 2: 17, Domain 3: 17, Domain 4: 9, Domain 5: 9. Includes multiple-response, ordering and matching items.

- **Time:** 90 minutes, the real exam length (confirmed on the [certification page](https://aws.amazon.com/certification/certified-ai-practitioner/), iteration 4).
- **Rules:** answer every question; for multiple response, select all that apply.
- **Scoring:** a question counts only if fully correct. Record results on the [scoring sheet](mock-exam-answers.md#scoring-sheet).

The answer key is in [mock-exam-answers.md](mock-exam-answers.md).

---

**1.** Which term describes using a trained model to make predictions on new data?  
A. Training  B. Inferencing  C. Labelling  D. Feature engineering

**2.** Which data type is best described as rows and columns with a fixed schema?  
A. Unstructured  B. Structured tabular  C. Audio  D. Image

**3.** Which learning type uses labelled data to predict a category?  
A. Supervised classification  B. Clustering  C. Dimensionality reduction  D. Reinforcement learning

**4.** Which algorithm is commonly associated with clustering?  
A. K-means  B. Linear regression  C. Logistic regression  D. BERT

**5.** Which model architecture uses self-attention and underlies modern LLMs?  
A. Transformer  B. K-means  C. Decision tree  D. Linear learner

**6.** A GAN consists of which two networks?  
A. Encoder and decoder  B. Generator and discriminator  C. Actor and critic  D. Client and server

**7.** Which split is used for the final unbiased evaluation?  
A. Training  B. Validation  C. Test  D. Augmented

**8.** Which metric is the harmonic mean of precision and recall?  
A. Accuracy  B. F1 score  C. AUC  D. MAE

**9.** Precision answers which question?  
A. Of the predicted positives, how many are correct?  B. Of actual positives, how many were found?  C. How many total predictions were correct?  D. How much variance is explained?

**10.** Which is an ML anti-pattern?  
A. Predicting churn from history  B. Calculating sales tax with a fixed formula using ML  C. Detecting anomalies  D. Classifying images

**11. (Multiple response)** Which TWO are business metrics for ML?  
A. Customer satisfaction  B. Return on investment  C. Gini impurity  D. Learning rate

**12.** Which SageMaker inference option suits unpredictable, intermittent traffic and can scale to zero?  
A. Real-time  B. Serverless  C. Batch transform  D. Training job

**13. (Matching)** Match the SageMaker tool.  
1. Data Wrangler  2. Feature Store  3. Model Registry  
A. Store and share features  B. Visual data preparation  C. Catalog and version models

**14.** Which is a characteristic of generative AI output?  
A. Always identical for the same prompt  B. Can be non-deterministic  C. Always factually correct  D. Never creative

**15.** What is a token?  
A. A unit of text processed by a model  B. A password  C. A GPU  D. A database row

**16.** A high temperature value generally produces:  
A. More deterministic output  B. More diverse output  C. Lower cost  D. Shorter context window

**17.** Top-k limits:  
A. The number of most probable tokens considered  B. The number of users  C. The context window  D. The number of models

**18. (Multiple response)** Which TWO affect prompt latency according to the course?  
A. Model size  B. Number of output tokens  C. Temperature  D. Top-p

**19.** Which service gives API access to foundation models from multiple providers?  
A. Amazon Bedrock  B. Amazon Textract  C. Amazon Kendra  D. AWS Config

**20.** Which Bedrock feature provides managed RAG?  
A. Knowledge Bases  B. Guardrails  C. Model evaluation  D. Playgrounds

**21.** Which Bedrock feature helps block harmful content?  
A. Guardrails  B. Agents  C. Provisioned throughput  D. Embeddings

**22.** Which Amazon Q variant helps developers write and troubleshoot code?  
A. Amazon Q Developer  B. Amazon Q Business  C. Amazon Q in QuickSight  D. Amazon Lex

**23.** Which service converts text to speech?  
A. Amazon Polly  B. Amazon Transcribe  C. Amazon Translate  D. Amazon Comprehend

**24.** Which service extracts tables and forms from scanned documents?  
A. Amazon Textract  B. Amazon Rekognition  C. Amazon Polly  D. Amazon Forecast

**25.** Which service is designed for personalised recommendations?  
A. Amazon Personalize  B. Amazon Forecast  C. Amazon Kendra  D. Amazon Macie

**26.** Which service provides intelligent enterprise search with natural-language questions?  
A. Amazon Kendra  B. Amazon Translate  C. AWS Artifact  D. Amazon Inspector

**27.** Which service detects online fraud with AutoML and no ML expertise?  
A. Amazon Fraud Detector  B. Amazon Polly  C. AWS Glue  D. Amazon Lex

**28. (Matching)** Match the service to the task.  
1. Comprehend  2. Rekognition  3. Transcribe  4. Translate  
A. Speech to text  B. Text sentiment and entities  C. Image and video analysis  D. Language translation

**29.** Which Polly feature customises pronunciation of specific words such as brand names?  
A. Lexicons  B. Recipes  C. Slots  D. Guardrails

**30.** Which are components of an Amazon Lex bot?  
A. Intents, utterances, slots  B. Buckets, keys, policies  C. Tables, rows, columns  D. Clusters, nodes, shards

**31.** What is a prompt?  
A. Natural-language input asking a generative model to perform a task  B. A training dataset  C. A security key  D. A model weight

**32.** Which technique includes a few examples in the prompt?  
A. Few-shot  B. Zero-shot  C. Fine-tuning  D. Continued pre-training

**33.** "Let's solve this step by step" indicates which technique?  
A. Chain-of-thought  B. Negative prompting  C. One-shot  D. Distillation

**34.** Which prompt component gives background such as the target audience?  
A. Context  B. Output indicator  C. Negative prompt  D. Stop sequence

**35.** A chatbot must answer from current internal policies without retraining. Best approach?  
A. RAG  B. Increase temperature  C. Continued pre-training  D. Reduce max tokens

**36.** Which customisation uses labelled prompt–completion pairs to change model behaviour?  
A. Fine-tuning  B. Zero-shot prompting  C. RAG  D. Embedding

**37.** Which technique uses human rankings of outputs to align a model with preferences?  
A. RLHF  B. K-means  C. PCA  D. One-hot encoding

**38.** Which metric is commonly used to evaluate translation?  
A. BLEU  B. ROUGE  C. RMSE  D. Silhouette

**39.** Which metric is commonly used for summarisation?  
A. ROUGE  B. BLEU  C. Accuracy  D. MAE

**40. (Multiple response)** Which TWO are design considerations for foundation model applications?  
A. Latency requirements  B. Cost  C. Colour of the logo  D. Office location

**41.** Which Bedrock pricing option is best for large offline batch inference at a discount?  
A. Batch  B. Provisioned throughput  C. On-demand only  D. Free tier

**42. (Ordering)** Order the steps to improve a poor prompt response, starting with the simplest.  
1. Consider fine-tuning  2. Clarify instructions and add context  3. Add few-shot examples

**43.** Which vector store option suits graph data plus vector similarity?  
A. Amazon Neptune Analytics  B. Amazon Polly  C. Amazon Translate  D. AWS Artifact

**44.** Which statement about prompt templates is true?  
A. They provide reusable prompt structures with variables  B. They retrain models  C. They encrypt prompts  D. They are only for images

**45.** Which evaluation approach uses people to judge response quality?  
A. Human evaluation  B. Confusion matrix  C. Cross-validation  D. Hyperparameter tuning

**46.** Which Bedrock feature lets a model plan steps and invoke APIs?  
A. Agents  B. Guardrails  C. Model evaluation  D. Watermark detection

**47.** Which AWS service is used to label training data with human workers?  
A. SageMaker Ground Truth  B. Amazon Polly  C. AWS Artifact  D. Amazon Translate

**48.** Which is a responsible AI dimension?  
A. Fairness  B. Throughput  C. Packet size  D. Region count

**49.** A loan model is trained only on previously approved loans. Which bias is this?  
A. Selection bias  B. Measurement bias  C. No bias  D. Latency

**50.** Which SageMaker feature detects bias and explains predictions?  
A. SageMaker Clarify  B. SageMaker Canvas  C. SageMaker Pipelines  D. SageMaker Studio

**51.** Which document records a model's intended use, risks and limitations?  
A. SageMaker Model Card  B. IAM policy  C. CloudFormation stack  D. VPC route table

**52.** Which values does Clarify use to explain feature contributions?  
A. SHAP values  B. Port numbers  C. IP addresses  D. ARNs only

**53. (Multiple response)** Which TWO can reduce hallucinations?  
A. Grounding with retrieved sources  B. Human review  C. Maximising temperature  D. Removing context

**54.** Which service adds human review to ML predictions?  
A. Amazon A2I  B. Amazon Forecast  C. AWS KMS  D. Amazon Translate

**55.** Model Monitor can track which type of drift related to fairness?  
A. Bias drift  B. DNS drift  C. Clock drift  D. Currency drift

**56.** Which AWS documents explain intended use and limitations of AWS AI services for responsible AI?  
A. AWS AI Service Cards  B. AWS Budgets  C. Route 53 records  D. EC2 user data

**57.** Under the shared responsibility model, who secures customer data stored in S3?  
A. The customer  B. AWS only  C. The model provider only  D. Nobody

**58.** Which service manages encryption keys?  
A. AWS KMS  B. Amazon Polly  C. Amazon Lex  D. Amazon Kendra

**59.** Which service logs API calls for auditing?  
A. AWS CloudTrail  B. Amazon Transcribe  C. Amazon Personalize  D. PartyRock

**60.** Which service provides access to AWS compliance reports?  
A. AWS Artifact  B. Amazon Rekognition  C. Amazon Forecast  D. Amazon Q Apps

**61.** Which service discovers PII in S3?  
A. Amazon Macie  B. Amazon Kendra  C. Amazon Translate  D. AWS Batch

**62.** Which attack manipulates a generative AI model through crafted input to bypass instructions?  
A. Prompt injection  B. Overfitting  C. Underfitting  D. Normalisation

**63. (Multiple response)** Which TWO support least-privilege access?  
A. IAM policies granting only needed actions  B. SageMaker Role Manager personas  C. Sharing root credentials  D. Public buckets

**64. (Matching)** Match the governance tool.  
1. AWS Config  2. AWS Audit Manager  3. SageMaker ML Lineage Tracking  
A. Collect audit evidence  B. Track resource configuration compliance  C. Record ML artifacts and lineage

**65.** Which concept refers to where data is stored and processed geographically?  
A. Data residency  B. Tokenization  C. Temperature  D. Recall

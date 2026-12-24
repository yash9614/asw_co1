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
A. Structured tabular  B. Image  C. Unstructured  D. Audio

**3.** Which learning type uses labelled data to predict a category?  
A. Clustering  B. Reinforcement learning  C. Dimensionality reduction  D. Supervised classification

**4.** Which algorithm is commonly associated with clustering?  
A. Logistic regression  B. Linear regression  C. K-means  D. BERT

**5.** Which model architecture uses self-attention and underlies modern LLMs?  
A. Linear learner  B. Transformer  C. Decision tree  D. K-means

**6.** A GAN consists of which two networks?  
A. Actor and critic  B. Encoder and decoder  C. Generator and discriminator  D. Client and server

**7.** Which split is used for the final unbiased evaluation?  
A. Test  B. Augmented  C. Validation  D. Training

**8.** Which metric is the harmonic mean of precision and recall?  
A. AUC  B. MAE  C. Accuracy  D. F1 score

**9.** Precision answers which question?  
A. Of the predicted positives, how many are correct?  B. How many total predictions were correct?  C. How much variance is explained?  D. Of actual positives, how many were found?

**10.** Which is an ML anti-pattern?  
A. Classifying images  B. Calculating sales tax with a fixed formula using ML  C. Predicting churn from history  D. Detecting anomalies

**11. (Multiple response)** Which TWO are business metrics for ML?  
A. Customer satisfaction  B. Return on investment  C. Gini impurity  D. Learning rate

**12.** Which SageMaker inference option suits unpredictable, intermittent traffic and can scale to zero?  
A. Training job  B. Batch transform  C. Real-time  D. Serverless

**13. (Matching)** Match the SageMaker tool.  
1. Data Wrangler  2. Feature Store  3. Model Registry  
A. Store and share features  B. Visual data preparation  C. Catalog and version models

**14.** Which is a characteristic of generative AI output?  
A. Always factually correct  B. Never creative  C. Can be non-deterministic  D. Always identical for the same prompt

**15.** What is a token?  
A. A database row  B. A GPU  C. A unit of text processed by a model  D. A password

**16.** A high temperature value generally produces:  
A. Shorter context window  B. Lower cost  C. More deterministic output  D. More diverse output

**17.** Top-k limits:  
A. The number of models  B. The number of most probable tokens considered  C. The number of users  D. The context window

**18. (Multiple response)** Which TWO affect prompt latency according to the course?  
A. Model size  B. Number of output tokens  C. Temperature  D. Top-p

**19.** Which service gives API access to foundation models from multiple providers?  
A. Amazon Bedrock  B. Amazon Kendra  C. AWS Config  D. Amazon Textract

**20.** Which Bedrock feature provides managed RAG?  
A. Knowledge Bases  B. Model evaluation  C. Guardrails  D. Playgrounds

**21.** Which Bedrock feature helps block harmful content?  
A. Provisioned throughput  B. Embeddings  C. Agents  D. Guardrails

**22.** Which Amazon Q variant helps developers write and troubleshoot code?  
A. Amazon Lex  B. Amazon Q in QuickSight  C. Amazon Q Developer  D. Amazon Q Business

**23.** Which service converts text to speech?  
A. Amazon Transcribe  B. Amazon Polly  C. Amazon Comprehend  D. Amazon Translate

**24.** Which service extracts tables and forms from scanned documents?  
A. Amazon Forecast  B. Amazon Polly  C. Amazon Rekognition  D. Amazon Textract

**25.** Which service is designed for personalised recommendations?  
A. Amazon Forecast  B. Amazon Personalize  C. Amazon Kendra  D. Amazon Macie

**26.** Which service provides intelligent enterprise search with natural-language questions?  
A. Amazon Kendra  B. Amazon Inspector  C. Amazon Translate  D. AWS Artifact

**27.** Which service detects online fraud with AutoML and no ML expertise?  
A. Amazon Lex  B. Amazon Polly  C. Amazon Fraud Detector  D. AWS Glue

**28. (Matching)** Match the service to the task.  
1. Comprehend  2. Rekognition  3. Transcribe  4. Translate  
A. Speech to text  B. Text sentiment and entities  C. Image and video analysis  D. Language translation

**29.** Which Polly feature customises pronunciation of specific words such as brand names?  
A. Slots  B. Lexicons  C. Recipes  D. Guardrails

**30.** Which are components of an Amazon Lex bot?  
A. Intents, utterances, slots  B. Tables, rows, columns  C. Clusters, nodes, shards  D. Buckets, keys, policies

**31.** What is a prompt?  
A. A security key  B. A training dataset  C. A model weight  D. Natural-language input asking a generative model to perform a task

**32.** Which technique includes a few examples in the prompt?  
A. Zero-shot  B. Continued pre-training  C. Few-shot  D. Fine-tuning

**33.** "Let's solve this step by step" indicates which technique?  
A. Chain-of-thought  B. Negative prompting  C. One-shot  D. Distillation

**34.** Which prompt component gives background such as the target audience?  
A. Negative prompt  B. Context  C. Stop sequence  D. Output indicator

**35.** A chatbot must answer from current internal policies without retraining. Best approach?  
A. Continued pre-training  B. Increase temperature  C. RAG  D. Reduce max tokens

**36.** Which customisation uses labelled prompt–completion pairs to change model behaviour?  
A. RAG  B. Zero-shot prompting  C. Embedding  D. Fine-tuning

**37.** Which technique uses human rankings of outputs to align a model with preferences?  
A. RLHF  B. K-means  C. PCA  D. One-hot encoding

**38.** Which metric is commonly used to evaluate translation?  
A. RMSE  B. BLEU  C. Silhouette  D. ROUGE

**39.** Which metric is commonly used for summarisation?  
A. Accuracy  B. BLEU  C. ROUGE  D. MAE

**40. (Multiple response)** Which TWO are design considerations for foundation model applications?  
A. Latency requirements  B. Cost  C. Colour of the logo  D. Office location

**41.** Which Bedrock pricing option is best for large offline batch inference at a discount?  
A. Provisioned throughput  B. Free tier  C. On-demand only  D. Batch

**42. (Ordering)** Order the steps to improve a poor prompt response, starting with the simplest.  
1. Consider fine-tuning  2. Clarify instructions and add context  3. Add few-shot examples

**43.** Which vector store option suits graph data plus vector similarity?  
A. Amazon Translate  B. Amazon Polly  C. Amazon Neptune Analytics  D. AWS Artifact

**44.** Which statement about prompt templates is true?  
A. They are only for images  B. They provide reusable prompt structures with variables  C. They encrypt prompts  D. They retrain models

**45.** Which evaluation approach uses people to judge response quality?  
A. Cross-validation  B. Confusion matrix  C. Hyperparameter tuning  D. Human evaluation

**46.** Which Bedrock feature lets a model plan steps and invoke APIs?  
A. Agents  B. Model evaluation  C. Watermark detection  D. Guardrails

**47.** Which AWS service is used to label training data with human workers?  
A. Amazon Translate  B. SageMaker Ground Truth  C. AWS Artifact  D. Amazon Polly

**48.** Which is a responsible AI dimension?  
A. Throughput  B. Packet size  C. Fairness  D. Region count

**49.** A loan model is trained only on previously approved loans. Which bias is this?  
A. Latency  B. Measurement bias  C. No bias  D. Selection bias

**50.** Which SageMaker feature detects bias and explains predictions?  
A. SageMaker Clarify  B. SageMaker Canvas  C. SageMaker Pipelines  D. SageMaker Studio

**51.** Which document records a model's intended use, risks and limitations?  
A. CloudFormation stack  B. SageMaker Model Card  C. VPC route table  D. IAM policy

**52.** Which values does Clarify use to explain feature contributions?  
A. SHAP values  B. IP addresses  C. ARNs only  D. Port numbers

**53. (Multiple response)** Which TWO can reduce hallucinations?  
A. Grounding with retrieved sources  B. Human review  C. Maximising temperature  D. Removing context

**54.** Which service adds human review to ML predictions?  
A. AWS KMS  B. Amazon Forecast  C. Amazon A2I  D. Amazon Translate

**55.** Model Monitor can track which type of drift related to fairness?  
A. Clock drift  B. Currency drift  C. DNS drift  D. Bias drift

**56.** Which AWS documents explain intended use and limitations of AWS AI services for responsible AI?  
A. AWS AI Service Cards  B. Route 53 records  C. EC2 user data  D. AWS Budgets

**57.** Under the shared responsibility model, who secures customer data stored in S3?  
A. The model provider only  B. Nobody  C. The customer  D. AWS only

**58.** Which service manages encryption keys?  
A. Amazon Polly  B. Amazon Kendra  C. Amazon Lex  D. AWS KMS

**59.** Which service logs API calls for auditing?  
A. PartyRock  B. AWS CloudTrail  C. Amazon Transcribe  D. Amazon Personalize

**60.** Which service provides access to AWS compliance reports?  
A. AWS Artifact  B. Amazon Rekognition  C. Amazon Forecast  D. Amazon Q Apps

**61.** Which service discovers PII in S3?  
A. AWS Batch  B. Amazon Translate  C. Amazon Kendra  D. Amazon Macie

**62.** Which attack manipulates a generative AI model through crafted input to bypass instructions?  
A. Normalisation  B. Underfitting  C. Prompt injection  D. Overfitting

**63. (Multiple response)** Which TWO support least-privilege access?  
A. IAM policies granting only needed actions  B. SageMaker Role Manager personas  C. Sharing root credentials  D. Public buckets

**64. (Matching)** Match the governance tool.  
1. AWS Config  2. AWS Audit Manager  3. SageMaker ML Lineage Tracking  
A. Collect audit evidence  B. Track resource configuration compliance  C. Record ML artifacts and lineage

**65.** Which concept refers to where data is stored and processed geographically?  
A. Temperature  B. Data residency  C. Recall  D. Tokenization

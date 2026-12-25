# Mock Exam 1 · AWS Certified AI Practitioner (AIF-C01)

65 original questions, weighted roughly like the exam: Domain 1: 13, Domain 2: 17, Domain 3: 17, Domain 4: 9, Domain 5: 9. Includes multiple-response, ordering and matching items.

- **Time:** 90 minutes, the real exam length (confirmed on the [certification page](https://aws.amazon.com/certification/certified-ai-practitioner/), checked against the certification page).
- **Rules:** answer every question; for multiple response, select all that apply.
- **Scoring:** a question counts only if fully correct. Record results on the [scoring sheet](mock-exam-1-answers.md#scoring-sheet).

The answer key is in [mock-exam-answers.md](mock-exam-1-answers.md).

---

**1.** Which term describes using a trained model to make predictions on new data?  
A. Training  B. Inferencing  C. Labelling  D. Feature engineering

**2.** Which data type is best described as rows and columns with a fixed schema?  
A. Structured tabular  B. Image  C. Unstructured  D. Audio

**3.** Which learning type uses labelled data to predict a category?  
A. Clustering  B. Reinforcement learning  C. Dimensionality reduction  D. Supervised classification

**4.** Which algorithm is commonly associated with clustering?  
A. Logistic regression  B. Linear regression  C. K-means  D. Principal component analysis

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

**11. (Multiple response)** Which TWO are business metrics for ML? (Select TWO.)  
A. Customer satisfaction  B. Return on investment  C. Learning rate  D. Gini impurity

**12.** Which SageMaker inference option suits unpredictable, intermittent traffic and can scale to zero?  
A. Asynchronous inference  B. Batch transform  C. Real-time  D. Serverless

**13. (Matching)** Match the SageMaker tool.  
1. Data Wrangler  2. Feature Store  3. Model Registry  
A. Store and share features  B. Visual data preparation  C. Catalog and version models

**14.** Which is a characteristic of generative AI output?  
A. Always factually correct  B. Always deterministic  C. Can be non-deterministic  D. Always identical for the same prompt

**15.** What is a token?  
A. A vector that stores meaning  B. A model parameter  C. A unit of text processed by a model  D. An API credential

**16.** A high temperature value generally produces:  
A. Shorter context window  B. Lower cost  C. More deterministic output  D. More diverse output

**17.** Top-k limits:  
A. The maximum number of output tokens  B. The number of most probable tokens considered  C. The size of the context window  D. The randomness of sampling

**18. (Multiple response)** Which TWO affect prompt latency? (Select TWO.)  
A. Model size  B. Temperature  C. Top-p  D. Number of output tokens

**19.** Which service gives API access to foundation models from multiple providers?  
A. Amazon Bedrock  B. Amazon SageMaker JumpStart  C. Amazon Q Developer  D. Amazon Comprehend

**20.** Which Bedrock feature provides managed RAG?  
A. Knowledge Bases  B. Model evaluation  C. Guardrails  D. Playgrounds

**21.** Which Bedrock feature helps block harmful content?  
A. Provisioned throughput  B. Embeddings  C. Amazon Bedrock AgentCore  D. Guardrails

**22.** Which Amazon Q variant helps developers write and troubleshoot code?  
A. Amazon Lex  B. Amazon Q in QuickSight  C. Amazon Q Developer  D. Amazon Q Business

**23.** Which service converts text to speech?  
A. Amazon Transcribe  B. Amazon Polly  C. Amazon Comprehend  D. Amazon Translate

**24.** Which service extracts tables and forms from scanned documents?  
A. Amazon Comprehend  B. Amazon Transcribe  C. Amazon Rekognition  D. Amazon Textract

**25.** Which service is designed for personalised recommendations?  
A. Amazon Forecast  B. Amazon Personalize  C. Amazon Kendra  D. Amazon Comprehend

**26.** Which Amazon Bedrock feature provides managed retrieval from company documents so that a generative AI application can answer questions using that content?  
A. Amazon Bedrock Knowledge Bases  B. Amazon Bedrock model evaluation  C. Amazon Comprehend  D. Amazon Bedrock Guardrails

**27.** Which real-world AI use case uses a model trained on past transactions to flag suspicious activity such as stolen cards or fake accounts?  
A. Speech recognition  B. Image generation  C. Fraud detection  D. Language translation

**28. (Matching)** Match the service to the task.  
1. Comprehend  2. Rekognition  3. Transcribe  4. Translate  
A. Speech to text  B. Text sentiment and entities  C. Image and video analysis  D. Language translation

**29.** Which Polly feature customises pronunciation of specific words such as brand names?  
A. Speech marks  B. Lexicons  C. Neural voices  D. Speaking styles

**30.** Which are components of an Amazon Lex bot?  
A. Intents, utterances, slots  B. Utterances, prompts and confirmations only  C. Slots, slot types and intents only  D. Bots, aliases and channels

**31.** What is a prompt?  
A. A security credential for model access  B. A labelled training dataset  C. A learned model weight  D. Natural-language input asking a generative model to perform a task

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
A. RLHF  B. Continued pre-training on unlabelled text  C. Instruction fine-tuning with prompt-completion pairs  D. Knowledge distillation

**38.** Which metric is commonly used to evaluate translation?  
A. RMSE  B. BLEU  C. ROUGE  D. BERTScore

**39.** Which metric is commonly used for summarisation?  
A. Accuracy  B. BLEU  C. ROUGE  D. Perplexity

**40. (Multiple response)** Which TWO are design considerations for foundation model applications? (Select TWO.)  
A. Deployment Region only  B. Latency requirements  C. Cost  D. The programming language of the SDK

**41.** Which Bedrock pricing option is best for large offline batch inference at a discount?  
A. Provisioned throughput  B. On-demand inference  C. Provisioned throughput with a one-month commitment  D. Batch

**42. (Ordering)** Order the steps to improve a poor prompt response, starting with the simplest.  
1. Consider fine-tuning  2. Clarify instructions and add context  3. Add few-shot examples

**43.** Which vector store option suits graph data plus vector similarity?  
A. Amazon Aurora PostgreSQL with pgvector  B. Amazon OpenSearch Service  C. Amazon Neptune Analytics  D. Amazon S3 Vectors

**44.** Which statement about prompt templates is true?  
A. They can be used only with image models  B. They provide reusable prompt structures with variables  C. They retrain the model for each request  D. They encrypt prompts before sending them

**45.** Which evaluation approach uses people to judge response quality?  
A. Automatic evaluation with ROUGE  B. Benchmark evaluation with BLEU  C. Perplexity measurement  D. Human evaluation

**46.** Which Amazon Bedrock service lets an agent plan steps and invoke APIs, and is designed to deploy and operate agents securely at scale?  
A. Amazon Bedrock AgentCore  B. Model evaluation  C. Watermark detection  D. Guardrails

**47.** A company needs people to add correct labels to unlabelled training data before it trains a supervised model. Which activity is this?  
A. Model deployment  B. Data labelling  C. Hyperparameter tuning  D. Batch inference

**48.** Which is a responsible AI dimension?  
A. Throughput  B. Latency  C. Fairness  D. Elasticity

**49.** A loan model is trained only on previously approved loans. Which bias is this?  
A. Sampling bias  B. Measurement bias  C. Label bias  D. Selection bias

**50.** Which SageMaker feature detects bias and explains predictions?  
A. SageMaker Clarify  B. SageMaker Model Monitor  C. SageMaker Pipelines  D. SageMaker Model Cards

**51.** Which document records a model's intended use, risks and limitations?  
A. SageMaker Model Dashboard  B. SageMaker Model Card  C. AWS AI Service Cards  D. SageMaker Clarify

**52.** Which values does Clarify use to explain feature contributions?  
A. SHAP values  B. Principal components  C. Cosine similarity scores  D. Attention weights only

**53. (Multiple response)** Which TWO can reduce hallucinations? (Select TWO.)  
A. Maximising temperature  B. Removing context  C. Grounding with retrieved sources  D. Human review

**54.** A company wants predictions from its ML models that have low confidence to be sent to human reviewers. Which approach adds this human review?  
A. Automatic model deployment  B. Data augmentation  C. Human-in-the-loop review  D. Feature scaling

**55.** Model Monitor can track which type of drift related to fairness?  
A. Feature attribution drift  B. Data quality drift  C. Model quality drift  D. Bias drift

**56.** Which AWS documents explain intended use and limitations of AWS AI services for responsible AI?  
A. AWS AI Service Cards  B. SageMaker Model Cards  C. AWS Artifact reports  D. Amazon SageMaker Clarify reports

**57.** Under the shared responsibility model, who secures customer data stored in S3?  
A. The foundation model provider only  B. The end users of the application  C. The customer  D. AWS only

**58.** Which service manages encryption keys?  
A. AWS Secrets Manager  B. Amazon Macie  C. AWS Certificate Manager  D. AWS KMS

**59.** Which service logs API calls for auditing?  
A. AWS Config  B. AWS CloudTrail  C. Amazon CloudWatch metrics  D. AWS Trusted Advisor

**60.** Which service provides access to AWS compliance reports?  
A. AWS Artifact  B. AWS Audit Manager  C. AWS Config  D. AWS Trusted Advisor

**61.** Which service discovers PII in S3?  
A. Amazon Comprehend PII detection  B. Amazon Inspector  C. AWS Config  D. Amazon Macie

**62.** Which attack manipulates a generative AI model through crafted input to bypass instructions?  
A. Data poisoning  B. Model inversion  C. Prompt injection  D. Data drift

**63. (Multiple response)** Which TWO support least-privilege access? (Select TWO.)  
A. Public buckets  B. Sharing root credentials  C. SageMaker Role Manager personas  D. IAM policies granting only needed actions

**64. (Matching)** Match the governance tool.  
1. AWS Config  2. AWS Audit Manager  3. SageMaker ML Lineage Tracking  
A. Collect audit evidence  B. Track resource configuration compliance  C. Record ML artifacts and lineage

**65.** Which concept refers to where data is stored and processed geographically?  
A. Data sovereignty agreements only  B. Data residency  C. Data retention  D. Data lineage

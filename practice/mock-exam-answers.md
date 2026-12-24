# Mock Exam · Answer Key

Questions: [mock-exam.md](mock-exam.md). Count a question only if fully correct.

| Q | Answer | Domain | Explanation |
|---|---|---|---|
| 1 | B | 1 | Inferencing is using a trained model to make predictions on new data. Training builds the model, labelling adds answers to data, and feature engineering prepares inputs. [01](../notes/01-ai-ml-fundamentals.md) |
| 2 | A | 1 | Structured tabular data is organised in rows and columns with a fixed schema. Images, audio and free text are unstructured. [01](../notes/01-ai-ml-fundamentals.md) |
| 3 | D | 1 | Supervised classification learns from labelled examples to predict a category. Clustering and dimensionality reduction are unsupervised, and reinforcement learning learns from rewards. [01](../notes/01-ai-ml-fundamentals.md) |
| 4 | C | 1 | K-means groups similar records into clusters. Logistic and linear regression are supervised methods, and principal component analysis reduces dimensions. [01](../notes/01-ai-ml-fundamentals.md) |
| 5 | B | 1 | The transformer architecture uses self-attention and underlies modern large language models. [02](../notes/02-generative-ai-fundamentals.md) |
| 6 | C | 1 | A GAN has a generator that creates samples and a discriminator that tries to tell generated samples from real ones. Actor-critic belongs to reinforcement learning, and encoder-decoder describes other architectures. [02](../notes/02-generative-ai-fundamentals.md) |
| 7 | A | 1 | The test set is held back until the end, so it gives the final unbiased evaluation. The validation set is used during tuning, and the training set is used to fit the model. [01](../notes/01-ai-ml-fundamentals.md) |
| 8 | D | 1 | The F1 score is the harmonic mean of precision and recall. [01](../notes/01-ai-ml-fundamentals.md) |
| 9 | A | 1 | Precision is the share of predicted positives that are correct: TP/(TP+FP). Recall asks how many of the actual positives were found. [01](../notes/01-ai-ml-fundamentals.md) |
| 10 | B | 1 | Calculating sales tax follows a fixed formula, so a rule-based solution is better than ML. Classifying images, predicting churn and detecting anomalies are typical ML tasks. [01](../notes/01-ai-ml-fundamentals.md) |
| 11 | A, B | 1 | Customer satisfaction and return on investment measure business value. Learning rate and Gini impurity are training settings or model measures. [01](../notes/01-ai-ml-fundamentals.md) |
| 12 | D | 1 | Serverless inference scales to zero when idle and suits unpredictable, intermittent traffic. Real-time endpoints keep instances running, batch transform is for offline jobs, and asynchronous inference queues large requests. [03](../notes/03-sagemaker.md) |
| 13 | 1-B, 2-A, 3-C | 1 | Data Wrangler prepares data visually, Feature Store stores and shares features, and Model Registry catalogues and versions models. [03](../notes/03-sagemaker.md) |
| 14 | C | 2 | Generative models sample the next token from a probability distribution, so output can be non-deterministic and creative. [02](../notes/02-generative-ai-fundamentals.md) |
| 15 | C | 2 | A token is a unit of text, such as a word or part of a word, that the model processes. An embedding is a vector that stores meaning. [02](../notes/02-generative-ai-fundamentals.md) |
| 16 | D | 2 | Higher temperature makes the model more likely to pick less probable tokens, so output becomes more diverse. [05](../notes/05-foundation-model-applications.md) |
| 17 | B | 2 | Top-k limits sampling to the k most probable next tokens. It does not set the output length or the context window size. [05](../notes/05-foundation-model-applications.md) |
| 18 | A, D | 2 | Prompt latency depends mainly on model size and the number of input and output tokens. Temperature and top-p change how tokens are chosen, not how long the response takes. [02](../notes/02-generative-ai-fundamentals.md) |
| 19 | A | 2 | Amazon Bedrock gives API access to foundation models from several providers without managing infrastructure. JumpStart provides pre-trained models deployed in SageMaker AI, and Q Developer is a coding assistant. [09](../notes/09-amazon-bedrock.md) |
| 20 | A | 2 | Amazon Bedrock Knowledge Bases provide managed retrieval augmented generation over your data. [09](../notes/09-amazon-bedrock.md) |
| 21 | D | 2 | Guardrails for Amazon Bedrock filter harmful content, denied topics and sensitive information. [09](../notes/09-amazon-bedrock.md) |
| 22 | C | 2 | Amazon Q Developer helps developers write, explain and troubleshoot code. Amazon Q Business answers questions from enterprise content. [02](../notes/02-generative-ai-fundamentals.md) |
| 23 | B | 2 | Amazon Polly converts text to speech. Transcribe converts speech to text, Comprehend analyses text, and Translate translates text. [04](../notes/04-aws-ai-services.md) |
| 24 | D | 2 | Amazon Textract extracts text, tables and forms from scanned documents. Rekognition analyses images, Comprehend analyses text, and Transcribe transcribes audio. [04](../notes/04-aws-ai-services.md) |
| 25 | B | 2 | Amazon Personalize builds personalised recommendation models. Forecast predicts time series, Kendra is enterprise search, and Comprehend analyses text. [04](../notes/04-aws-ai-services.md) |
| 26 | A | 2 | Amazon Kendra provides intelligent enterprise search that answers natural-language questions from documents. Bedrock Knowledge Bases can also support question answering but are a generative AI feature, and OpenSearch is often used for search and log analytics. [04](../notes/04-aws-ai-services.md) Note: Amazon Kendra is no longer open to new customers (since July 30, 2026); AWS recommends Amazon Bedrock Knowledge Bases for similar capabilities ([Amazon Kendra availability change](https://docs.aws.amazon.com/kendra/latest/dg/kendra-availability-change.html)). |
| 27 | C | 2 | Amazon Fraud Detector uses AutoML to detect online fraud such as new account fraud and payment fraud, without ML expertise. Macie discovers sensitive data, Rekognition analyses images, and AWS WAF rules block traffic patterns but do not learn from labelled fraud events. Note: Amazon Fraud Detector stopped accepting new customers on November 7, 2025; AWS suggests Amazon SageMaker AI, AutoGluon and AWS WAF for similar capabilities ([What is Amazon Fraud Detector?](https://docs.aws.amazon.com/frauddetector/latest/ug/what-is-frauddetector.html)). |
| 28 | 1-B, 2-C, 3-A, 4-D | 2 | Comprehend analyses text sentiment and entities, Rekognition analyses images and video, Transcribe converts speech to text, and Translate translates text. [04](../notes/04-aws-ai-services.md) |
| 29 | B | 2 | Polly lexicons customise the pronunciation of specific words such as brand names. Speech marks give timing information, and neural voices and speaking styles change how speech sounds. [04](../notes/04-aws-ai-services.md) |
| 30 | A | 2 | An Amazon Lex bot is built from intents, the sample utterances that invoke them, and slots that capture values. [04](../notes/04-aws-ai-services.md) |
| 31 | D | 3 | A prompt is natural-language input that asks a generative model to perform a task. [05](../notes/05-foundation-model-applications.md) |
| 32 | C | 3 | Few-shot prompting includes a few examples of the task in the prompt. Zero-shot gives no examples. [05](../notes/05-foundation-model-applications.md) |
| 33 | A | 3 | Chain-of-thought prompting asks the model to reason step by step. [05](../notes/05-foundation-model-applications.md) |
| 34 | B | 3 | Context gives background information such as the target audience. [05](../notes/05-foundation-model-applications.md) |
| 35 | C | 3 | RAG retrieves current documents and adds them to the prompt, so answers stay current without retraining. Continued pre-training needs training, and temperature and max tokens do not add knowledge. [05](../notes/05-foundation-model-applications.md) |
| 36 | D | 3 | Fine-tuning trains a model further on labelled prompt-completion pairs to change its behaviour. [05](../notes/05-foundation-model-applications.md) |
| 37 | A | 3 | RLHF uses human rankings of outputs to align a model with human preferences. Instruction fine-tuning uses prompt-completion pairs, and continued pre-training uses unlabelled text. [05](../notes/05-foundation-model-applications.md) |
| 38 | B | 3 | BLEU is commonly used to evaluate machine translation. ROUGE is used for summarisation. [05](../notes/05-foundation-model-applications.md) |
| 39 | C | 3 | ROUGE is commonly used to evaluate summarisation by comparing overlap with reference summaries. BLEU is used for translation. [05](../notes/05-foundation-model-applications.md) |
| 40 | B, C | 3 | Latency requirements and cost are design considerations for foundation model applications. [05](../notes/05-foundation-model-applications.md) |
| 41 | D | 3 | Bedrock batch inference processes large offline jobs at a lower price than on-demand. Provisioned throughput is for steady traffic that needs guaranteed capacity. [09](../notes/09-amazon-bedrock.md) |
| 42 | 2 → 3 → 1 | 3 | Start with the simplest change: clarify instructions and add context, then add few-shot examples, and consider fine-tuning only if needed. [05](../notes/05-foundation-model-applications.md) |
| 43 | C | 3 | Amazon Neptune Analytics combines graph data with vector similarity. Aurora PostgreSQL with pgvector, OpenSearch Service and S3 Vectors store vectors but are not graph databases. [10](../notes/10-vector-stores-and-genai-building-blocks.md) |
| 44 | B | 3 | Prompt templates are reusable prompt structures with variables that are filled in for each request. [05](../notes/05-foundation-model-applications.md) |
| 45 | D | 3 | Human evaluation uses people to judge qualities such as helpfulness and safety. [05](../notes/05-foundation-model-applications.md) |
| 46 | A | 3 | Agents for Amazon Bedrock let a model plan steps and call APIs or functions to complete tasks. [09](../notes/09-amazon-bedrock.md) |
| 47 | B | 3 | SageMaker Ground Truth uses human workers to label training data. A2I adds human review to predictions, which is a different step. [03](../notes/03-sagemaker.md) |
| 48 | C | 4 | Fairness is a responsible AI dimension. Throughput, latency and elasticity are performance properties. [06](../notes/06-responsible-ai.md) |
| 49 | D | 4 | Training only on previously approved loans leaves out applicants who were declined, which is selection bias. [06](../notes/06-responsible-ai.md) |
| 50 | A | 4 | SageMaker Clarify detects bias and explains predictions. Model Monitor watches deployed models, and Model Cards document models. [06](../notes/06-responsible-ai.md) |
| 51 | B | 4 | SageMaker Model Cards record a model's intended use, risks, training details and limitations. AI Service Cards describe AWS AI services. [06](../notes/06-responsible-ai.md) |
| 52 | A | 4 | Clarify uses SHAP values to show how much each feature contributed to a prediction. [06](../notes/06-responsible-ai.md) |
| 53 | C, D | 4 | Grounding answers with retrieved sources and human review can reduce hallucinations. Maximising temperature and removing context make them more likely. [06](../notes/06-responsible-ai.md) |
| 54 | C | 4 | Amazon Augmented AI (A2I) sends predictions to human reviewers. Ground Truth labels training data. [04](../notes/04-aws-ai-services.md) Note: Amazon SageMaker A2I is no longer open to new customers ([Using Amazon Augmented AI for Human Review](https://docs.aws.amazon.com/sagemaker/latest/dg/a2i-use-augmented-ai-a2i-human-review-loops.html)). |
| 55 | D | 4 | Model Monitor can track bias drift, which is related to fairness, as well as data quality, model quality and feature attribution drift. [06](../notes/06-responsible-ai.md) |
| 56 | A | 4 | AWS AI Service Cards explain the intended uses, limitations and responsible AI design of AWS AI services. Model Cards document a customer's own model. [06](../notes/06-responsible-ai.md) |
| 57 | C | 5 | Under the shared responsibility model, the customer is responsible for securing its own data, including data stored in S3. [07](../notes/07-security-compliance-governance.md) |
| 58 | D | 5 | AWS KMS creates and manages encryption keys. Secrets Manager stores secrets, Macie finds sensitive data, and Certificate Manager manages TLS certificates. [07](../notes/07-security-compliance-governance.md) |
| 59 | B | 5 | AWS CloudTrail records API calls, including who made them and when. Config tracks resource configurations. [07](../notes/07-security-compliance-governance.md) |
| 60 | A | 5 | AWS Artifact provides on-demand access to AWS compliance reports. Audit Manager collects evidence for audits, and Config checks configuration compliance. [07](../notes/07-security-compliance-governance.md) |
| 61 | D | 5 | Amazon Macie discovers sensitive data such as PII in S3. Comprehend can detect PII in text you send it, but Macie is the service for scanning S3. [07](../notes/07-security-compliance-governance.md) |
| 62 | C | 5 | Prompt injection manipulates a model through crafted input so that it bypasses its instructions. Data poisoning tampers with training data. [12](../notes/12-genai-challenges-and-risks.md) |
| 63 | C, D | 5 | SageMaker Role Manager personas and IAM policies that grant only needed actions support least privilege. Public buckets and sharing root credentials do the opposite. [07](../notes/07-security-compliance-governance.md) |
| 64 | 1-B, 2-A, 3-C | 5 | AWS Config tracks resource configuration compliance, AWS Audit Manager collects audit evidence, and SageMaker ML Lineage Tracking records ML artifacts and lineage. [07](../notes/07-security-compliance-governance.md) |
| 65 | B | 5 | Data residency refers to where data is stored and processed geographically. Data retention is about how long data is kept, and data lineage is about where data came from. [07](../notes/07-security-compliance-governance.md) |

## Scoring sheet

Passing score on the real exam is reported on a scaled score; use 70% as a practice target only.

| Domain | Questions | Count | Correct | Percent | Target |
|---|---|---|---|---|---|
| 1 · AI and ML fundamentals | 1–13 | 13 | | | ≥ 70% |
| 2 · Generative AI fundamentals | 14–30 | 17 | | | ≥ 70% |
| 3 · Foundation model applications | 31–47 | 17 | | | ≥ 70% |
| 4 · Responsible AI | 48–56 | 9 | | | ≥ 70% |
| 5 · Security, compliance and governance | 57–65 | 9 | | | ≥ 70% |
| **Total** | 1–65 | **65** | | | ≥ 70% |

Review weak domains using: [01](../notes/01-ai-ml-fundamentals.md), [02](../notes/02-generative-ai-fundamentals.md), [05](../notes/05-foundation-model-applications.md), [06](../notes/06-responsible-ai.md), [07](../notes/07-security-compliance-governance.md), [cheat sheet](../notes/11-cheat-sheet.md).

# Mock Exam 1 · Answer Key

Questions: [mock-exam.md](mock-exam-1.md). Count a question only if fully correct.

| Q | Answer | Domain | Explanation |
|---|---|---|---|
| 1 | B | 1 | Inferencing is using a trained model to make predictions on new data. Training builds the model, labelling adds answers to data, and feature engineering prepares inputs. [AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md) |
| 2 | A | 1 | Structured tabular data is organised in rows and columns with a fixed schema. Images, audio and free text are unstructured. [AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md) |
| 3 | D | 1 | Supervised classification learns from labelled examples to predict a category. Clustering and dimensionality reduction are unsupervised, and reinforcement learning learns from rewards. [AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md) |
| 4 | C | 1 | K-means groups similar records into clusters. Logistic and linear regression are supervised methods, and principal component analysis reduces dimensions. [AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md) |
| 5 | B | 1 | The transformer architecture uses self-attention and underlies modern large language models. [GenAI introduction](../section/gen-ai/genai-introduction.md) |
| 6 | C | 1 | A GAN has a generator that creates samples and a discriminator that tries to tell generated samples from real ones. Actor-critic belongs to reinforcement learning, and encoder-decoder describes other architectures. [GenAI introduction](../section/gen-ai/genai-introduction.md) |
| 7 | A | 1 | The test set is held back until the end, so it gives the final unbiased evaluation. The validation set is used during tuning, and the training set is used to fit the model. [AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md) |
| 8 | D | 1 | The F1 score is the harmonic mean of precision and recall. [AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md) |
| 9 | A | 1 | Precision is the share of predicted positives that are correct: TP/(TP+FP). Recall asks how many of the actual positives were found. [AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md) |
| 10 | B | 1 | Calculating sales tax follows a fixed formula, so a rule-based solution is better than ML. Classifying images, predicting churn and detecting anomalies are typical ML tasks. [AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md) |
| 11 | A, B | 1 | Customer satisfaction and return on investment measure business value. Learning rate and Gini impurity are training settings or model measures. [AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md) |
| 12 | D | 1 | Serverless inference scales to zero when idle and suits unpredictable, intermittent traffic. Real-time endpoints keep instances running, batch transform is for offline jobs, and asynchronous inference queues large requests. [Amazon SageMaker](../section/sagemaker/aws-sagemaker.md) |
| 13 | 1-B, 2-A, 3-C | 1 | Data Wrangler prepares data visually, Feature Store stores and shares features, and Model Registry catalogues and versions models. [Amazon SageMaker](../section/sagemaker/aws-sagemaker.md) |
| 14 | C | 2 | Generative models sample the next token from a probability distribution, so output can be non-deterministic and creative. [GenAI introduction](../section/gen-ai/genai-introduction.md) |
| 15 | C | 2 | A token is a unit of text, such as a word or part of a word, that the model processes. An embedding is a vector that stores meaning. [GenAI introduction](../section/gen-ai/genai-introduction.md) |
| 16 | D | 2 | Higher temperature makes the model more likely to pick less probable tokens, so output becomes more diverse. [Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md) |
| 17 | B | 2 | Top-k limits sampling to the k most probable next tokens. It does not set the output length or the context window size. [Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md) |
| 18 | A, D | 2 | Prompt latency depends mainly on model size and the number of input and output tokens. Temperature and top-p change how tokens are chosen, not how long the response takes. [GenAI introduction](../section/gen-ai/genai-introduction.md) |
| 19 | A | 2 | Amazon Bedrock gives API access to foundation models from several providers without managing infrastructure. JumpStart provides pre-trained models deployed in SageMaker AI, and Q Developer is a coding assistant. [Amazon Bedrock](../section/gen-ai/amazon-bedrock.md) |
| 20 | A | 2 | Amazon Bedrock Knowledge Bases provide managed retrieval augmented generation over your data. [Amazon Bedrock](../section/gen-ai/amazon-bedrock.md) |
| 21 | D | 2 | Guardrails for Amazon Bedrock filter harmful content, denied topics and sensitive information. [Amazon Bedrock](../section/gen-ai/amazon-bedrock.md) |
| 22 | C | 2 | Amazon Q Developer helps developers write, explain and troubleshoot code. Amazon Q Business answers questions from enterprise content. [GenAI introduction](../section/gen-ai/genai-introduction.md) |
| 23 | B | 2 | Amazon Polly converts text to speech. Transcribe converts speech to text, Comprehend analyses text, and Translate translates text. [AWS managed AI services](../section/aws-managed-ai-services/aws-managed-ai-services.md) |
| 24 | D | 2 | Amazon Textract extracts text, tables and forms from scanned documents. Rekognition analyses images, Comprehend analyses text, and Transcribe transcribes audio. [AWS managed AI services](../section/aws-managed-ai-services/aws-managed-ai-services.md) |
| 25 | B | 2 | Amazon Personalize builds personalised recommendation models. Forecast predicts time series, Kendra is enterprise search, and Comprehend analyses text. [AWS managed AI services](../section/aws-managed-ai-services/aws-managed-ai-services.md) |
| 26 | A | 2 | Amazon Bedrock Knowledge Bases provide managed retrieval augmented generation over company documents. Model evaluation scores outputs, Comprehend analyses text, and Guardrails filter content. [Amazon Bedrock](../section/gen-ai/amazon-bedrock.md) |
| 27 | C | 2 | Fraud detection is a real-world AI use case named in the exam guide: a model learns patterns from historical data and flags suspicious events. [AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md) |
| 28 | 1-B, 2-C, 3-A, 4-D | 2 | Comprehend analyses text sentiment and entities, Rekognition analyses images and video, Transcribe converts speech to text, and Translate translates text. [AWS managed AI services](../section/aws-managed-ai-services/aws-managed-ai-services.md) |
| 29 | B | 2 | Polly lexicons customise the pronunciation of specific words such as brand names. Speech marks give timing information, and neural voices and speaking styles change how speech sounds. [AWS managed AI services](../section/aws-managed-ai-services/aws-managed-ai-services.md) |
| 30 | A | 2 | An Amazon Lex bot is built from intents, the sample utterances that invoke them, and slots that capture values. [AWS managed AI services](../section/aws-managed-ai-services/aws-managed-ai-services.md) |
| 31 | D | 3 | A prompt is natural-language input that asks a generative model to perform a task. [Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md) |
| 32 | C | 3 | Few-shot prompting includes a few examples of the task in the prompt. Zero-shot gives no examples. [Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md) |
| 33 | A | 3 | Chain-of-thought prompting asks the model to reason step by step. [Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md) |
| 34 | B | 3 | Context gives background information such as the target audience. [Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md) |
| 35 | C | 3 | RAG retrieves current documents and adds them to the prompt, so answers stay current without retraining. Continued pre-training needs training, and temperature and max tokens do not add knowledge. [Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md) |
| 36 | D | 3 | Fine-tuning trains a model further on labelled prompt-completion pairs to change its behaviour. [Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md) |
| 37 | A | 3 | RLHF uses human rankings of outputs to align a model with human preferences. Instruction fine-tuning uses prompt-completion pairs, and continued pre-training uses unlabelled text. [Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md) |
| 38 | B | 3 | BLEU is commonly used to evaluate machine translation. ROUGE is used for summarisation. [Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md) |
| 39 | C | 3 | ROUGE is commonly used to evaluate summarisation by comparing overlap with reference summaries. BLEU is used for translation. [Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md) |
| 40 | B, C | 3 | Latency requirements and cost are design considerations for foundation model applications. [Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md) |
| 41 | D | 3 | Bedrock batch inference processes large offline jobs at a lower price than on-demand. Provisioned throughput is for steady traffic that needs guaranteed capacity. [Amazon Bedrock](../section/gen-ai/amazon-bedrock.md) |
| 42 | 2 → 3 → 1 | 3 | Start with the simplest change: clarify instructions and add context, then add few-shot examples, and consider fine-tuning only if needed. [Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md) |
| 43 | C | 3 | Amazon Neptune Analytics combines graph data with vector similarity. Aurora PostgreSQL with pgvector, OpenSearch Service and S3 Vectors store vectors but are not graph databases. [Vector stores and GenAI building blocks](../section/gen-ai/vector-stores-and-genai-building-blocks.md) |
| 44 | B | 3 | Prompt templates are reusable prompt structures with variables that are filled in for each request. [Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md) |
| 45 | D | 3 | Human evaluation uses people to judge qualities such as helpfulness and safety. [Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md) |
| 46 | A | 3 | Amazon Bedrock AgentCore is the platform for deploying and operating agents that plan steps and call APIs or tools to complete tasks. [Amazon Bedrock](../section/gen-ai/amazon-bedrock.md) |
| 47 | B | 3 | Data labelling adds the correct answers to training data so a supervised model can learn from it. [AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md#ml-development-lifecycle) |
| 48 | C | 4 | Fairness is a responsible AI dimension. Throughput, latency and elasticity are performance properties. [Responsible AI](../section/ai-challenges-and-responsibilities/responsible-ai.md) |
| 49 | D | 4 | Training only on previously approved loans leaves out applicants who were declined, which is selection bias. [Responsible AI](../section/ai-challenges-and-responsibilities/responsible-ai.md) |
| 50 | A | 4 | SageMaker Clarify detects bias and explains predictions. Model Monitor watches deployed models, and Model Cards document models. [Responsible AI](../section/ai-challenges-and-responsibilities/responsible-ai.md) |
| 51 | B | 4 | SageMaker Model Cards record a model's intended use, risks, training details and limitations. AI Service Cards describe AWS AI services. [Responsible AI](../section/ai-challenges-and-responsibilities/responsible-ai.md) |
| 52 | A | 4 | Clarify uses SHAP values to show how much each feature contributed to a prediction. [Responsible AI](../section/ai-challenges-and-responsibilities/responsible-ai.md) |
| 53 | C, D | 4 | Grounding answers with retrieved sources and human review can reduce hallucinations. Maximising temperature and removing context make them more likely. [Responsible AI](../section/ai-challenges-and-responsibilities/responsible-ai.md) |
| 54 | C | 4 | Human-in-the-loop review sends low-confidence predictions to people before they are used. [Responsible AI](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#hallucination-detection-and-grounding) |
| 55 | D | 4 | Model Monitor can track bias drift, which is related to fairness, as well as data quality, model quality and feature attribution drift. [Responsible AI](../section/ai-challenges-and-responsibilities/responsible-ai.md) |
| 56 | A | 4 | AWS AI Service Cards explain the intended uses, limitations and responsible AI design of AWS AI services. Model Cards document a customer's own model. [Responsible AI](../section/ai-challenges-and-responsibilities/responsible-ai.md) |
| 57 | C | 5 | Under the shared responsibility model, the customer is responsible for securing its own data, including data stored in S3. [Security, compliance and governance](../section/aws-security-services/security-compliance-and-governance.md) |
| 58 | D | 5 | AWS KMS creates and manages encryption keys. Secrets Manager stores secrets, Macie finds sensitive data, and Certificate Manager manages TLS certificates. [Security, compliance and governance](../section/aws-security-services/security-compliance-and-governance.md) |
| 59 | B | 5 | AWS CloudTrail records API calls, including who made them and when. Config tracks resource configurations. [Security, compliance and governance](../section/aws-security-services/security-compliance-and-governance.md) |
| 60 | A | 5 | AWS Artifact provides on-demand access to AWS compliance reports. Audit Manager collects evidence for audits, and Config checks configuration compliance. [Security, compliance and governance](../section/aws-security-services/security-compliance-and-governance.md) |
| 61 | D | 5 | Amazon Macie discovers sensitive data such as PII in S3. Comprehend can detect PII in text you send it, but Macie is the service for scanning S3. [Security, compliance and governance](../section/aws-security-services/security-compliance-and-governance.md) |
| 62 | C | 5 | Prompt injection manipulates a model through crafted input so that it bypasses its instructions. Data poisoning tampers with training data. [GenAI challenges](../section/ai-challenges-and-responsibilities/genai-challenges.md) |
| 63 | C, D | 5 | SageMaker Role Manager personas and IAM policies that grant only needed actions support least privilege. Public buckets and sharing root credentials do the opposite. [Security, compliance and governance](../section/aws-security-services/security-compliance-and-governance.md) |
| 64 | 1-B, 2-A, 3-C | 5 | AWS Config tracks resource configuration compliance, AWS Audit Manager collects audit evidence, and SageMaker ML Lineage Tracking records ML artifacts and lineage. [Security, compliance and governance](../section/aws-security-services/security-compliance-and-governance.md) |
| 65 | B | 5 | Data residency refers to where data is stored and processed geographically. Data retention is about how long data is kept, and data lineage is about where data came from. [Security, compliance and governance](../section/aws-security-services/security-compliance-and-governance.md) |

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

Review weak domains using: [AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md), [GenAI introduction](../section/gen-ai/genai-introduction.md), [Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md), [Responsible AI](../section/ai-challenges-and-responsibilities/responsible-ai.md), [Security, compliance and governance](../section/aws-security-services/security-compliance-and-governance.md), [cheat sheet](../cheat-sheet.md).

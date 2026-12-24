# Practice Questions — Round 2

More original AIF-C01-style questions, including **multiple response** (choose two or more), **ordering** and **matching** items like those on the exam. Each question is followed directly by its answer and explanation.

| Section | Questions | Domain |
|---|---|---|
| [AI and ML fundamentals](#ai-and-ml-fundamentals) | R1–R11 | Domain 1 |
| [Generative AI fundamentals](#generative-ai-fundamentals) | R12–R24 | Domain 2 |
| [Foundation model applications](#foundation-model-applications) | R25–R39 | Domain 3 |
| [Responsible AI](#responsible-ai) | R40–R47 | Domain 4 |
| [Security, compliance and governance](#security-compliance-and-governance) | R48–R55 | Domain 5 |

## AI and ML fundamentals

### R1. Which SageMaker built-in algorithm is designed for anomaly detection on tabular data?

- A. DeepAR
- B. Random Cut Forest
- C. K-means
- D. PCA

**Answer:** B
**Explanation:** Random Cut Forest detects anomalies. [03](../notes/03-sagemaker.md)

---

### R2. Which SageMaker built-in algorithm forecasts time series?

- A. Sequence-to-sequence
- B. Linear Learner
- C. BlazingText
- D. DeepAR

**Answer:** D
**Explanation:** DeepAR is for time-series forecasting.

---

### R3. A model labels every pixel in an image as road, car or pedestrian. Which problem type is this?

- A. Semantic segmentation
- B. Object detection
- C. Clustering
- D. Image classification

**Answer:** A
**Explanation:** Pixel-level labelling is semantic segmentation.

---

### R4. (Multiple response) Which TWO are examples of unsupervised learning tasks? (Select TWO.)

- A. Dimensionality reduction
- B. Next-word generation with labels
- C. Spam classification
- D. Customer segmentation
- E. House price prediction

**Answer:** A, D
**Explanation:** Segmentation (clustering) and dimensionality reduction use unlabeled data.

---

### R5. (Multiple response) Which TWO describe small language models (SLMs)? (Select TWO.)

- A. Best suited to the most complex multi-step reasoning tasks
- B. Usually more accurate than large language models on every task
- C. Lower compute and memory needs
- D. Suitable for mobile and edge devices

**Answer:** C, D
**Explanation:** SLMs are lightweight and suited to mobile/edge. [01](../notes/01-ai-ml-fundamentals.md)

---

### R6. (Ordering) Put these ML workflow stages in order.

1. Model deployment  2. Data collection  3. Model training and tuning  4. Data preparation  5. Monitoring

**Answer:** 2 → 4 → 3 → 1 → 5
**Explanation:** Collect, prepare, train/tune, deploy, monitor.

---

### R7. A phone survey reports higher satisfaction than an online form for the same service. Which bias is most likely?

- A. Selection bias
- B. Confirmation bias
- C. Measurement bias
- D. Label bias

**Answer:** C
**Explanation:** Different collection methods causing different results is measurement bias.

---

### R8. Which metric is most useful when large prediction errors are especially costly?

- A. R²
- B. RMSE
- C. MAE
- D. MAPE

**Answer:** B
**Explanation:** RMSE penalises large errors more.

---

### R9. A model has high bias and low variance. What does this usually mean?

- A. Data leakage
- B. High variance
- C. Underfitting
- D. Overfitting

**Answer:** C
**Explanation:** High bias, low variance is underfitting.

---

### R10. (Matching) Match each learning type to its description.

1. Reinforcement learning  2. Semi-supervised learning  3. Self-supervised learning
A. Generates its own labels from the data (pretext task)  B. Learns from rewards in an environment  C. Uses a small labelled set plus many unlabeled records

**Answer:** 1-B, 2-C, 3-A
**Explanation:** Definitions of each learning type.

---

### R11. Which SageMaker feature runs many training jobs with different hyperparameter values to optimise an objective metric?

- A. Ground Truth
- B. Model Monitor
- C. Feature Store
- D. Automatic Model Tuning

**Answer:** D
**Explanation:** AMT optimises hyperparameters.

---

## Generative AI fundamentals

### R12. What is an embedding?

- A. A numeric vector representing meaning
- B. A token
- C. A guardrail policy
- D. A model weight

**Answer:** A
**Explanation:** Embeddings are vectors representing meaning. [10](../notes/10-vector-stores-and-genai-building-blocks.md)

---

### R13. What does the context window limit?

- A. The maximum output length only
- B. The number of parameters in the model
- C. Tokens the model can consider in one request
- D. The number of requests per second

**Answer:** C
**Explanation:** Context window is measured in tokens.

---

### R14. A company wants to store document embeddings and run semantic search over millions of documents at scale. Which AWS option is commonly used as the vector store?

- A. Amazon DynamoDB
- B. Amazon OpenSearch Service
- C. Amazon RDS for MySQL
- D. Amazon Redshift

**Answer:** B
**Explanation:** OpenSearch supports vector search.

---

### R15. A team already uses PostgreSQL and wants to store embeddings next to relational data. Which option fits?

- A. Aurora PostgreSQL with pgvector
- B. Amazon OpenSearch Service
- C. Amazon DynamoDB
- D. Amazon Neptune Analytics

**Answer:** A
**Explanation:** pgvector adds vector search to PostgreSQL.

---

### R16. (Multiple response) Which TWO usually increase the cost of a Bedrock on-demand request? (Select TWO.)

- A. More input tokens
- B. Lower temperature
- C. A higher top-k value
- D. More output tokens

**Answer:** A, D
**Explanation:** On-demand pricing is based on input and output tokens. [09](../notes/09-amazon-bedrock.md)

---

### R17. Which pricing option suits steady, high-volume Bedrock traffic that needs guaranteed throughput?

- A. On-demand
- B. Batch inference
- C. On-demand with a smaller model
- D. Provisioned throughput

**Answer:** D
**Explanation:** Provisioned throughput gives committed capacity.

---

### R18. Which statement about RAG is correct?

- A. It changes the model weights using retrieved documents
- B. It retrieves relevant documents and adds them to the prompt
- C. It retrains the model on company data
- D. It works only when the documents are labelled

**Answer:** B
**Explanation:** RAG retrieves context without retraining.

---

### R19. (Ordering) Put the RAG steps in order for answering a question.

1. Foundation model generates an answer  2. Embed the user question  3. Retrieve similar chunks  4. Build a prompt with retrieved context

**Answer:** 2 → 3 → 4 → 1
**Explanation:** Embed question, retrieve, build prompt, generate.

---

### R20. What do Bedrock Agents add?

- A. Storage for embeddings in a vector database
- B. Automatic evaluation of model outputs
- C. Ability to plan steps and call APIs or functions to complete tasks
- D. Filtering of harmful content and denied topics

**Answer:** C
**Explanation:** Agents plan and call actions.

---

### R21. (Multiple response) Which TWO are Bedrock Guardrails capabilities? (Select TWO.)

- A. Provisioned throughput for guaranteed capacity
- B. Sensitive information (PII) filters
- C. Automatic fine-tuning of the model
- D. Denied topics

**Answer:** B, D
**Explanation:** Guardrails include denied topics and sensitive information filters.

---

### R22. Which AWS offering is a no-code playground where learners can build small generative AI apps?

- A. PartyRock
- B. Amazon SageMaker Canvas
- C. Amazon Bedrock Knowledge Bases
- D. Amazon Q Developer

**Answer:** A
**Explanation:** PartyRock is a no-code GenAI playground.

---

### R23. (Matching) Match Amazon Q variants to uses.

1. Amazon Q Business  2. Amazon Q Developer  3. Amazon Q in QuickSight
A. Code completion and troubleshooting  B. Natural-language questions and visuals in BI dashboards  C. Answers from enterprise data with permissions

**Answer:** 1-C, 2-A, 3-B
**Explanation:** Q variants. [02](../notes/02-generative-ai-fundamentals.md)

---

### R24. Which feature of Amazon Q Business lets admins control responses for specific topics?

- A. Amazon Q Business index
- B. Amazon Q Business retriever
- C. Amazon Q Business plugins
- D. Topic-level admin controls

**Answer:** D
**Explanation:** Admin controls include topic-level controls.

---

## Foundation model applications

### R25. Which prompt component sets constraints such as "keep the answer under 200 words"?

- A. Context
- B. Negative prompt
- C. Output indicator
- D. Input data

**Answer:** C
**Explanation:** Output indicator specifies format or length. [05](../notes/05-foundation-model-applications.md)

---

### R26. Which technique tells the model what to avoid, such as technical jargon?

- A. RAG
- B. Negative prompting
- C. Distillation
- D. Zero-shot

**Answer:** B
**Explanation:** Negative prompts state what to avoid.

---

### R27. Which prompting technique gives no examples?

- A. Fine-tuning
- B. One-shot
- C. Few-shot
- D. Zero-shot

**Answer:** D
**Explanation:** Zero-shot uses no examples.

---

### R28. Providing exactly one example in a prompt is called:

- A. One-shot (single-shot)
- B. Zero-shot
- C. Continued pre-training
- D. Chain-of-thought

**Answer:** A
**Explanation:** One example is one-shot.

---

### R29. (Multiple response) Which TWO inference parameters control output diversity? (Select TWO.)

- A. Top-p
- B. Stop sequences
- C. Temperature
- D. Maximum output length

**Answer:** A, C
**Explanation:** Temperature and top-p affect diversity.

---

### R30. A company has a large unlabelled corpus of legal documents and wants the model to learn legal language. Which customisation fits best?

- A. Zero-shot prompting
- B. Instruction fine-tuning with a few labelled examples
- C. Retrieval Augmented Generation
- D. Continued pre-training

**Answer:** D
**Explanation:** Continued pre-training uses unlabelled domain data.

---

### R31. Which approach creates a smaller, faster model that mimics a larger one?

- A. RAG
- B. Distillation
- C. Quantization of a model
- D. Continued pre-training

**Answer:** B
**Explanation:** Distillation trains a smaller model from a larger one.

---

### R32. Which metric is commonly used for summarisation quality?

- A. BLEU
- B. RMSE
- C. ROUGE
- D. Perplexity

**Answer:** C
**Explanation:** ROUGE for summarisation.

---

### R33. Which metric measures semantic similarity using embeddings?

- A. BERTScore
- B. ROUGE
- C. MAPE
- D. BLEU

**Answer:** A
**Explanation:** BERTScore uses embeddings.

---

### R34. Lower perplexity generally indicates:

- A. Better language modelling
- B. Worse language modelling
- C. More bias
- D. Higher latency

**Answer:** A
**Explanation:** Lower perplexity is better.

---

### R35. (Ordering) Order these customisation approaches from least to most effort in typical cases.

1. Fine-tuning  2. Prompt engineering  3. Continued pre-training

**Answer:** 2 → 1 → 3
**Explanation:** Prompting is least effort; continued pre-training needs large corpora.

---

### R36. (Matching) Match the evaluation method to its description.

1. Automatic evaluation  2. Human evaluation  3. Business metrics
A. Reviewers rate outputs  B. Metrics computed on benchmark or custom datasets  C. Measures such as user satisfaction or conversion

**Answer:** 1-B, 2-A, 3-C
**Explanation:** Evaluation methods.

---

### R37. Which Bedrock feature lets you compare models using automatic or human evaluation?

- A. Knowledge Bases
- B. Guardrails
- C. Model evaluation
- D. Prompt Management

**Answer:** C
**Explanation:** Bedrock model evaluation supports automatic and human evaluation.

---

### R38. Which is a benefit of prompt templates?

- A. Automatic fine-tuning of the model
- B. Lower inference cost per token
- C. Guaranteed factual accuracy
- D. Consistent prompts across tasks

**Answer:** D
**Explanation:** Templates give consistency.

---

### R39. (Multiple response) Which TWO help reduce hallucinations? (Select TWO.)

- A. Removing retrieved context from the prompt
- B. Grounding answers with RAG
- C. Guardrails with grounding checks
- D. Raising the temperature

**Answer:** B, C
**Explanation:** Grounding reduces hallucinations. [06](../notes/06-responsible-ai.md)

---

## Responsible AI

### R40. (Multiple response) Which TWO are dimensions of responsible AI? (Select TWO.)

- A. Fairness
- B. Throughput
- C. Explainability
- D. Elasticity

**Answer:** A, C
**Explanation:** Fairness and explainability are responsible AI dimensions.

---

### R41. Which AWS documents describe intended uses, limitations and responsible AI design of AWS AI services?

- A. SageMaker Model Cards
- B. AWS AI Service Cards
- C. AWS Artifact reports
- D. Amazon SageMaker Clarify reports

**Answer:** B
**Explanation:** AI Service Cards document responsible AI details.

---

### R42. Which Clarify output explains a single prediction?

- A. Global explanation
- B. Model Card
- C. Local explanation
- D. Partial dependence plot

**Answer:** C
**Explanation:** Local explanations explain one prediction.

---

### R43. Which plot shows how changing a feature value affects model predictions?

- A. Histogram of one feature
- B. Precision-recall curve
- C. ROC curve
- D. Partial dependence plot

**Answer:** D
**Explanation:** Partial dependence plots.

---

### R44. A company wants low-confidence predictions from its ML models to be routed to human reviewers before they are used. Which service provides this human review workflow?

- A. Amazon SageMaker Ground Truth
- B. Amazon A2I
- C. Amazon SageMaker Clarify
- D. Amazon SageMaker Model Monitor

**Answer:** B
**Explanation:** A2I adds human review. Note: Amazon SageMaker A2I is no longer open to new customers ([Using Amazon Augmented AI for Human Review](https://docs.aws.amazon.com/sagemaker/latest/dg/a2i-use-augmented-ai-a2i-human-review-loops.html)).

---

### R45. (Multiple response) Which TWO help detect or monitor bias? (Select TWO.)

- A. SageMaker Model Cards
- B. SageMaker Model Monitor bias drift
- C. SageMaker Clarify
- D. SageMaker Ground Truth

**Answer:** B, C
**Explanation:** Clarify and bias drift monitoring.

---

### R46. Which model type is generally easier to interpret directly?

- A. Decision tree
- B. Large ensemble
- C. LLM
- D. Deep neural network

**Answer:** A
**Explanation:** Trees are relatively interpretable.

---

### R47. (Matching) Match the term.

1. Toxicity  2. Hallucination  3. Transparency
A. Fabricated but plausible output  B. Harmful or offensive output  C. Sharing information about how a system works and its limits

**Answer:** 1-B, 2-A, 3-C
**Explanation:** Definitions.

---

## Security, compliance and governance

### R48. Which service discovers sensitive data such as PII in Amazon S3?

- A. Amazon Comprehend PII detection
- B. Amazon Inspector
- C. AWS Config
- D. Amazon Macie

**Answer:** D
**Explanation:** Macie finds sensitive data in S3. [07](../notes/07-security-compliance-governance.md)

---

### R49. An audit team wants to automate the collection of evidence for compliance audits against frameworks such as SOC 2 and PCI DSS. Which service does this?

- A. AWS Audit Manager
- B. AWS Config
- C. AWS Artifact
- D. AWS CloudTrail

**Answer:** A
**Explanation:** Audit Manager collects audit evidence.

---

### R50. Which service tracks resource configuration changes for compliance?

- A. AWS CloudTrail
- B. AWS Audit Manager
- C. AWS Config
- D. Amazon Inspector

**Answer:** C
**Explanation:** Config tracks configuration compliance.

---

### R51. Which service lets you connect privately to AWS services without traversing the public internet?

- A. AWS Direct Connect
- B. AWS PrivateLink
- C. An internet gateway
- D. Amazon CloudFront

**Answer:** B
**Explanation:** PrivateLink provides private connectivity.

---

### R52. A prompt from a user tries to make a chatbot ignore its safety instructions. What is this attack called?

- A. Prompt injection
- B. Data poisoning
- C. Model inversion
- D. Data drift

**Answer:** A
**Explanation:** Prompt injection manipulates model instructions.

---

### R53. (Multiple response) Which TWO are customer responsibilities under the shared responsibility model for managed AI services? (Select TWO.)

- A. Physical security of data centres
- B. Patching the infrastructure that hosts the managed service
- C. Classifying and protecting customer data
- D. Managing IAM access to data

**Answer:** C, D
**Explanation:** Customers manage access and their data.

---

### R54. (Multiple response) Which TWO help protect data used by AI systems? (Select TWO.)

- A. Least-privilege IAM policies
- B. Public S3 buckets for training data
- C. Encryption at rest with KMS
- D. Sharing long-term access keys in prompts

**Answer:** A, C
**Explanation:** Encryption and least privilege.

---

### R55. (Matching) Match the governance need to the tool.

1. Download compliance reports  2. Record API activity  3. Track ML artifact lineage
A. AWS CloudTrail  B. SageMaker ML Lineage Tracking  C. AWS Artifact

**Answer:** 1-C, 2-A, 3-B
**Explanation:** Artifact, CloudTrail, lineage tracking.

---

Back to [practice questions round 1](practice-questions.md) · [mock exam](mock-exam.md)

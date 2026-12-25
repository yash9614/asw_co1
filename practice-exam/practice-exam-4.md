# Practice Test 4

65 original questions. Each question is followed directly by a collapsible **Answer** block with the correct answer and explanation. Multiple-response questions are marked **(Select TWO.)** or similar.

| Domain | Questions |
|---|---|
| Domain 1 · Fundamentals of AI and ML | 1–13 (13) |
| Domain 2 · Fundamentals of Generative AI | 14–29 (16) |
| Domain 3 · Applications of Foundation Models | 30–47 (18) |
| Domain 4 · Guidelines for Responsible AI | 48–56 (9) |
| Domain 5 · Security, Compliance and Governance | 57–65 (9) |

## Domain 1 · Fundamentals of AI and ML

1. Which metric is most useful when large prediction errors are especially costly?

    - A. R²
    - B. RMSE
    - C. MAE
    - D. MAPE

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: RMSE penalises large errors more.
    </details>

2. A model has high bias and low variance. What does this usually mean?

    - A. Data leakage
    - B. High variance
    - C. Underfitting
    - D. Overfitting

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: High bias, low variance is underfitting.
    </details>

3. Match each learning type to its description.

    1. Reinforcement learning  2. Semi-supervised learning  3. Self-supervised learning  
    A. Generates its own labels from the data (pretext task)  B. Learns from rewards in an environment  C. Uses a small labelled set plus many unlabeled records  

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: 1-B, 2-C, 3-A

    Explanation: Definitions of each learning type.
    </details>

4. Which SageMaker feature runs many training jobs with different hyperparameter values to optimise an objective metric?

    - A. Ground Truth
    - B. Model Monitor
    - C. Feature Store
    - D. Automatic Model Tuning

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: AMT optimises hyperparameters.
    </details>

5. A supermarket wants to find which products are frequently bought together. Which technique fits?

    - A. Image classification
    - B. Linear regression
    - C. Reinforcement learning
    - D. Association rule learning

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Association rules find items that occur together. [AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md)
    </details>

6. Which algorithm is classically associated with association rule learning?

    - A. K-means
    - B. Random Cut Forest
    - C. Apriori
    - D. DeepAR

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Apriori.
    </details>

7. Which hyperparameter controls the step size when updating model weights?

    - A. Batch size
    - B. Learning rate
    - C. Number of epochs
    - D. Early stopping patience

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Learning rate is the step size.
    </details>

8. Training for too many epochs most commonly leads to:

    - A. Underfitting
    - B. Lower data quality
    - C. Overfitting
    - D. Data leakage from the test set

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Too many epochs can overfit.
    </details>

9. Which TWO can help reduce overfitting? (Select TWO.)

    - A. Early stopping
    - B. Training longer on the same small dataset
    - C. More diverse training data
    - D. Removing the validation set

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A, C

    Explanation: Early stopping and more diverse data reduce overfitting.
    </details>

10. Which tuning method tries every combination of hyperparameter values?

    - A. Grid search
    - B. Data augmentation
    - C. Random search
    - D. Early stopping

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Grid search is exhaustive.
    </details>

11. Put these ML project phases in order.

    1. Deployment  2. Define business goals  3. Model development  4. Data processing  5. Monitoring  

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: 2 → 4 → 3 → 1 → 5

    Explanation: Goals, data, modelling, deployment, monitoring.
    </details>

12. RLHF mainly helps to:

    - A. Reduce the size of the model
    - B. Encrypt the training data
    - C. Replace the need for any human involvement
    - D. Align model outputs with human preferences

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: RLHF aligns outputs with human feedback.
    </details>

13. A media company wants Rekognition to detect its own product logos. Which feature fits?

    - A. Rekognition face comparison
    - B. Rekognition Custom Labels
    - C. Rekognition content moderation
    - D. Rekognition celebrity recognition

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Custom Labels trains on your own images. [AWS managed AI services](../section/aws-managed-ai-services/aws-managed-ai-services.md)
    </details>

## Domain 2 · Fundamentals of Generative AI

14. A company wants to store document embeddings and run semantic search over millions of documents at scale. Which AWS option is commonly used as the vector store?

    - A. Amazon DynamoDB
    - B. Amazon OpenSearch Service
    - C. Amazon RDS for MySQL
    - D. Amazon Redshift

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: OpenSearch supports vector search.
    </details>

15. A team already uses PostgreSQL and wants to store embeddings next to relational data. Which option fits?

    - A. Aurora PostgreSQL with pgvector
    - B. Amazon OpenSearch Service
    - C. Amazon DynamoDB
    - D. Amazon Neptune Analytics

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: pgvector adds vector search to PostgreSQL.
    </details>

16. Which TWO usually increase the cost of a Bedrock on-demand request? (Select TWO.)

    - A. More input tokens
    - B. Lower temperature
    - C. A higher top-k value
    - D. More output tokens

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A, D

    Explanation: On-demand pricing is based on input and output tokens. [Amazon Bedrock](../section/gen-ai/amazon-bedrock.md)
    </details>

17. Which pricing option suits steady, high-volume Bedrock traffic that needs guaranteed throughput?

    - A. On-demand
    - B. Batch inference
    - C. On-demand with a smaller model
    - D. Provisioned throughput

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Provisioned throughput gives committed capacity.
    </details>

18. Which statement about RAG is correct?

    - A. It changes the model weights using retrieved documents
    - B. It retrieves relevant documents and adds them to the prompt
    - C. It retrains the model on company data
    - D. It works only when the documents are labelled

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: RAG retrieves context without retraining.
    </details>

19. Put the RAG steps in order for answering a question.

    1. Foundation model generates an answer  2. Embed the user question  3. Retrieve similar chunks  4. Build a prompt with retrieved context  

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: 2 → 3 → 4 → 1

    Explanation: Embed question, retrieve, build prompt, generate.
    </details>

20. What does an AI agent add to a foundation model application?

    - A. Storage for embeddings in a vector database
    - B. Automatic evaluation of model outputs
    - C. Ability to plan steps and call APIs or functions to complete tasks
    - D. Filtering of harmful content and denied topics

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: An agent uses a foundation model to plan steps and call tools or APIs to complete a task. Vector stores hold embeddings, evaluation scores outputs, and Guardrails filter content. ([Agentic AI](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#agentic-ai))
    </details>

21. Which TWO are Bedrock Guardrails capabilities? (Select TWO.)

    - A. Provisioned throughput for guaranteed capacity
    - B. Sensitive information (PII) filters
    - C. Automatic fine-tuning of the model
    - D. Denied topics

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B, D

    Explanation: Guardrails include denied topics and sensitive information filters.
    </details>

22. A company wants to compare several foundation models on Amazon Bedrock with automatic scoring on benchmark datasets before choosing one. Which Bedrock feature should it use?

    - A. Amazon Bedrock Guardrails
    - B. Amazon Bedrock model evaluation
    - C. Amazon Bedrock Knowledge Bases
    - D. Amazon Bedrock Prompt Management

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Amazon Bedrock model evaluation compares models with automatic or human evaluation, including benchmark datasets. Guardrails filter content, Knowledge Bases provide retrieval, and Prompt Management manages prompts. ([Amazon Bedrock](../section/gen-ai/amazon-bedrock.md))
    </details>

23. Match each Amazon Quick capability to its use.

    1. Quick Sight  2. Flows  3. Index  
    A. No-code automation of routine tasks  B. Connecting company data so answers are grounded  C. Business intelligence dashboards  

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: 1-C, 2-A, 3-B

    Explanation: Quick Sight provides business intelligence dashboards, Flows automates routine tasks without code, and Index connects company data so answers are grounded in it. ([Amazon Quick and Amazon Q](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#amazon-quick-and-amazon-q))
    </details>

24. Which Amazon Quick capability provides business intelligence dashboards?

    - A. Amazon Quick Flows
    - B. Amazon Quick Index
    - C. Amazon Quick Apps
    - D. Amazon Quick Sight

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Amazon Quick Sight provides business intelligence dashboards. Flows automates routine tasks, Index connects company data so answers are grounded, and Apps are small applications built in Quick. ([Amazon Quick and Amazon Q](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#amazon-quick-and-amazon-q))
    </details>

25. An LLM gives outdated answers about recent events because of its:

    - A. Context window size
    - B. Temperature setting
    - C. Tokenizer vocabulary
    - D. Knowledge cutoff

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Knowledge cutoff. [GenAI introduction](../section/gen-ai/genai-introduction.md)
    </details>

26. Which Bedrock feature checks whether an image was generated by Amazon Titan Image Generator?

    - A. Watermark detection
    - B. Guardrails content filters
    - C. Model invocation logging
    - D. Model evaluation

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Watermark detection.
    </details>

27. Which TWO do NOT affect Bedrock pricing? (Select TWO.)

    - A. Top-p
    - B. Chosen model
    - C. Temperature
    - D. Number of input tokens

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A, C

    Explanation: Sampling parameters change behaviour, not price.
    </details>

28. A developer reads that a foundation model is billed per input and output token. What does "token" mean here?

    - A. A vector that stores the meaning of a document
    - B. A GPU instance type
    - C. An API credential
    - D. A small piece of text, often a whole word or a word fragment, that the model processes

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: A token is a unit of text such as a word or sub-word. A credential is unrelated; a meaning vector is an embedding; tokens are not instance types. [Core concepts](../section/gen-ai/genai-introduction.md#core-concepts)
    </details>

29. Which term describes numeric vectors that represent the meaning of text, so that texts with similar meanings are close together?

    - A. Embeddings
    - B. Tokens
    - C. Hyperparameters
    - D. Stop sequences

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Embeddings are numeric meaning vectors. Tokens are text units; hyperparameters are training settings; stop sequences end generation. [Tokens, embeddings and context windows](../section/gen-ai/vector-stores-and-genai-building-blocks.md#tokens-embeddings-and-context-windows)
    </details>

## Domain 3 · Applications of Foundation Models

30. A localisation team wants an automatic score that compares machine-translated product manuals with professional reference translations. Which metric is designed for this?

    - A. BLEU
    - B. RMSE
    - C. AUC
    - D. ROUGE

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: BLEU compares generated translations with reference translations. ROUGE is mainly used for summarisation, and RMSE and AUC evaluate traditional ML models. [Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md#evaluating-foundation-models-34-general-aws-knowledge)
    </details>

31. A team wants to judge qualities such as helpfulness, tone and correctness across thousands of model responses, without hiring human reviewers. Which approach fits best?

    - A. A confusion matrix
    - B. Amazon Bedrock model evaluation using a judge model (LLM-as-a-judge)
    - C. RMSE on a regression dataset
    - D. Counting the number of output tokens

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: LLM-as-a-judge uses a language model to score another model's responses, and Amazon Bedrock model evaluation supports this. Confusion matrices and RMSE are for traditional ML, and token counts do not measure quality. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#llm-as-a-judge)
    </details>

32. A company deployed an AI agent that resolves support tickets. Which metric best shows whether the agent meets its business goal?

    - A. Task completion rate
    - B. Size of the vector store
    - C. Number of model parameters
    - D. Number of prompt versions

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Task completion rate measures how often the agent completes the task it was given, which reflects the business goal. The other options describe the model or infrastructure. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#evaluating-rag-agents-and-workflows)
    </details>

33. A RAG application uses Amazon Aurora PostgreSQL as its store. Which extension lets the database store embeddings and run similarity searches next to relational data?

    - A. Amazon Aurora Auto Scaling
    - B. pg_stat_statements
    - C. PostGIS
    - D. pgvector

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: pgvector adds vector storage and similarity search to PostgreSQL, including Aurora PostgreSQL. PostGIS is for geospatial data, and the other options are monitoring or scaling features. [Vector stores and GenAI building blocks](../section/gen-ai/vector-stores-and-genai-building-blocks.md#vector-stores-on-aws)
    </details>

34. A RAG application often misses details because it retrieves passages about the wrong product, although the passages use similar wording. The documents have a product metadata field. Which change is most likely to improve retrieval relevance?

    - A. Lower the maximum output tokens
    - B. Remove the embedding model
    - C. Apply metadata filtering on the product field
    - D. Increase the temperature

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Metadata filtering restricts retrieval to documents that match a field such as product, which improves relevance. Temperature and output length affect generation, not retrieval. [Vector stores and GenAI building blocks](../section/gen-ai/vector-stores-and-genai-building-blocks.md#vector-stores-on-aws)
    </details>

35. A RAG application splits long documents into passages before it creates embeddings. What is this step called?

    - A. Chunking
    - B. Quantization
    - C. Fine-tuning
    - D. Token sampling

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Chunking splits documents into passages that are embedded and stored for retrieval. The chunk size and overlap affect retrieval quality. ([Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md))
    </details>

36. A RAG application gives poor retrieval results. The team finds that the documents were embedded with one embedding model and user questions are embedded with a different embedding model. What should the team do?

    - A. Increase the temperature
    - B. Increase the maximum output length
    - C. Switch to batch inference
    - D. Use the same embedding model for documents and queries

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Documents and queries must be embedded with the same embedding model so that their vectors are comparable. The other changes affect generation or processing mode, not retrieval. [Vector stores and GenAI building blocks](../section/gen-ai/vector-stores-and-genai-building-blocks.md#vector-stores-on-aws)
    </details>

37. Which prompt component sets constraints such as "keep the answer under 200 words"?

    - A. Context
    - B. Negative prompt
    - C. Output indicator
    - D. Input data

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Output indicator specifies format or length. [Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md)
    </details>

38. Which technique tells the model what to avoid, such as technical jargon?

    - A. RAG
    - B. Negative prompting
    - C. Distillation
    - D. Zero-shot

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Negative prompts state what to avoid.
    </details>

39. Which prompting technique gives no examples?

    - A. Fine-tuning
    - B. One-shot
    - C. Few-shot
    - D. Zero-shot

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Zero-shot uses no examples.
    </details>

40. Providing exactly one example in a prompt is called:

    - A. One-shot (single-shot)
    - B. Zero-shot
    - C. Continued pre-training
    - D. Chain-of-thought

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: One example is one-shot.
    </details>

41. Which TWO inference parameters control output diversity? (Select TWO.)

    - A. Top-p
    - B. Stop sequences
    - C. Temperature
    - D. Maximum output length

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A, C

    Explanation: Temperature and top-p affect diversity.
    </details>

42. A company has a large unlabelled corpus of legal documents and wants the model to learn legal language. Which customisation fits best?

    - A. Zero-shot prompting
    - B. Instruction fine-tuning with a few labelled examples
    - C. Retrieval Augmented Generation
    - D. Continued pre-training

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Continued pre-training uses unlabelled domain data.
    </details>

43. Which approach creates a smaller, faster model that mimics a larger one?

    - A. RAG
    - B. Distillation
    - C. Quantization of a model
    - D. Continued pre-training

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Distillation trains a smaller model from a larger one.
    </details>

44. A developer wants the model to return a support reply as JSON with the fields "category" and "priority". Which prompt component tells the model the required output format?

    - A. The negative prompt
    - B. The output indicator
    - C. The stop sequence only
    - D. The training dataset

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: The output indicator describes the format the response should follow, such as a JSON structure. A negative prompt says what to avoid. ([Prompt engineering](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md))
    </details>

45. Which metric measures semantic similarity using embeddings?

    - A. BERTScore
    - B. ROUGE
    - C. MAPE
    - D. BLEU

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: BERTScore uses embeddings.
    </details>

46. Lower perplexity generally indicates:

    - A. Higher latency
    - B. Worse language modelling
    - C. More bias
    - D. Better language modelling

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Lower perplexity is better.
    </details>

47. Order these customisation approaches from least to most effort in typical cases.

    1. Fine-tuning  2. Prompt engineering  3. Continued pre-training  

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: 2 → 1 → 3

    Explanation: Prompting is least effort; continued pre-training needs large corpora.
    </details>

## Domain 4 · Guidelines for Responsible AI

48. Which AWS documents describe intended uses, limitations and responsible AI design of AWS AI services?

    - A. SageMaker Model Cards
    - B. AWS AI Service Cards
    - C. AWS Artifact reports
    - D. Amazon SageMaker Clarify reports

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: AI Service Cards document responsible AI details.
    </details>

49. Which Clarify output explains a single prediction?

    - A. Global explanation
    - B. Model Card
    - C. Local explanation
    - D. Partial dependence plot

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Local explanations explain one prediction.
    </details>

50. Which plot shows how changing a feature value affects model predictions?

    - A. Histogram of one feature
    - B. Precision-recall curve
    - C. ROC curve
    - D. Partial dependence plot

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Partial dependence plots.
    </details>

51. A company wants low-confidence predictions from its ML models to be routed to human reviewers before they are used. Which approach provides this human review?

    - A. Automatic retraining on every prediction
    - B. Human-in-the-loop review
    - C. Amazon SageMaker Clarify bias reports
    - D. Amazon SageMaker Model Cards

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Human-in-the-loop review routes low-confidence predictions to people before the predictions are used. Clarify detects bias and explains predictions, and Model Cards document a model. ([Hallucination detection and grounding](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#hallucination-detection-and-grounding))
    </details>

52. Which TWO help detect or monitor bias? (Select TWO.)

    - A. SageMaker Model Cards
    - B. SageMaker Model Monitor bias drift
    - C. SageMaker Clarify
    - D. SageMaker Ground Truth

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B, C

    Explanation: Clarify and bias drift monitoring.
    </details>

53. Which model type is generally easier to interpret directly?

    - A. Decision tree
    - B. Large ensemble
    - C. LLM
    - D. Deep neural network

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Trees are relatively interpretable.
    </details>

54. Match the term.

    1. Toxicity  2. Hallucination  3. Transparency  
    A. Fabricated but plausible output  B. Harmful or offensive output  C. Sharing information about how a system works and its limits  

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: 1-B, 2-A, 3-C

    Explanation: Definitions.
    </details>

55. When predictions are sent for human review based on model confidence, which predictions are typically routed to reviewers?

    - A. All predictions
    - B. Only predictions the model is confident about
    - C. Low-confidence predictions
    - D. A random sample of predictions

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Low-confidence predictions are the ones typically sent to human reviewers, because the model is least sure about them. Confident predictions can be used directly. ([Hallucination detection and grounding](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#hallucination-detection-and-grounding))
    </details>

56. Which term describes how easily a person can directly understand a model's decision process?

    - A. Robustness
    - B. Interpretability
    - C. Veracity
    - D. Inclusivity

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Interpretability. [Responsible AI](../section/ai-challenges-and-responsibilities/responsible-ai.md)
    </details>

## Domain 5 · Security, Compliance and Governance

57. A prompt from a user tries to make a chatbot ignore its safety instructions. What is this attack called?

    - A. Prompt injection
    - B. Data poisoning
    - C. Model inversion
    - D. Data drift

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Prompt injection manipulates model instructions.
    </details>

58. Which TWO are customer responsibilities under the shared responsibility model for managed AI services? (Select TWO.)

    - A. Physical security of data centres
    - B. Patching the infrastructure that hosts the managed service
    - C. Classifying and protecting customer data
    - D. Managing IAM access to data

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C, D

    Explanation: Customers manage access and their data.
    </details>

59. Which TWO help protect data used by AI systems? (Select TWO.)

    - A. Least-privilege IAM policies
    - B. Public S3 buckets for training data
    - C. Encryption at rest with KMS
    - D. Sharing long-term access keys in prompts

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A, C

    Explanation: Encryption and least privilege.
    </details>

60. Match the governance need to the tool.

    1. Download compliance reports  2. Record API activity  3. Track ML artifact lineage  
    A. AWS CloudTrail  B. SageMaker ML Lineage Tracking  C. AWS Artifact  

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: 1-C, 2-A, 3-B

    Explanation: Artifact, CloudTrail, lineage tracking.
    </details>

61. Which Bedrock feature records model inputs and outputs for monitoring?

    - A. Model evaluation jobs
    - B. Prompt Management
    - C. Model invocation logging
    - D. Watermark detection

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Invocation logging.
    </details>

62. Which prompt attack is also described as making the model ignore the prompt template?

    - A. Data poisoning
    - B. Model inversion
    - C. Prompt injection
    - D. Prompt leaking

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Prompt injection. [GenAI challenges](../section/ai-challenges-and-responsibilities/genai-challenges.md)
    </details>

63. Which service lets you download AWS compliance reports such as SOC or ISO?

    - A. AWS Artifact
    - B. AWS Audit Manager
    - C. AWS Config
    - D. AWS Trusted Advisor

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Artifact reports. [Security, compliance and governance](../section/aws-security-services/security-compliance-and-governance.md)
    </details>

64. Which service scans EC2, container images and Lambda for software vulnerabilities?

    - A. Amazon Macie
    - B. Amazon Inspector
    - C. AWS Config
    - D. AWS CloudTrail

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Inspector.
    </details>

65. A resource was deleted and you need to find who did it. Which service do you check first?

    - A. AWS Config
    - B. Amazon CloudWatch metrics
    - C. AWS Trusted Advisor
    - D. AWS CloudTrail

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: CloudTrail.
    </details>

---

Back to the [practice test list](tests.md) · [README](../README.md)

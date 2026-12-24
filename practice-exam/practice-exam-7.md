# Practice Test 7

50 original questions. Each question is followed directly by a collapsible **Answer** block with the correct answer and explanation. Multiple-response questions are marked **(Select TWO.)** or similar.

| Domain | Questions |
|---|---|
| Domain 1 · Fundamentals of AI and ML | 1–13 (13) |
| Domain 2 · Fundamentals of Generative AI | 14–20 (7) |
| Domain 3 · Applications of Foundation Models | 21–34 (14) |
| Domain 4 · Guidelines for Responsible AI | 35–42 (8) |
| Domain 5 · Security, Compliance and Governance | 43–50 (8) |

## Domain 1 · Fundamentals of AI and ML

1. A company needs to score 50 million archived records once a month. Results are not needed immediately. Which SageMaker AI inference option is most cost-effective?

    - A. A real-time endpoint that runs all month
    - B. A serverless endpoint kept warm
    - C. Batch transform
    - D. An asynchronous endpoint with always-on instances

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Batch transform scores large datasets offline without a persistent endpoint. Always-on real-time or asynchronous instances cost more for a monthly job; serverless suits intermittent online traffic. [Deployment and inference options](../section/sagemaker/aws-sagemaker.md#deployment-and-inference-options)
    </details>

2. A marketing analyst who does not write code wants to predict customer churn from spreadsheet data. Which AWS service lets the analyst do this with the least effort?

    - A. Amazon SageMaker Canvas
    - B. Amazon EC2 with a custom training script
    - C. Amazon SageMaker Studio notebooks with a custom script
    - D. Amazon SageMaker Autopilot through the SDK

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: SageMaker Canvas is a no-code ML tool. B and C need code, and Autopilot through the SDK also needs code. [Tools suite](../section/sagemaker/aws-sagemaker.md#tools-suite)
    </details>

3. A utility company wants to detect unusual readings from smart meters, but it has no labelled examples of anomalies. Which approach fits best?

    - A. Supervised classification
    - B. Unsupervised anomaly detection
    - C. Instruction fine-tuning
    - D. Regression

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Without labels, anomaly detection finds unusual records in an unsupervised way. A and D need labels; C adapts language models. [AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md#learning-types)
    </details>

4. What distinguishes agentic AI from a typical generative AI assistant?

    - A. It generates text or images from a prompt but does not act on its own
    - B. It only answers questions from a fixed knowledge base
    - C. It requires labelled data for every task it performs
    - D. It plans and carries out multi-step actions using tools and memory to reach a goal

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Agentic AI plans and carries out multi-step actions with tools and memory to reach a goal, whereas a typical generative AI assistant mainly produces a response to a prompt. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#agentic-ai)
    </details>

5. Which inferencing types are named in task 1.1 of the exam guide? (Select TWO.)

    - A. Edge
    - B. Serverless
    - C. Interactive
    - D. Streaming
    - E. Asynchronous

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B, E

    Explanation: Task 1.1 of the exam guide names batch, real-time, asynchronous and serverless inferencing. Serverless and asynchronous are the two in this list; edge and streaming are not in that list. [AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md#inferencing-types)
    </details>

6. A company needs an exact result from fixed business rules and is comparing costs. Which conclusion is best?

    - A. Use an unsupervised clustering model
    - B. Always use a foundation model
    - C. AI/ML may not be appropriate when a specific outcome is needed instead of a prediction, or when a cost-benefit analysis does not justify it
    - D. Use reinforcement learning with rewards

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: When a task needs a fixed, exact outcome defined by rules, or when a cost-benefit analysis does not justify it, AI/ML may not be the right choice. [AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md#when-not-to-use-ml-anti-patterns)
    </details>

7. A bank must explain each credit decision to regulators and uses structured data. Which is most appropriate?

    - A. A traditional, interpretable ML model
    - B. A large generative model whose reasoning cannot be inspected
    - C. A deep neural network with millions of parameters
    - D. A gradient boosted ensemble with no explanation method

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: A traditional, interpretable model such as logistic regression or a decision tree lets the bank explain each decision. Large generative models and deep networks are harder to interpret. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#transparent-and-explainable-vs-not)
    </details>

8. Which service named in the exam guide for AI/ML pipeline stages helps business users analyse data and automate work through natural-language chat?

    - A. Amazon SageMaker Ground Truth
    - B. Amazon Quick
    - C. Kiro
    - D. AWS Transform

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Amazon Quick is the AI assistant for work that lets business users analyse data and automate tasks through natural-language chat, and it is named in the exam guide for AI/ML pipeline stages. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#aws-services-for-agentic-and-generative-ai-guide-12)
    </details>

9. Which is an example of a real-world agentic AI application?

    - A. A chatbot that answers a single question with one response
    - B. A dashboard that displays sales figures
    - C. A scheduled batch job that scores records overnight
    - D. An agent that checks an order, issues a refund through an API and emails the customer

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: An agent that checks an order, calls an API to issue a refund and emails the customer carries out several steps with tools, which is agentic behaviour. The other options are single-step or non-AI tasks. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#business-applications-of-ai-agents)
    </details>

10. Which statement about AI, ML and deep learning is correct?

    - A. Deep learning is a subset of ML, which is a subset of AI
    - B. AI is a subset of deep learning
    - C. ML and AI are unrelated
    - D. Deep learning does not use neural networks

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Deep learning is a subset of machine learning, and machine learning is a subset of AI. [AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md#key-terms)
    </details>

11. Which AWS service, formerly called Amazon SageMaker, is used to build, train and deploy ML models?

    - A. Amazon Bedrock
    - B. Amazon SageMaker AI
    - C. Amazon SageMaker JumpStart
    - D. Amazon Quick

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Amazon SageMaker was renamed Amazon SageMaker AI; it is the service for building, training and deploying ML models. JumpStart is a hub of pre-trained models inside it. [Amazon SageMaker](../section/sagemaker/aws-sagemaker.md#naming-and-pipeline-services)
    </details>

12. Which is a business metric rather than a model performance metric?

    - A. F1 score
    - B. Recall
    - C. Customer feedback
    - D. Precision

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Customer feedback is a business metric. F1, recall and precision measure model performance. [AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md#exam-guide-12-additions)
    </details>

13. Which model source lets a team start from an existing model trained by others?

    - A. A model trained from scratch on the team's own data
    - B. Open-source pre-trained models
    - C. Random initialisation of model weights
    - D. A rule-based system written by hand

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Open-source pre-trained models let a team start from a model that others have already trained and adapt it. [AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md#exam-guide-12-additions)
    </details>

## Domain 2 · Fundamentals of Generative AI

14. Which type of agent memory keeps information across sessions?

    - A. CPU cache
    - B. Short-term memory within the current session
    - C. The model's context window only
    - D. Long-term memory

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Long-term memory keeps information across sessions; short-term memory holds the current session only. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#core-agentic-concepts-named-in-the-exam-guide)
    </details>

15. Which AWS services are named in task 2.3 for developing generative AI applications? (Select TWO.)

    - A. Amazon Comprehend
    - B. Amazon Rekognition
    - C. Amazon Bedrock AgentCore
    - D. Strands Agents
    - E. Amazon Textract

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C, D

    Explanation: Task 2.3 lists services for developing generative AI applications, including Amazon Bedrock AgentCore and Strands Agents. Comprehend, Rekognition and Textract are pre-trained AI services for specific tasks. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#aws-services-for-agentic-and-generative-ai-guide-12)
    </details>

16. Which is an advantage of using AWS generative AI services?

    - A. A requirement to train models from scratch
    - B. The need to manage all underlying servers
    - C. Lower barrier to entry
    - D. A single pricing option for every workload

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: AWS generative AI services lower the barrier to entry because teams can use foundation models without training them or managing infrastructure. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#why-aws-for-generative-ai)
    </details>

17. Which benefits of AWS infrastructure for generative AI are named in the exam guide? (Select TWO.)

    - A. Unlimited free usage
    - B. Compliance
    - C. No shared responsibility for customers
    - D. Security
    - E. Guaranteed accuracy of every output

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B, D

    Explanation: The exam guide names security and compliance among the benefits of AWS infrastructure for generative AI applications. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#why-aws-for-generative-ai)
    </details>

18. Which business metric is named in task 2.2 for generative AI applications?

    - A. Customer lifetime value
    - B. BLEU
    - C. BERTScore
    - D. ROUGE

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Customer lifetime value is a business metric. BLEU, BERTScore and ROUGE measure the quality of generated text. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#why-aws-for-generative-ai)
    </details>

19. Which Amazon family of foundation models is accessed through Amazon Bedrock and includes models for understanding, image and video generation, and speech?

    - A. Amazon Titan Image Generator only
    - B. Amazon Nova
    - C. Amazon Q Developer
    - D. Kiro

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Amazon Nova is Amazon's family of foundation models, available through Amazon Bedrock, with models for understanding and for image, video and speech generation. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#aws-services-for-agentic-and-generative-ai-guide-12)
    </details>

20. Which cost trade-off applies to generative AI on AWS?

    - A. All options cost the same
    - B. Larger models are always cheaper
    - C. Longer outputs are always free
    - D. Provisioned throughput gives consistent capacity at a committed cost, while token-based on-demand pricing suits variable workloads

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Provisioned throughput gives consistent capacity at a committed cost, while token-based on-demand pricing suits variable workloads; this is a cost trade-off. [GenAI introduction](../section/gen-ai/genai-introduction.md#pricing-models-general-aws-knowledge)
    </details>

## Domain 3 · Applications of Foundation Models

21. A team evaluates a RAG application and wants to measure whether each answer is supported by the retrieved passages rather than invented. Which measure fits best?

    - A. Training loss
    - B. Token count
    - C. Faithfulness (groundedness)
    - D. Throughput

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Faithfulness measures whether answers are supported by retrieved sources. The others measure training, speed or size. [Evaluating RAG, agents and workflows](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#evaluating-rag-agents-and-workflows)
    </details>

22. Which measure best shows whether a deployed AI agent achieves its business goal of resolving support requests?

    - A. Size of the vector store
    - B. Task completion rate
    - C. Number of model parameters
    - D. Number of prompt versions

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Task completion rate shows whether the agent achieves its goal. The others measure size or versions. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#evaluating-rag-agents-and-workflows)
    </details>

23. A company deploys a foundation model application and later collects user ratings and corrections on responses to guide improvements. Which stage of the foundation model lifecycle is this?

    - A. Data selection
    - B. Pre-training
    - C. Model selection
    - D. Feedback

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Collecting user ratings after deployment is the feedback stage. The others happen before deployment. [GenAI introduction](../section/gen-ai/genai-introduction.md#core-concepts)
    </details>

24. A summarisation app receives user-submitted documents. Sometimes text inside a document is followed as if it were a new instruction. Which prompt engineering practice reduces this risk?

    - A. Mark where the document starts and ends with clear separators, such as XML-style tags
    - B. Remove the system prompt
    - C. Increase maximum output tokens
    - D. Increase temperature

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Delimiters separate user content from instructions. Temperature, removing the system prompt and output length do not separate content. [Prompt misuse](../section/ai-challenges-and-responsibilities/genai-challenges.md#prompt-misuse)
    </details>

25. Which FM selection criterion reduces latency and input token cost when the same long context is reused?

    - A. Larger batch size
    - B. Prompt caching
    - C. More output tokens
    - D. Higher temperature

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Prompt caching reuses a previously processed prompt prefix, which lowers latency and input token cost when the same long context is sent repeatedly. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#prompt-caching)
    </details>

26. Which approach is usually the cheapest to start with when adapting an FM to a task?

    - A. In-context learning with examples in the prompt
    - B. Pre-training from scratch
    - C. Continued pre-training
    - D. Fine-tuning on millions of examples

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: In-context learning with examples in the prompt needs no training, so it is usually the cheapest way to start adapting a model. Fine-tuning, continued pre-training and pre-training from scratch need training runs. [Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md#customisation-options-general-aws-knowledge)
    </details>

27. What is the main benefit of model distillation?

    - A. More training data
    - B. Larger context windows
    - C. A smaller model with similar quality for a task, at lower cost and latency
    - D. Higher temperature

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Distillation trains a smaller model to mimic a larger one, keeping similar quality for a task at lower cost and latency. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#model-distillation)
    </details>

28. Which feature supports prompt versioning and management in Amazon Bedrock?

    - A. Prompt Management
    - B. Knowledge Bases
    - C. Model evaluation
    - D. Guardrails

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Amazon Bedrock Prompt Management lets teams create, version, compare and share prompts. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#prompt-versioning-and-management)
    </details>

29. Which evaluation metric uses a language model to judge outputs?

    - A. RMSE
    - B. LLM-as-a-judge
    - C. MAE
    - D. AUC

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: LLM-as-a-judge uses a language model to score the outputs of another model. RMSE, MAE and AUC are metrics for traditional ML models. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#llm-as-a-judge)
    </details>

30. Which should be evaluated for a RAG application? (Select TWO.)

    - A. The latency of the embedding step only
    - B. Whether answers are grounded in the retrieved sources
    - C. Relevance of retrieved passages
    - D. The size of the foundation model only
    - E. The number of users of the application

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B, C

    Explanation: For a RAG application, check whether the retrieved passages are relevant and whether the answers are grounded in the retrieved sources. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#evaluating-rag-agents-and-workflows)
    </details>

31. Which metrics show whether an AI application meets business objectives? (Select TWO.)

    - A. GPU count
    - B. Number of parameters
    - C. Cost per interaction
    - D. Token vocabulary size
    - E. Task completion rate

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C, E

    Explanation: Cost per interaction and task completion rate measure whether an application meets business objectives. GPU count, parameter count and vocabulary size describe the model or infrastructure. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#evaluating-rag-agents-and-workflows)
    </details>

32. Which describes the role of an AI agent?

    - A. It only answers with text and never takes actions
    - B. It only stores and encrypts data
    - C. It plans steps and uses tools to complete tasks on behalf of a user
    - D. It only retrieves documents from a vector store

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: An AI agent plans steps and uses tools to complete tasks on behalf of a user. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#business-applications-of-ai-agents)
    </details>

33. Which AWS databases are named in the exam guide for storing embeddings? (Select TWO.)

    - A. Amazon RDS for PostgreSQL
    - B. Amazon Neptune
    - C. Amazon DynamoDB
    - D. Amazon Redshift
    - E. Amazon ElastiCache

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A, B

    Explanation: The exam guide names databases such as Amazon RDS for PostgreSQL (with pgvector) and Amazon Neptune for storing embeddings. DynamoDB, Redshift and ElastiCache are not named for this. [Vector stores and GenAI building blocks](../section/gen-ai/vector-stores-and-genai-building-blocks.md)
    </details>

34. A team wants to keep track of prompt changes and roll back to an earlier prompt. What should it use?

    - A. Amazon Bedrock model invocation logging
    - B. Amazon Bedrock Guardrails
    - C. Amazon S3 versioning on the prompt files
    - D. Prompt versions in Amazon Bedrock Prompt Management

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Prompt versions in Amazon Bedrock Prompt Management keep a history of prompt changes and let a team roll back. Invocation logging records inputs and outputs but does not manage prompt versions. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#prompt-versioning-and-management)
    </details>

## Domain 4 · Guidelines for Responsible AI

35. Which are legal risks of working with generative AI? (Select TWO.)

    - A. Lower inference latency
    - B. Reduced token costs
    - C. Intellectual property infringement claims
    - D. Faster model training
    - E. Loss of customer trust

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C, E

    Explanation: Intellectual property infringement claims and loss of customer trust are legal and business risks of generative AI listed in the exam guide. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#legal-risks-of-working-with-generative-ai)
    </details>

36. Which dataset characteristic means data comes from reviewed, trusted sources?

    - A. Random sampling only
    - B. Unlabelled noise
    - C. Duplicated records
    - D. Curated data sources

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Curated data sources are data sources that have been reviewed and selected for quality and trustworthiness. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#characteristics-of-datasets-for-responsible-ai)
    </details>

37. Which method checks whether labels used for training are correct and consistent?

    - A. Prompt caching
    - B. Hyperparameter tuning
    - C. Analysing label quality
    - D. Batch transform

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Analysing label quality checks whether training labels are correct and consistent. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#detecting-and-monitoring-bias-trustworthiness-and-truthfulness)
    </details>

38. Which method uses people to review data, labels or model outputs?

    - A. Automatic evaluation with ROUGE
    - B. Subgroup analysis by an algorithm only
    - C. Benchmark scoring with BLEU
    - D. Human audits

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Human audits use people to review data, labels or model outputs. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#detecting-and-monitoring-bias-trustworthiness-and-truthfulness)
    </details>

39. Which factors support identifying transparent and explainable models? (Select TWO.)

    - A. Hidden training data
    - B. Licensing information
    - C. No documentation
    - D. Open source models whose details can be inspected
    - E. Secret evaluation results

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B, D

    Explanation: Licensing information and open-source models whose details can be inspected support transparency. Hidden data, missing documentation and secret results reduce it. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#tools-and-factors-for-transparency)
    </details>

40. Which AWS tool documents model details such as intended use and limitations?

    - A. Amazon SageMaker Model Cards
    - B. AWS AI Service Cards
    - C. Amazon SageMaker Clarify
    - D. Amazon SageMaker Model Dashboard

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Amazon SageMaker Model Cards document a model's intended use, training details, evaluation results and limitations. AWS AI Service Cards describe AWS AI services rather than a customer's own model. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#tools-and-factors-for-transparency)
    </details>

41. Which human-centered design principle keeps users informed about AI involvement and reasons for outcomes?

    - A. Provisioned throughput
    - B. AI decision transparency
    - C. User-feedback mechanisms
    - D. Model distillation

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: AI decision transparency keeps users informed that AI is involved and why an outcome was produced. User-feedback mechanisms are a related but different principle. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#human-centered-design-for-explainable-ai)
    </details>

42. Which effect can biased training data have?

    - A. Lower storage cost only
    - B. Faster networking
    - C. Unfair or inaccurate outcomes for some demographic groups
    - D. Guaranteed fairness

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Biased training data can lead to unfair or inaccurate outcomes for some demographic groups. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#effects-of-bias-and-variance)
    </details>

## Domain 5 · Security, Compliance and Governance

43. Which practice documents where data originated and how it changed?

    - A. Data augmentation
    - B. Data lineage
    - C. Data retention
    - D. Prompt caching

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Data lineage documents where data came from and how it changed over time. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#source-citation-and-documenting-data-origins)
    </details>

44. Which techniques help detect hallucinations? (Select TWO.)

    - A. Increasing temperature
    - B. Disabling guardrails
    - C. Confidence scoring
    - D. Output validation
    - E. Removing sources

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C, D

    Explanation: Confidence scoring and output validation help detect hallucinations. Raising temperature, disabling guardrails and removing sources make them more likely. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#hallucination-detection-and-grounding)
    </details>

45. Which grounding technique gives a model trusted documents so answers rely on them?

    - A. Data augmentation
    - B. Prompt caching
    - C. RAG grounding
    - D. Model distillation

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: RAG grounding gives the model trusted documents so that answers rely on them. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#hallucination-detection-and-grounding)
    </details>

46. Which requirement helps investigate AI interactions after an incident?

    - A. Sharing credentials between services
    - B. Deleting logs after each session
    - C. Audit trails and logging of AI interactions
    - D. Disabling CloudTrail to reduce cost

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Audit trails and logging of AI interactions let teams investigate what happened after an incident. [Security, compliance and governance](../section/aws-security-services/security-compliance-and-governance.md#generative-ai-security-risks)
    </details>

47. In the Generative AI Security Scoping Matrix, which scope is a public third-party generative AI service used by employees?

    - A. Scope 1: Consumer app
    - B. Scope 3: Pre-trained models
    - C. Scope 4: Fine-tuned models
    - D. Scope 5: Self-trained models

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: A public third-party generative AI service used by employees is Scope 1: Consumer app, the scope with the least ownership. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#generative-ai-security-scoping-matrix)
    </details>

48. Which scope describes fine-tuning an existing foundation model with company data?

    - A. Scope 1
    - B. Scope 4: Fine-tuned models
    - C. Scope 5
    - D. Scope 2

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Fine-tuning an existing foundation model with company data is Scope 4: Fine-tuned models. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#generative-ai-security-scoping-matrix)
    </details>

49. As an organisation moves from Scope 1 to Scope 5, what happens to its security responsibility?

    - A. It moves entirely to the model provider
    - B. It stays zero
    - C. It disappears
    - D. It increases as ownership of the solution increases

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: As ownership of the solution increases from Scope 1 to Scope 5, the organisation's security responsibility increases. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#generative-ai-security-scoping-matrix)
    </details>

50. Which AWS service scans workloads for software vulnerabilities?

    - A. Amazon Macie
    - B. AWS Config
    - C. AWS CloudTrail
    - D. Amazon Inspector

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Amazon Inspector scans workloads such as EC2 instances, container images and Lambda functions for software vulnerabilities. [Security, compliance and governance](../section/aws-security-services/security-compliance-and-governance.md#security-services)
    </details>

---

Back to the [practice test list](tests.md) · [README](../README.md)

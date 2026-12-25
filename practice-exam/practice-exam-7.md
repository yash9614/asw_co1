# Practice Test 7

50 original questions. Each question is followed directly by a collapsible **Answer** block with the correct answer and explanation. Multiple-response questions are marked **(Select TWO.)** or similar.

| Domain | Questions |
|---|---|
| Domain 1 · Fundamentals of AI and ML | 1–10 (10) |
| Domain 2 · Fundamentals of Generative AI | 11–22 (12) |
| Domain 3 · Applications of Foundation Models | 23–36 (14) |
| Domain 4 · Guidelines for Responsible AI | 37–43 (7) |
| Domain 5 · Security, Compliance and Governance | 44–50 (7) |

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

5. A company needs an exact result from fixed business rules and is comparing costs. Which conclusion is best?

    - A. Use an unsupervised clustering model
    - B. Always use a foundation model
    - C. AI/ML may not be appropriate when a specific outcome is needed instead of a prediction, or when a cost-benefit analysis does not justify it
    - D. Use reinforcement learning with rewards

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: When a task needs a fixed, exact outcome defined by rules, or when a cost-benefit analysis does not justify it, AI/ML may not be the right choice. [AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md#when-not-to-use-ml-anti-patterns)
    </details>

6. A bank must explain each credit decision to regulators and uses structured data. Which is most appropriate?

    - A. A traditional, interpretable ML model
    - B. A large generative model whose reasoning cannot be inspected
    - C. A deep neural network with millions of parameters
    - D. A gradient boosted ensemble with no explanation method

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: A traditional, interpretable model such as logistic regression or a decision tree lets the bank explain each decision. Large generative models and deep networks are harder to interpret. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#transparent-and-explainable-vs-not)
    </details>

7. Which is an example of a real-world agentic AI application?

    - A. A chatbot that answers a single question with one response
    - B. A dashboard that displays sales figures
    - C. A scheduled batch job that scores records overnight
    - D. An agent that checks an order, issues a refund through an API and emails the customer

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: An agent that checks an order, calls an API to issue a refund and emails the customer carries out several steps with tools, which is agentic behaviour. The other options are single-step or non-AI tasks. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#business-applications-of-ai-agents)
    </details>

8. Which statement about AI, ML and deep learning is correct?

    - A. Deep learning is a subset of ML, which is a subset of AI
    - B. AI is a subset of deep learning
    - C. ML and AI are unrelated
    - D. Deep learning does not use neural networks

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Deep learning is a subset of machine learning, and machine learning is a subset of AI. [AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md#key-terms)
    </details>

9. Which AWS service, formerly called Amazon SageMaker, is used to build, train and deploy ML models?

    - A. Amazon Bedrock
    - B. Amazon SageMaker AI
    - C. Amazon SageMaker JumpStart
    - D. Amazon Quick

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Amazon SageMaker was renamed Amazon SageMaker AI; it is the service for building, training and deploying ML models. JumpStart is a hub of pre-trained models inside it. [Amazon SageMaker](../section/sagemaker/aws-sagemaker.md#naming-and-pipeline-services)
    </details>

10. Which is a business metric rather than a model performance metric?

    - A. F1 score
    - B. Recall
    - C. Customer feedback
    - D. Precision

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Customer feedback is a business metric. F1, recall and precision measure model performance. [AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md#exam-guide-12-additions)
    </details>

## Domain 2 · Fundamentals of Generative AI

11. Which TWO statements describe generative AI? (Select TWO.)

    - A. It creates new content, such as text, images, audio or code
    - B. It can only classify records into existing categories
    - C. It is built on foundation models trained on large amounts of data
    - D. It requires labelled examples for every output it produces
    - E. It always returns a single numeric prediction

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A, C

    Explanation: Generative AI creates new content and is built on foundation models trained on large amounts of broad data. It is not limited to classification or numeric prediction, and it does not need labelled examples for every output. ([GenAI introduction](../section/gen-ai/genai-introduction.md))
    </details>

12. In a generative adversarial network (GAN), which network tries to tell generated samples apart from real samples?

    - A. The encoder
    - B. The discriminator
    - C. The generator
    - D. The tokenizer

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: A GAN has a generator that creates samples and a discriminator that tries to tell generated samples from real ones. ([GenAI introduction](../section/gen-ai/genai-introduction.md))
    </details>

13. A company wants to build a generative AI application on Amazon Bedrock and pay only for the tokens it uses, with no commitment. Which pricing model fits?

    - A. Provisioned throughput with a long commitment
    - B. On-demand pricing
    - C. Reserved instances for Amazon EC2
    - D. A fixed monthly licence for every model

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: On-demand pricing charges for the input and output tokens used, with no commitment, and suits variable workloads. Provisioned throughput is a commitment for guaranteed capacity. ([Token-based pricing](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#token-based-pricing))
    </details>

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

21. A team compares a large language model with a small language model for an application that runs on mobile devices. Which statement is correct?

    - A. Small language models usually need less compute and memory, which suits devices with limited resources
    - B. Small language models always outperform large models on complex reasoning
    - C. Small language models can only run in large data centres
    - D. Model size has no effect on compute needs

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Small language models need less compute and memory, so they can run on mobile and edge devices, although they may be less capable on complex tasks. ([GenAI introduction](../section/gen-ai/genai-introduction.md))
    </details>

22. A media team wants to turn written scene descriptions into short video clips. Which type of generative AI model does this?

    - A. A text-to-video generation model
    - B. A clustering model
    - C. A regression model
    - D. A speech-to-text model

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: A text-to-video generation model creates video from a text description. Clustering, regression and speech-to-text do not generate video. ([GenAI introduction](../section/gen-ai/genai-introduction.md))
    </details>

## Domain 3 · Applications of Foundation Models

23. A team evaluates a RAG application and wants to measure whether each answer is supported by the retrieved passages rather than invented. Which measure fits best?

    - A. Training loss
    - B. Token count
    - C. Faithfulness (groundedness)
    - D. Throughput

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Faithfulness measures whether answers are supported by retrieved sources. The others measure training, speed or size. [Evaluating RAG, agents and workflows](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#evaluating-rag-agents-and-workflows)
    </details>

24. Which measure best shows whether a deployed AI agent achieves its business goal of resolving support requests?

    - A. Size of the vector store
    - B. Task completion rate
    - C. Number of model parameters
    - D. Number of prompt versions

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Task completion rate shows whether the agent achieves its goal. The others measure size or versions. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#evaluating-rag-agents-and-workflows)
    </details>

25. A company deploys a foundation model application and later collects user ratings and corrections on responses to guide improvements. Which stage of the foundation model lifecycle is this?

    - A. Data selection
    - B. Pre-training
    - C. Model selection
    - D. Feedback

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Collecting user ratings after deployment is the feedback stage. The others happen before deployment. [GenAI introduction](../section/gen-ai/genai-introduction.md#core-concepts)
    </details>

26. A summarisation app receives user-submitted documents. Sometimes text inside a document is followed as if it were a new instruction. Which prompt engineering practice reduces this risk?

    - A. Mark where the document starts and ends with clear separators, such as XML-style tags
    - B. Remove the system prompt
    - C. Increase maximum output tokens
    - D. Increase temperature

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Delimiters separate user content from instructions. Temperature, removing the system prompt and output length do not separate content. [Prompt misuse](../section/ai-challenges-and-responsibilities/genai-challenges.md#prompt-misuse)
    </details>

27. Which FM selection criterion reduces latency and input token cost when the same long context is reused?

    - A. Larger batch size
    - B. Prompt caching
    - C. More output tokens
    - D. Higher temperature

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Prompt caching reuses a previously processed prompt prefix, which lowers latency and input token cost when the same long context is sent repeatedly. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#prompt-caching)
    </details>

28. Which approach is usually the cheapest to start with when adapting an FM to a task?

    - A. In-context learning with examples in the prompt
    - B. Pre-training from scratch
    - C. Continued pre-training
    - D. Fine-tuning on millions of examples

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: In-context learning with examples in the prompt needs no training, so it is usually the cheapest way to start adapting a model. Fine-tuning, continued pre-training and pre-training from scratch need training runs. [Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md#customisation-options-general-aws-knowledge)
    </details>

29. What is the main benefit of model distillation?

    - A. More training data
    - B. Larger context windows
    - C. A smaller model with similar quality for a task, at lower cost and latency
    - D. Higher temperature

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Distillation trains a smaller model to mimic a larger one, keeping similar quality for a task at lower cost and latency. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#model-distillation)
    </details>

30. Which feature supports prompt versioning and management in Amazon Bedrock?

    - A. Prompt Management
    - B. Knowledge Bases
    - C. Model evaluation
    - D. Guardrails

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Amazon Bedrock Prompt Management lets teams create, version, compare and share prompts. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#prompt-versioning-and-management)
    </details>

31. Which evaluation metric uses a language model to judge outputs?

    - A. RMSE
    - B. LLM-as-a-judge
    - C. MAE
    - D. AUC

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: LLM-as-a-judge uses a language model to score the outputs of another model. RMSE, MAE and AUC are metrics for traditional ML models. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#llm-as-a-judge)
    </details>

32. Which should be evaluated for a RAG application? (Select TWO.)

    - A. The latency of the embedding step only
    - B. Whether answers are grounded in the retrieved sources
    - C. Relevance of retrieved passages
    - D. The size of the foundation model only
    - E. The number of users of the application

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B, C

    Explanation: For a RAG application, check whether the retrieved passages are relevant and whether the answers are grounded in the retrieved sources. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#evaluating-rag-agents-and-workflows)
    </details>

33. Which metrics show whether an AI application meets business objectives? (Select TWO.)

    - A. GPU count
    - B. Number of parameters
    - C. Cost per interaction
    - D. Token vocabulary size
    - E. Task completion rate

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C, E

    Explanation: Cost per interaction and task completion rate measure whether an application meets business objectives. GPU count, parameter count and vocabulary size describe the model or infrastructure. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#evaluating-rag-agents-and-workflows)
    </details>

34. Which describes the role of an AI agent?

    - A. It only answers with text and never takes actions
    - B. It only stores and encrypts data
    - C. It plans steps and uses tools to complete tasks on behalf of a user
    - D. It only retrieves documents from a vector store

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: An AI agent plans steps and uses tools to complete tasks on behalf of a user. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#business-applications-of-ai-agents)
    </details>

35. Which AWS databases are named in the exam guide for storing embeddings? (Select TWO.)

    - A. Amazon RDS for PostgreSQL
    - B. Amazon Neptune
    - C. Amazon DynamoDB
    - D. Amazon Redshift
    - E. Amazon ElastiCache

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A, B

    Explanation: The exam guide names databases such as Amazon RDS for PostgreSQL (with pgvector) and Amazon Neptune for storing embeddings. DynamoDB, Redshift and ElastiCache are not named for this. [Vector stores and GenAI building blocks](../section/gen-ai/vector-stores-and-genai-building-blocks.md)
    </details>

36. A team wants to keep track of prompt changes and roll back to an earlier prompt. What should it use?

    - A. Amazon Bedrock model invocation logging
    - B. Amazon Bedrock Guardrails
    - C. Amazon S3 versioning on the prompt files
    - D. Prompt versions in Amazon Bedrock Prompt Management

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Prompt versions in Amazon Bedrock Prompt Management keep a history of prompt changes and let a team roll back. Invocation logging records inputs and outputs but does not manage prompt versions. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#prompt-versioning-and-management)
    </details>

## Domain 4 · Guidelines for Responsible AI

37. Which are legal risks of working with generative AI? (Select TWO.)

    - A. Lower inference latency
    - B. Reduced token costs
    - C. Intellectual property infringement claims
    - D. Faster model training
    - E. Loss of customer trust

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C, E

    Explanation: Intellectual property infringement claims and loss of customer trust are legal and business risks of generative AI listed in the exam guide. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#legal-risks-of-working-with-generative-ai)
    </details>

38. Which dataset characteristic means data comes from reviewed, trusted sources?

    - A. Random sampling only
    - B. Unlabelled noise
    - C. Duplicated records
    - D. Curated data sources

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Curated data sources are data sources that have been reviewed and selected for quality and trustworthiness. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#characteristics-of-datasets-for-responsible-ai)
    </details>

39. Which method checks whether labels used for training are correct and consistent?

    - A. Prompt caching
    - B. Hyperparameter tuning
    - C. Analysing label quality
    - D. Batch transform

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Analysing label quality checks whether training labels are correct and consistent. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#detecting-and-monitoring-bias-trustworthiness-and-truthfulness)
    </details>

40. Which method uses people to review data, labels or model outputs?

    - A. Automatic evaluation with ROUGE
    - B. Subgroup analysis by an algorithm only
    - C. Benchmark scoring with BLEU
    - D. Human audits

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Human audits use people to review data, labels or model outputs. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#detecting-and-monitoring-bias-trustworthiness-and-truthfulness)
    </details>

41. Which factors support identifying transparent and explainable models? (Select TWO.)

    - A. Hidden training data
    - B. Licensing information
    - C. No documentation
    - D. Open source models whose details can be inspected
    - E. Secret evaluation results

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B, D

    Explanation: Licensing information and open-source models whose details can be inspected support transparency. Hidden data, missing documentation and secret results reduce it. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#tools-and-factors-for-transparency)
    </details>

42. Which AWS tool documents model details such as intended use and limitations?

    - A. Amazon SageMaker Model Cards
    - B. AWS AI Service Cards
    - C. Amazon SageMaker Clarify
    - D. Amazon SageMaker Model Dashboard

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Amazon SageMaker Model Cards document a model's intended use, training details, evaluation results and limitations. AWS AI Service Cards describe AWS AI services rather than a customer's own model. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#tools-and-factors-for-transparency)
    </details>

43. Which human-centered design principle keeps users informed about AI involvement and reasons for outcomes?

    - A. Provisioned throughput
    - B. AI decision transparency
    - C. User-feedback mechanisms
    - D. Model distillation

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: AI decision transparency keeps users informed that AI is involved and why an outcome was produced. User-feedback mechanisms are a related but different principle. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#human-centered-design-for-explainable-ai)
    </details>

## Domain 5 · Security, Compliance and Governance

44. Which practice documents where data originated and how it changed?

    - A. Data augmentation
    - B. Data lineage
    - C. Data retention
    - D. Prompt caching

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Data lineage documents where data came from and how it changed over time. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#source-citation-and-documenting-data-origins)
    </details>

45. Which techniques help detect hallucinations? (Select TWO.)

    - A. Increasing temperature
    - B. Disabling guardrails
    - C. Confidence scoring
    - D. Output validation
    - E. Removing sources

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C, D

    Explanation: Confidence scoring and output validation help detect hallucinations. Raising temperature, disabling guardrails and removing sources make them more likely. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#hallucination-detection-and-grounding)
    </details>

46. Which grounding technique gives a model trusted documents so answers rely on them?

    - A. Data augmentation
    - B. Prompt caching
    - C. RAG grounding
    - D. Model distillation

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: RAG grounding gives the model trusted documents so that answers rely on them. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#hallucination-detection-and-grounding)
    </details>

47. Which requirement helps investigate AI interactions after an incident?

    - A. Sharing credentials between services
    - B. Deleting logs after each session
    - C. Audit trails and logging of AI interactions
    - D. Disabling CloudTrail to reduce cost

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Audit trails and logging of AI interactions let teams investigate what happened after an incident. [Security, compliance and governance](../section/aws-security-services/security-compliance-and-governance.md#generative-ai-security-risks)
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

## Extra questions: topics added from the kananinirav comparison

These five questions are extra revision on topics added to the notes after the comparison with the kananinirav study notes. They sit outside the 50-question domain mix above.

51. A media company wants a model that tags each film with every genre that applies, such as action and comedy together. Which type of task is this?

    - A. Binary classification
    - B. Regression
    - C. Multi-label classification
    - D. Clustering

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Multi-label classification lets one item carry several labels at once. Multiclass classification would assign exactly one genre, binary classification has only two classes, and clustering groups items without known labels. [Classification types](../section/ai-and-ml/ai-and-ml-introduction.md#classification-types)
    </details>

52. In a neural network, which layers sit between the input and the output and learn increasingly abstract features?

    - A. Output layers
    - B. Hidden layers
    - C. Embedding stores
    - D. Validation layers

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Hidden layers transform the input and extract features. A network with several hidden layers is called deep. The input layer receives the features, and the output layer produces the prediction. [Neural networks: layers and neurons](../section/ai-and-ml/ai-and-ml-introduction.md#neural-networks-layers-and-neurons)
    </details>

53. A team has labels for only a few hundred medical images but has many thousands of unlabelled images. It trains a model on the labelled images, uses that model to label the rest, and retrains on all of them. What is this approach called?

    - A. Reinforcement learning
    - B. Unsupervised clustering
    - C. Supervised learning on a fully labelled dataset
    - D. Semi-supervised learning with pseudo-labeling

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Semi-supervised learning combines a small labelled set with a large unlabelled set. Labels that the model generates for the unlabelled examples are pseudo-labels. [Semi-supervised learning and pseudo-labeling](../section/ai-and-ml/ai-and-ml-introduction.md#semi-supervised-learning-and-pseudo-labeling)
    </details>

54. A company must keep old model training logs for seven years for audits. The logs are almost never read, and a retrieval time of several hours is acceptable. Which Amazon S3 storage class is the lowest-cost fit?

    - A. S3 Glacier Deep Archive
    - B. S3 Standard
    - C. S3 Standard-IA
    - D. S3 Glacier Instant Retrieval

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: S3 Glacier Deep Archive is designed for long-term archives that are rarely accessed and can wait hours for retrieval, at the lowest storage cost. The other classes cost more and are meant for data that is accessed more often or needed sooner. [Amazon S3 storage classes](../section/cloud-computing/cloud-computing.md#amazon-s3-storage-classes)
    </details>

55. An application in a private subnet must call Amazon Bedrock without sending traffic over the public internet. What should the team use?

    - A. An internet gateway
    - B. A VPC endpoint powered by AWS PrivateLink
    - C. A NAT gateway
    - D. An Amazon S3 lifecycle rule

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: VPC endpoints with AWS PrivateLink reach AWS services over the AWS network. Internet gateways and NAT gateways route traffic toward the internet, and lifecycle rules manage S3 objects. [VPC connectivity](../section/cloud-computing/cloud-computing.md#vpc-connectivity)
    </details>

---

Back to the [practice test list](tests.md) · [README](../README.md)

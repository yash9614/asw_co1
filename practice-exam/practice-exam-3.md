# Practice Test 3

65 original questions. Each question is followed directly by a collapsible **Answer** block with the correct answer and explanation. Multiple-response questions are marked **(Select TWO.)** or similar.

| Domain | Questions |
|---|---|
| Domain 1 · Fundamentals of AI and ML | 1–13 (13) |
| Domain 2 · Fundamentals of Generative AI | 14–29 (16) |
| Domain 3 · Applications of Foundation Models | 30–47 (18) |
| Domain 4 · Guidelines for Responsible AI | 48–56 (9) |
| Domain 5 · Security, Compliance and Governance | 57–65 (9) |

## Domain 1 · Fundamentals of AI and ML

1. A team building its own large language model from private data wants to lower the environmental impact of training. Which Amazon EC2 instance family is built on AWS chips designed for efficient model training?

    - A. C series (compute optimised)
    - B. Trn series (AWS Trainium)
    - C. T series (burstable)
    - D. G series (graphics GPUs)

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Trn instances use AWS Trainium, which AWS designed for efficient deep learning training. C and T instances use CPUs, and G instances use GPUs aimed largely at graphics and lighter ML workloads. ([AWS managed AI services](../section/aws-managed-ai-services/aws-managed-ai-services.md#ai-hardware))
    </details>

2. A business analyst with no coding or ML experience wants to forecast holiday demand from internal sales data and external data. Which SageMaker capability lets the analyst build the forecast by selecting values in a visual interface?

    - A. Amazon SageMaker Ground Truth
    - B. SageMaker Model Monitor
    - C. Amazon SageMaker Canvas
    - D. Amazon SageMaker Neo

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: SageMaker Canvas is a no-code visual tool for building models and forecasts. Ground Truth labels data, Model Monitor watches deployed models, and Neo optimises trained models for hardware. ([Amazon SageMaker](../section/sagemaker/aws-sagemaker.md#tools-suite))
    </details>

3. During training, an engineer sees that validation accuracy is still short of the target, and the model is not overfitting. Which change is most likely to improve accuracy with little extra effort?

    - A. Increase the temperature
    - B. Reduce the size of the training dataset
    - C. Reduce the number of epochs
    - D. Train for more epochs so the model sees the data more times

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Training for more epochs lets the model learn more from the data, as long as it does not start overfitting. Fewer epochs or less data usually lowers accuracy, and temperature is a setting used when generating output, not during training. ([AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md#hyperparameters))
    </details>

4. A security team wants to spot IP addresses that behave unusually compared with normal traffic, without having labelled examples of attacks. Which approach fits?

    - A. Anomaly detection
    - B. Linear regression
    - C. Speech recognition
    - D. Named entity recognition

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Anomaly detection learns normal patterns and flags unusual ones, and can work without labelled attacks. Named entity recognition and speech recognition process text and audio, and linear regression predicts numeric values. ([AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md#learning-types))
    </details>

5. A company is deciding between supervised and unsupervised learning for a project. Which statement correctly distinguishes them?

    - A. Supervised learning can only be used for images
    - B. Supervised learning uses labelled training data, while unsupervised learning finds patterns in unlabelled data
    - C. Unsupervised learning always needs more labels than supervised learning
    - D. Unsupervised learning requires a reward signal

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Supervised learning trains on labelled examples; unsupervised learning finds structure such as clusters in unlabelled data. Unsupervised learning needs no labels, supervised learning works on many data types, and rewards belong to reinforcement learning. ([AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md#learning-types))
    </details>

6. A furniture maker wants to predict the selling price of used furniture from its age, material and condition, using past sales with known prices. Which type of ML problem is this?

    - A. Clustering
    - B. Anomaly detection
    - C. Regression
    - D. Reinforcement learning

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Predicting a continuous numeric value such as price from labelled history is regression. Clustering groups unlabelled data, anomaly detection finds unusual records, and reinforcement learning learns from rewards. ([AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md#learning-types))
    </details>

7. Which SageMaker built-in algorithm is designed for anomaly detection on tabular data?

    - A. DeepAR
    - B. Random Cut Forest
    - C. K-means
    - D. PCA

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Random Cut Forest detects anomalies. [Amazon SageMaker](../section/sagemaker/aws-sagemaker.md)
    </details>

8. Which SageMaker built-in algorithm forecasts time series?

    - A. Sequence-to-sequence
    - B. Linear Learner
    - C. BlazingText
    - D. DeepAR

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: DeepAR is for time-series forecasting.
    </details>

9. A model labels every pixel in an image as road, car or pedestrian. Which problem type is this?

    - A. Semantic segmentation
    - B. Object detection
    - C. Clustering
    - D. Image classification

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Pixel-level labelling is semantic segmentation.
    </details>

10. Which TWO are examples of unsupervised learning tasks? (Select TWO.)

    - A. Dimensionality reduction
    - B. Next-word generation with labels
    - C. Spam classification
    - D. Customer segmentation
    - E. House price prediction

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A, D

    Explanation: Segmentation (clustering) and dimensionality reduction use unlabeled data.
    </details>

11. Which TWO describe small language models (SLMs)? (Select TWO.)

    - A. Best suited to the most complex multi-step reasoning tasks
    - B. Usually more accurate than large language models on every task
    - C. Lower compute and memory needs
    - D. Suitable for mobile and edge devices

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C, D

    Explanation: SLMs are lightweight and suited to mobile/edge. [AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md)
    </details>

12. Put these ML workflow stages in order.

    1. Model deployment  2. Data collection  3. Model training and tuning  4. Data preparation  5. Monitoring  

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: 2 → 4 → 3 → 1 → 5

    Explanation: Collect, prepare, train/tune, deploy, monitor.
    </details>

13. A phone survey reports higher satisfaction than an online form for the same service. Which bias is most likely?

    - A. Selection bias
    - B. Confirmation bias
    - C. Measurement bias
    - D. Label bias

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Different collection methods causing different results is measurement bias.
    </details>

## Domain 2 · Fundamentals of Generative AI

14. A company wants to deploy a pre-trained foundation model quickly from a catalogue of models and host it on endpoints in its own AWS account, including inside its VPC. Which SageMaker capability fits best?

    - A. Amazon Personalize
    - B. PartyRock
    - C. Amazon SageMaker JumpStart
    - D. Amazon SageMaker Ground Truth

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: SageMaker JumpStart offers pre-trained and foundation models that can be deployed to SageMaker endpoints in your account. PartyRock is a no-code playground, Personalize gives recommendations, and Ground Truth labels data. ([Amazon SageMaker](../section/sagemaker/aws-sagemaker.md#tools-suite))
    </details>

15. A company must train a model on its private data and wants the training to have the least environmental impact. Which TWO practices support this goal? (Select TWO.)

    - A. Keep idle training instances running
    - B. Use energy-efficient training hardware such as AWS Trainium
    - C. Choose the smallest model that meets the quality requirement
    - D. Always train the largest possible model
    - E. Retrain from scratch for every experiment

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B, C

    Explanation: Efficient hardware and the smallest adequate model reduce energy use. Oversized models, idle instances and unnecessary retraining increase environmental impact. ([Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#responsible-model-selection-environmental-considerations-and-sustainability))
    </details>

16. A sustainability team asks which three pillars are commonly used to describe sustainability. Which answer is correct?

    - A. Social, economic and entrepreneurial
    - B. Technical, legal and environmental
    - C. Scientific, environmental and financial
    - D. Social, economic and environmental

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Sustainability is commonly described through social, economic and environmental pillars. The other combinations replace one of these pillars. ([Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#responsible-model-selection-environmental-considerations-and-sustainability))
    </details>

17. A company runs an application that uses few-shot prompting with many examples on Amazon Bedrock on-demand pricing. The application works well, and the company wants to lower its monthly cost. Which change helps?

    - A. Reduce the number of tokens in the prompt, for example by using fewer examples
    - B. Switch to Provisioned Throughput for a once-a-day workload
    - C. Add more examples to the prompt
    - D. Fine-tune the model

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: On-demand pricing depends on tokens, so a shorter prompt with fewer examples lowers cost if quality stays acceptable. Fine-tuning adds training and hosting cost, more examples add tokens, and Provisioned Throughput is meant for steady high-volume traffic. ([Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#token-based-pricing))
    </details>

18. A travel company wants a generative AI assistant that writes itineraries, answers questions in several languages and summarises reviews. Which TWO are capabilities of generative AI that support this? (Select TWO.)

    - A. Summarising long documents
    - B. Guaranteeing factually correct answers
    - C. Generating new text from a prompt
    - D. Running only on labelled tabular data
    - E. Finding patterns in unlabelled data only

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A, C

    Explanation: Generating text and summarising documents are generative AI capabilities. Generative AI cannot guarantee correctness, is not limited to finding patterns or to labelled tabular data. ([GenAI introduction](../section/gen-ai/genai-introduction.md#capabilities-and-limitations))
    </details>

19. A company wants employees to experiment with foundation models and build small generative AI apps without writing code. Which AWS offering fits?

    - A. Amazon SageMaker Studio
    - B. PartyRock
    - C. Amazon Bedrock Knowledge Bases
    - D. AWS Transform

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: PartyRock is a no-code playground for building generative AI apps. SageMaker Studio is a development environment for ML practitioners, Knowledge Bases provide managed RAG, and AWS Transform modernises workloads. ([Amazon Bedrock](../section/gen-ai/amazon-bedrock.md#partyrock))
    </details>

20. A software company wants its developers to build AI agents in Python with an open-source SDK, choosing their own models and tools, with the least vendor-specific setup. Which AWS offering fits best?

    - A. Amazon Bedrock Knowledge Bases
    - B. Amazon SageMaker Canvas
    - C. Amazon Q Business
    - D. Strands Agents

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Strands Agents is an open-source SDK for building agents and is listed under Developer Tools in the exam guide. Knowledge Bases provide managed RAG, Canvas is a no-code ML tool, and Amazon Q Business is an enterprise assistant. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#aws-services-for-agentic-and-generative-ai-guide-12)
    </details>

21. A logistics firm wants an agent that plans several steps, calls internal APIs and checks each result before continuing, and it wants to run the agent in production securely and at scale without managing servers. Which AWS service is designed for deploying and operating such agents?

    - A. Amazon SageMaker Model Monitor
    - B. Amazon Bedrock Guardrails
    - C. AWS Step Functions only
    - D. Amazon Bedrock AgentCore

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Amazon Bedrock AgentCore is an agentic platform for deploying and operating agents securely at scale with any framework and model. Guardrails filter content, Model Monitor watches deployed ML models, and Step Functions orchestrates workflows but is not an agent platform. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#amazon-bedrock-agentcore)
    </details>

22. An insurance company wants business staff to ask questions in natural language, create charts from company data, automate routine tasks and run research, all in one assistant for work. Which AWS service fits best?

    - A. Amazon Q Developer
    - B. Amazon Comprehend
    - C. Amazon Textract
    - D. Amazon Quick

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Amazon Quick is the AI assistant for work that answers questions, analyses data, builds apps and automates tasks. Amazon Q Developer targets software development, Textract extracts document text, and Comprehend analyses text. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#amazon-quick-and-amazon-q)
    </details>

23. A team building an agent wants one open, standard way for the agent to connect to many external tools and data sources, instead of writing a custom integration for each one. What should the team use?

    - A. Provisioned Throughput
    - B. Amazon S3 lifecycle rules
    - C. Model Context Protocol (MCP)
    - D. A prompt template

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: MCP is an open standard that connects AI models and agents to external tools and data sources through a common interface. Prompt templates structure prompts, Provisioned Throughput reserves capacity, and lifecycle rules manage S3 objects. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#core-agentic-concepts-named-in-the-exam-guide)
    </details>

24. A media company wants one family of foundation models built by Amazon, available through Amazon Bedrock, that can generate text, images and video and support speech. Which model family should it evaluate?

    - A. Amazon Rekognition
    - B. Amazon Titan Image Generator only
    - C. AWS Transform
    - D. Amazon Nova

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Amazon Nova is Amazon's family of foundation models, offered through Bedrock, covering understanding and image, video and speech generation. Titan Image Generator covers images only, Rekognition analyses images, and AWS Transform modernises workloads. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#amazon-nova)
    </details>

25. A developer carefully chooses which system instructions, retrieved documents, conversation history and tool results to put into each request, and in which order, so the model has the right information. What is this practice called?

    - A. Feature engineering
    - B. Hyperparameter tuning
    - C. Context engineering
    - D. Data labelling

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Context engineering is designing and managing all the information placed in the model's context. Feature engineering prepares ML inputs, hyperparameter tuning adjusts training settings, and labelling adds answers to data. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#context-engineering)
    </details>

26. A company compares two foundation models on Amazon Bedrock that are billed by tokens. One model has a much larger context window and costs more per token. Which statement best describes the cost trade-off?

    - A. Token-based pricing charges only for the number of users
    - B. Cost depends only on the AWS Region and not on tokens
    - C. The model with the larger context window is always cheaper because it needs fewer requests
    - D. Longer inputs and outputs increase cost under token-based pricing, so the team should match the model and context size to the task

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: With token-based pricing, cost grows with the number of input and output tokens, so model size, context length and output length are cost trade-offs. Region can affect price, but tokens drive usage cost. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#token-based-pricing)
    </details>

27. In a multi-agent system, one agent breaks a large request into subtasks, assigns each subtask to a specialised agent, and combines the results. What is the coordinating agent commonly called?

    - A. Embedding model
    - B. Supervisor (orchestrator) agent
    - C. Discriminator
    - D. Tokenizer

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: In a supervisor (orchestrator) and worker pattern, the supervisor agent splits work, delegates it to specialised agents and combines their results. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#core-agentic-concepts-named-in-the-exam-guide)
    </details>

28. What is an embedding?

    - A. A numeric vector representing meaning
    - B. A token
    - C. A guardrail policy
    - D. A model weight

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Embeddings are vectors representing meaning. [Vector stores and GenAI building blocks](../section/gen-ai/vector-stores-and-genai-building-blocks.md)
    </details>

29. What does the context window limit?

    - A. The maximum output length only
    - B. The number of parameters in the model
    - C. Tokens the model can consider in one request
    - D. The number of requests per second

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Context window is measured in tokens.
    </details>

## Domain 3 · Applications of Foundation Models

30. A company fine-tuned a Bedrock model on data that contained confidential customer details. It now worries that the model could repeat that data in its responses. What should the company do?

    - A. Encrypt the responses with AWS KMS
    - B. Turn on Amazon Macie for the responses
    - C. Mask the responses with dynamic data masking
    - D. Remove the fine-tuned model, strip the confidential details out of its training data, and run customisation once more

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: A customised model can echo what it was trained on, so the fix is to remove it, strip the sensitive details from the data and customise again. Masking or encrypting responses does not stop the model from generating the data, and Macie finds sensitive data in S3. ([Amazon Bedrock](../section/gen-ai/amazon-bedrock.md#fine-tuning-data-and-evaluation-points))
    </details>

31. A RAG application uses Amazon OpenSearch Service as its vector store. Which OpenSearch capability makes it suitable for finding the most similar document chunks?

    - A. Nearest neighbour (k-NN) vector search
    - B. Integration with S3 for snapshots
    - C. SQL support only
    - D. Geospatial queries

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: OpenSearch supports k-nearest neighbour vector search, which finds embeddings closest to the query embedding. Geospatial queries, snapshots and SQL do not perform vector similarity search. ([Vector stores and GenAI building blocks](../section/gen-ai/vector-stores-and-genai-building-blocks.md#vector-stores-on-aws))
    </details>

32. A publisher runs a RAG application over content that is updated daily and wants fast responses for users. Which TWO steps of the RAG pipeline can run offline as batch processing? (Select TWO.)

    - A. Creating embeddings for the published content
    - B. Generating the answer for the user
    - C. Creating embeddings for each user query
    - D. Building or updating the search index
    - E. Retrieving relevant content for a user query

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A, D

    Explanation: Content embeddings and the search index can be prepared ahead of time in batch, and refreshed when content changes. Query embeddings, retrieval and answer generation happen when the user asks a question. ([Amazon Bedrock](../section/gen-ai/amazon-bedrock.md#rag-details))
    </details>

33. A children's education app uses Amazon Bedrock to generate new stories. The company must keep hateful or racist content and topics unsuitable for minors out of the stories. Which feature fits?

    - A. Amazon Bedrock model evaluation
    - B. Amazon Bedrock Guardrails
    - C. Amazon Bedrock Prompt Management
    - D. Amazon Macie

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Guardrails filter harmful content and block denied topics in generative AI applications. Model evaluation scores outputs, Prompt Management manages prompts, and Macie finds sensitive data in S3. ([Amazon Bedrock](../section/gen-ai/amazon-bedrock.md#guardrails))
    </details>

34. A support chatbot on Amazon Bedrock was hit by a prompt template attack. Which measure helps reduce the risk of the model being manipulated into unwanted actions or revealing sensitive data?

    - A. Use a smaller model only
    - B. Reduce the number of input tokens
    - C. Use a hardened prompt template that tells the model to detect and refuse attack patterns
    - D. Raise the temperature

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: A well-designed prompt template or system prompt can instruct the model to recognise and refuse manipulative requests, ideally together with Guardrails. Temperature, token limits and model size do not prevent prompt attacks. ([GenAI challenges](../section/ai-challenges-and-responsibilities/genai-challenges.md#prompt-misuse))
    </details>

35. A retailer wants to generate personalised product descriptions with a foundation model, with the least operational effort and no training. Which technique fits?

    - A. Fine-tuning
    - B. Few-shot prompting with many examples
    - C. Continued pre-training
    - D. Zero-shot prompting

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Zero-shot prompting needs only a clear instruction, so it has the least effort. Few-shot needs examples, and fine-tuning and continued pre-training need training data and compute. ([Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md#prompt-engineering-32))
    </details>

36. An online retailer wants its support assistant on Amazon Bedrock to handle repetitive requests and carry out multi-step workflows by calling company APIs. Which Bedrock capability provides this?

    - A. Agents for Amazon Bedrock
    - B. Model evaluation jobs
    - C. Amazon Bedrock playgrounds
    - D. Batch inference

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Bedrock agents automate repetitive tasks and orchestrate multi-step workflows by calling APIs. Evaluation jobs compare models, batch inference processes offline jobs, and playgrounds test prompts. ([Amazon Bedrock](../section/gen-ai/amazon-bedrock.md#agents))
    </details>

37. A developer wants to reduce hallucinations in a support bot by giving the model relevant passages from company documents at query time. Which design pattern is this?

    - A. Prompt caching
    - B. Retrieval Augmented Generation (RAG)
    - C. Model distillation
    - D. Continued pre-training

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: RAG retrieves relevant passages and adds them to the prompt so answers are grounded in company data. Distillation makes smaller models, prompt caching reuses repeated context, and continued pre-training changes model weights. ([Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md#customisation-options-general-aws-knowledge))
    </details>

38. A team wants generated answers to be shorter and stop once the model writes a specific marker. Which inference setting controls this?

    - A. Temperature
    - B. Top-p
    - C. A stop sequence
    - D. Top-k

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: A stop sequence ends generation when the marker appears. Top-p, temperature and top-k control how varied the output is. ([GenAI introduction](../section/gen-ai/genai-introduction.md#inference-parameters))
    </details>

39. A bank wants an assistant on Amazon Bedrock that carries out requests such as "check my balance" and "block my card" by calling internal APIs, planning the steps itself. Which Bedrock capability provides this?

    - A. Amazon Bedrock batch inference
    - B. Amazon Bedrock playgrounds
    - C. Amazon Bedrock model evaluation
    - D. Agents for Amazon Bedrock

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Agents for Amazon Bedrock plan steps and call APIs to complete multi-step tasks. Model evaluation scores outputs, playgrounds are for experimenting, and batch inference processes large offline jobs. [Amazon Bedrock](../section/gen-ai/amazon-bedrock.md#exam-style-points-from-practice-sets)
    </details>

40. A support team sends the same long policy document at the start of thousands of requests each day to a model on Amazon Bedrock. Which feature can reuse the processed document across requests to reduce latency and input token cost?

    - A. Batch transform
    - B. Increasing temperature
    - C. Model distillation
    - D. Prompt caching

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Prompt caching reuses a previously processed prompt prefix, reducing latency and the cost of repeated input tokens. Temperature changes randomness, distillation creates a smaller model, and batch transform is a SageMaker inference option. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#prompt-caching)
    </details>

41. Several developers edit the prompts of a customer assistant. The team wants to keep a history of prompt changes, compare versions and roll back to an earlier prompt if quality drops. Which Amazon Bedrock feature fits?

    - A. Model invocation logging
    - B. Provisioned Throughput
    - C. Prompt Management with prompt versions
    - D. Guardrails word filters

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Amazon Bedrock Prompt Management lets teams create, version, compare and share prompts. Invocation logging records model inputs and outputs, word filters block terms, and Provisioned Throughput reserves capacity. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#prompt-versioning-and-management)
    </details>

42. A company wants a smaller, faster and cheaper model that keeps most of the quality of a large model on one specific task, with the least retraining of the large model. Which technique fits best?

    - A. Raising top-p
    - B. Continued pre-training of the large model
    - C. Model distillation
    - D. Pre-training a new model from scratch

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Distillation trains a smaller student model to mimic a larger teacher model, giving similar quality for a task at lower cost and latency. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#model-distillation)
    </details>

43. A legal team wants its assistant to answer from thousands of contracts that are updated every week, with citations to the source documents, and without retraining the model. Which approach meets these requirements with the least operational overhead?

    - A. Fine-tuning the model every week
    - B. Increasing the temperature
    - C. Continued pre-training every week
    - D. Retrieval Augmented Generation with Amazon Bedrock Knowledge Bases

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: RAG retrieves current documents at query time and can cite them, without changing model weights. Weekly fine-tuning or continued pre-training needs repeated training jobs, and temperature does not add knowledge. [Amazon Bedrock](../section/gen-ai/amazon-bedrock.md#knowledge-bases-rag)
    </details>

44. A retailer wants its model to reply consistently in the brand's tone and format. It has thousands of labelled examples of prompts and ideal responses. Which customisation approach fits best?

    - A. Continued pre-training on unlabelled text
    - B. Fine-tuning on prompt and completion pairs
    - C. Zero-shot prompting only
    - D. Retrieval Augmented Generation

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Fine-tuning on labelled prompt-completion pairs adapts the model's behaviour and style. Continued pre-training uses unlabelled domain text, and RAG adds external knowledge rather than changing style. [Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md#training-and-fine-tuning-terms-33-general-aws-knowledge)
    </details>

45. A pharmaceutical company has a very large collection of unlabelled research papers and wants its foundation model to learn the domain's vocabulary and style. Which customisation approach fits best?

    - A. Instruction fine-tuning with a few labelled pairs
    - B. Zero-shot prompting
    - C. Continued pre-training (domain adaptation)
    - D. Lowering the temperature

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Continued pre-training continues training a model on large amounts of unlabelled domain text. Instruction fine-tuning needs labelled prompt-response pairs. [Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md#training-and-fine-tuning-terms-33-general-aws-knowledge)
    </details>

46. A team gives a model three examples of customer emails and the ideal replies in the prompt, then asks it to reply to a new email. The model weights are not changed. What is this technique called?

    - A. Continued pre-training
    - B. Few-shot prompting (in-context learning)
    - C. Fine-tuning
    - D. Zero-shot prompting

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Giving a few examples in the prompt is few-shot prompting, a form of in-context learning, because the model learns the task from the prompt without changing its weights. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#in-context-learning)
    </details>

47. A travel company wants an image generation model to create pictures of beaches that never include text, logos or people. Which prompt technique helps most?

    - A. Chain-of-thought prompting
    - B. Raising the temperature
    - C. Increasing the maximum output length
    - D. A negative prompt that excludes text, logos and people

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: A negative prompt tells the model what not to include in the output. Chain-of-thought asks for step-by-step reasoning, and output length and temperature do not exclude content. [Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md#prompt-engineering-32)
    </details>

## Domain 4 · Guidelines for Responsible AI

48. A law firm builds an LLM to help prepare legal documents and wants to avoid harmful or unfair outcomes. Which TWO responsible AI practices should it use? (Select TWO.)

    - A. Adjust the temperature
    - B. Evaluate the model with fairness metrics
    - C. Avoid checking outputs
    - D. Increase max tokens
    - E. Augment or modify the training data to reduce bias

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B, E

    Explanation: Fairness metrics reveal unfair outcomes, and improving the training data can reduce bias. Temperature and max tokens change generation settings, and skipping output checks increases risk. ([Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#detecting-and-monitoring-bias-trustworthiness-and-truthfulness))
    </details>

49. A forecasting team writes a report explaining its models to stakeholders. Which item best helps stakeholders see how a single feature influences predictions while other features are held constant?

    - A. A partial dependence plot
    - B. A table of convergence values
    - C. A sample of the training data
    - D. The model training code

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: A partial dependence plot shows how one feature affects predictions while others are held constant. Code, data samples and convergence tables do not show feature effects. ([Responsible AI](../section/ai-challenges-and-responsibilities/responsible-ai.md#explainability-and-transparency))
    </details>

50. A company uses a generative AI image tool and is worried about harmful or offensive images. Which practice best supports responsible use?

    - A. Increase the temperature to maximum
    - B. Apply content filters and review outputs before publishing
    - C. Publish all outputs without review
    - D. Disable logging

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Content filters such as Guardrails and human review reduce the chance that harmful outputs reach users. Unreviewed publishing, high temperature and disabled logging increase risk. ([GenAI challenges](../section/ai-challenges-and-responsibilities/genai-challenges.md#toxicity))
    </details>

51. A bank wants customers to understand why an AI system declined their application and to be able to give feedback. Which responsible AI feature does this support?

    - A. Larger context windows
    - B. Higher throughput
    - C. Explainability and human-centered design
    - D. Lower storage cost

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Explaining decisions and collecting feedback are part of explainability and human-centered design. Throughput, storage cost and context windows are technical properties. ([Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#human-centered-design-for-explainable-ai))
    </details>

52. A company wants to document each training dataset: where the data came from, how it was collected and annotated, its intended use, and known limitations. Which type of documentation is designed for datasets rather than for a trained model?

    - A. A data card (dataset documentation)
    - B. A SageMaker Model Card
    - C. An AWS Artifact report
    - D. A CloudTrail log

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Data cards are structured summaries of datasets that describe sources, collection and annotation methods, intended use and factors that affect model performance. Model Cards document a trained model, Artifact provides compliance reports, and CloudTrail records API calls. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#data-cards-vs-model-cards)
    </details>

53. A team must choose between a very large foundation model and a smaller model that meets its quality requirements. Which choice best reflects responsible model selection with sustainability in mind?

    - A. Choose the smaller model if it meets the quality requirement
    - B. Ignore energy use and choose by price only
    - C. Retrain the model from scratch for every request
    - D. Always choose the largest available model

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Using the smallest model that meets the quality requirement reduces energy use and environmental impact, which supports sustainability. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#responsible-model-selection-environmental-considerations-and-sustainability)
    </details>

54. A media company wants to fine-tune an image generation model using a large collection of photographs that it downloaded from public websites. Which step should the company take first to reduce legal and intellectual property risk?

    - A. Fine-tune first and review the rights only if a complaint arrives
    - B. Confirm that it holds the rights or licences needed to use the photographs for training
    - C. Increase the output resolution so the generated images look more original
    - D. Remove the photographers' names from the file metadata

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Training on content without the rights to use it can lead to intellectual property infringement claims, so the company should confirm rights and licences before training. Removing names from metadata does not create permission to use the photographs. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#legal-and-copyright-risk-in-more-depth)
    </details>

55. A public-sector assistant must work well for users who use screen readers, speak different languages and have different levels of digital skill. Which feature of responsible AI does this describe?

    - A. Inclusivity
    - B. Latency
    - C. Elasticity
    - D. Throughput

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Inclusivity means a system should work well for people of different backgrounds, languages, abilities and needs. Throughput, elasticity and latency are performance properties. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#features-of-responsible-ai)
    </details>

56. Which TWO are dimensions of responsible AI? (Select TWO.)

    - A. Fairness
    - B. Throughput
    - C. Explainability
    - D. Elasticity

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A, C

    Explanation: Fairness and explainability are responsible AI dimensions.
    </details>

## Domain 5 · Security, Compliance and Governance

57. A media company runs workloads on Amazon EC2 and containers. It wants to find software vulnerabilities in EC2 instances and ECR container images and get remediation recommendations. Which AWS service fits?

    - A. Amazon Inspector
    - B. AWS CloudTrail
    - C. AWS Config
    - D. AWS Artifact

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Amazon Inspector scans EC2 instances, container images and Lambda for vulnerabilities and provides findings. CloudTrail logs API calls, Config tracks configurations, and Artifact provides compliance reports. ([Security, compliance and governance](../section/aws-security-services/security-compliance-and-governance.md#security-service-details))
    </details>

58. A financial firm wants an audit trail of every API call to Amazon Bedrock, including the time, the identity of the caller and the model accessed. Which AWS service provides this?

    - A. AWS Trusted Advisor
    - B. AWS CloudTrail
    - C. Amazon GuardDuty
    - D. AWS Audit Manager

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: AWS CloudTrail records API calls with details such as time, identity and requested resources. Audit Manager collects audit evidence, Trusted Advisor gives best-practice checks, and GuardDuty detects threats. ([Security, compliance and governance](../section/aws-security-services/security-compliance-and-governance.md#security-services))
    </details>

59. A company maps its generative AI projects with the AWS framework that ranks them by how much of the solution the company owns. Which of these options leaves the company with the greatest ownership of security responsibilities?

    - A. Fine-tuning an existing foundation model with business data
    - B. Using a third-party enterprise application with embedded generative AI features
    - C. Creating its own generative model entirely from the ground up, using data the company owns
    - D. Building an application on an existing third-party foundation model

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: The highest scope, where the organisation trains its own model from the ground up, gives it the most ownership and therefore the most security responsibility. Enterprise apps, pre-trained models and fine-tuned models are lower scopes. ([Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#generative-ai-security-scoping-matrix))
    </details>

60. A company wants to control which users and roles can invoke specific Amazon Bedrock models. Which AWS service should it use?

    - A. AWS CloudTrail
    - B. Amazon Macie
    - C. AWS Config
    - D. AWS Identity and Access Management (IAM)

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: IAM policies define who can call which Bedrock models and actions. CloudTrail records API calls, Macie finds sensitive data, and Config tracks resource configurations. ([Security, compliance and governance](../section/aws-security-services/security-compliance-and-governance.md#securing-ai-systems))
    </details>

61. A clinic keeps records that feed its prediction models in Amazon S3 buckets and must keep them protected both while stored and while moving across networks. Which TWO measures help? (Select TWO.)

    - A. Share access keys in application code
    - B. Make the bucket public for easier access
    - C. Turn off access logging
    - D. Use TLS for data in transit
    - E. Encrypt data at rest with AWS KMS

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D, E

    Explanation: KMS encryption protects data at rest and TLS protects data in transit. Public buckets, exposed keys and disabled logging weaken security. ([Security, compliance and governance](../section/aws-security-services/security-compliance-and-governance.md#securing-ai-systems))
    </details>

62. Which service discovers sensitive data such as PII in Amazon S3?

    - A. Amazon Comprehend PII detection
    - B. Amazon Inspector
    - C. AWS Config
    - D. Amazon Macie

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Macie finds sensitive data in S3. [Security, compliance and governance](../section/aws-security-services/security-compliance-and-governance.md)
    </details>

63. An audit team wants to automate the collection of evidence for compliance audits against frameworks such as SOC 2 and PCI DSS. Which service does this?

    - A. AWS Audit Manager
    - B. AWS Config
    - C. AWS Artifact
    - D. AWS CloudTrail

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Audit Manager collects audit evidence.
    </details>

64. Which service tracks resource configuration changes for compliance?

    - A. AWS CloudTrail
    - B. AWS Audit Manager
    - C. AWS Config
    - D. Amazon Inspector

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Config tracks configuration compliance.
    </details>

65. Which service lets you connect privately to AWS services without traversing the public internet?

    - A. AWS Direct Connect
    - B. AWS PrivateLink
    - C. An internet gateway
    - D. Amazon CloudFront

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: PrivateLink provides private connectivity.
    </details>

---

Back to the [practice test list](tests.md) · [README](../README.md)

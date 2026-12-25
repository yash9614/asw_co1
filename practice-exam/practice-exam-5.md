# Practice Test 5

65 original questions. Each question is followed directly by a collapsible **Answer** block with the correct answer and explanation. Multiple-response questions are marked **(Select TWO.)** or similar.

| Domain | Questions |
|---|---|
| Domain 1 · Fundamentals of AI and ML | 1–13 (13) |
| Domain 2 · Fundamentals of Generative AI | 14–29 (16) |
| Domain 3 · Applications of Foundation Models | 30–47 (18) |
| Domain 4 · Guidelines for Responsible AI | 48–56 (9) |
| Domain 5 · Security, Compliance and Governance | 57–65 (9) |

## Domain 1 · Fundamentals of AI and ML

1. Which service can detect protected health information (PHI) in clinical text?

    - A. Amazon Comprehend PII detection
    - B. Amazon Macie
    - C. Amazon Comprehend Medical
    - D. Amazon Textract

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Comprehend Medical detects PHI.
    </details>

2. Which Transcribe feature detects toxic content using tone, pitch and transcribed words?

    - A. Custom Labels
    - B. Speech marks
    - C. Channel identification
    - D. Toxicity detection

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Transcribe toxicity detection.
    </details>

3. What is the difference between a Transcribe custom vocabulary and a custom language model?

    - A. Custom language models only work for translation
    - B. Vocabulary is for images
    - C. Vocabulary adds specific words; custom language model adds domain context
    - D. They are identical

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Words vs context.
    </details>

4. Which Polly feature provides timing information for words to support lip-syncing?

    - A. Lexicons
    - B. Speech marks
    - C. Speaking styles
    - D. Neural voices

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Speech marks give timing.
    </details>

5. A company wants a managed way to retrieve relevant passages from its own documents and pass them to a foundation model, so a chatbot can answer questions from company content. Which Amazon Bedrock feature fits?

    - A. Amazon Bedrock Knowledge Bases
    - B. Amazon Bedrock model evaluation
    - C. Amazon Bedrock Guardrails
    - D. Amazon Bedrock batch inference

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Amazon Bedrock Knowledge Bases provide managed retrieval augmented generation: they index company documents and retrieve relevant passages for the model. Model evaluation scores outputs, Guardrails filter content, and batch inference runs offline jobs. ([Amazon Bedrock](../section/gen-ai/amazon-bedrock.md))
    </details>

6. A company needs people to review and label thousands of images before it trains a computer vision model. Which activity is this?

    - A. Model deployment
    - B. Data labelling
    - C. Hyperparameter tuning
    - D. Batch inference

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Having people assign labels to data is data labelling, a data preparation step in the ML lifecycle. Deployment, tuning and inference happen at other stages. ([ML development lifecycle](../section/ai-and-ml/ai-and-ml-introduction.md#ml-development-lifecycle))
    </details>

7. Match the item to its main purpose.

    1. AWS Trainium  2. AWS Inferentia  3. Data labelling  
    A. Low-cost, high-throughput inference  B. Training deep learning models  C. Adding correct answers to training data  

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: 1-B, 2-A, 3-C

    Explanation: Trainium is designed for training deep learning models, Inferentia for low-cost, high-throughput inference, and data labelling adds correct answers to training data for supervised learning.
    </details>

8. How is the AIF-C01 exam scored overall?

    - A. Pass/fail per question type
    - B. Must pass every domain separately
    - C. Negative marking for wrong answers
    - D. Compensatory scaled score; pass overall

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Compensatory scoring. [Cloud computing and exam format](../section/cloud-computing/cloud-computing.md)
    </details>

9. Which cloud characteristic means resources can scale up or down quickly?

    - A. Measured service
    - B. Broad network access
    - C. Rapid elasticity
    - D. Resource pooling

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Rapid elasticity.
    </details>

10. Match the cloud service model.

    1. IaaS  2. PaaS  3. SaaS  
    A. Use a finished application  B. Virtual servers such as EC2  C. Platform to deploy apps without managing servers  

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: 1-B, 2-C, 3-A

    Explanation: Service models.
    </details>

11. A logistics company wants to estimate delivery duration in minutes from distance, traffic level and time of day. Its records of past deliveries include how long each one actually took. Which approach fits this problem?

    - A. Supervised binary classification
    - B. Reinforcement learning
    - C. Unsupervised clustering
    - D. Supervised regression

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Predicting a number from labelled history is supervised regression. C has no labels; A predicts categories; B learns from rewards. [Learning types](../section/ai-and-ml/ai-and-ml-introduction.md#learning-types)
    </details>

12. A streaming service has millions of viewing records with no labels. It wants to discover groups of viewers with similar habits for marketing. Which technique should it use?

    - A. Linear regression
    - B. Binary classification
    - C. Clustering
    - D. Reinforcement learning

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Grouping unlabelled records by similarity is clustering. A and B need labels; D needs rewards. [AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md#learning-types)
    </details>

13. A robotics team trains a warehouse robot to pick items. The robot receives a positive score for successful picks and a negative score for dropping items, and it improves through trial and error. Which learning type is this?

    - A. Unsupervised learning
    - B. Reinforcement learning
    - C. Supervised learning
    - D. Semi-supervised learning

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Learning from rewards and penalties through trial and error is reinforcement learning. C needs labelled examples, A finds structure without rewards, D uses a few labels plus many unlabelled records. [AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md#learning-types)
    </details>

## Domain 2 · Fundamentals of Generative AI

14. A company wants to build a generative AI assistant on foundation models from several providers through one managed API, with no model hosting of its own. Which AWS service fits?

    - A. Amazon EC2
    - B. Amazon Bedrock
    - C. Amazon SageMaker JumpStart
    - D. Amazon Q Developer

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Bedrock gives managed API access to foundation models from Amazon and other providers. EC2 requires you to host models yourself, JumpStart deploys models to endpoints in your own account, and Q Developer is a coding assistant. [AWS generative AI services](../section/gen-ai/genai-introduction.md#aws-generative-ai-services)
    </details>

15. A travel company's chatbot gives confident answers about a visa rule that changed recently, but the answers reflect the old rule. What is the most likely reason?

    - A. The temperature is too low
    - B. The model is deployed in the wrong Region
    - C. The model's knowledge is limited to its training data cutoff
    - D. The output length is too short

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Models know information only up to their training cutoff; RAG can supply newer information. Temperature, Region and output length do not explain outdated facts. [LLM characteristics](../section/gen-ai/genai-introduction.md#llm-characteristics)
    </details>

16. Which of the following are known limitations or risks of generative AI? (Select TWO.)

    - A. Inability to generate text
    - B. Hallucinations
    - C. Non-deterministic outputs
    - D. No compute cost
    - E. Always producing identical outputs

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B, C

    Explanation: Hallucinations and non-determinism are known limitations. Generative AI does generate text, outputs vary, and compute costs money. [Capabilities and limitations](../section/gen-ai/genai-introduction.md#capabilities-and-limitations)
    </details>

17. An AI assistant completes multi-step goals on its own: it plans, calls APIs, checks results and continues until the goal is met. Which term describes this?

    - A. Batch inference
    - B. One-hot encoding
    - C. Dimensionality reduction
    - D. Agentic AI

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Agentic AI plans and acts over multiple steps with tools. The others are data preparation, inference or encoding concepts. [Agentic AI](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#agentic-ai)
    </details>

18. A company builds AI agents that must connect to several internal tools and databases. The team wants one open, standard interface instead of writing a custom integration for each tool. What should it use?

    - A. Model Context Protocol (MCP)
    - B. A separate custom API integration for each tool
    - C. Amazon Bedrock Guardrails
    - D. AWS Step Functions workflows written by hand

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: MCP is an open standard for connecting agents to tools and data. The others are storage, cost or encoding features. [Core agentic concepts](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#core-agentic-concepts-named-in-the-exam-guide)
    </details>

19. A company wants to run AI agents in production securely and at scale, using its preferred agent framework and foundation model, and without managing infrastructure. Which AWS service fits?

    - A. AWS Lambda functions orchestrated by hand
    - B. Amazon SageMaker AI endpoints
    - C. Amazon Bedrock AgentCore
    - D. Strands Agents running on self-managed servers

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: AgentCore deploys and operates agents at scale with any framework and model. The others are not agent hosting platforms. [AgentCore](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#amazon-bedrock-agentcore)
    </details>

20. A research workflow uses one coordinating agent that splits a request into subtasks and assigns each subtask to a specialised agent, then combines the results. Which multi-agent pattern is this?

    - A. Batch transform
    - B. Supervisor (orchestrator) and worker agents
    - C. Data labelling
    - D. A single zero-shot prompt

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: A coordinator delegating to specialised agents is the supervisor–worker pattern. The others are not multi-agent patterns. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#core-agentic-concepts-named-in-the-exam-guide)
    </details>

21. An agent remembers a user's preferences from earlier sessions and uses them in a new session. Which agent capability is this?

    - A. Tokenization
    - B. Prompt caching
    - C. Long-term memory
    - D. Stop sequences

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Long-term memory persists across sessions. Tokenization splits text; prompt caching reuses processed context; stop sequences end output. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#core-agentic-concepts-named-in-the-exam-guide)
    </details>

22. A software team wants an AI tool that writes draft code and unit tests from a natural-language description. Which generative AI use case is this?

    - A. Code generation
    - B. Clustering
    - C. Anomaly detection
    - D. Image classification

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Generating code from a natural-language description is a generative AI use case. Clustering, anomaly detection and image classification are traditional ML tasks. ([GenAI introduction](../section/gen-ai/genai-introduction.md))
    </details>

23. A bank runs hundreds of older Java applications and wants AI help to move them to a newer Java version while keeping manual work low. Which capability fits best?

    - A. AWS Transform for mainframe modernisation
    - B. Amazon Q Developer transformation capability
    - C. Amazon Q Business
    - D. Amazon Bedrock Knowledge Bases

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Amazon Q Developer's transformation capability upgrades code such as Java. AWS Transform focuses on modernising workloads such as mainframe, VMware and .NET, Q Business answers questions from enterprise content, and Knowledge Bases provide RAG. [Amazon Q Developer](../section/gen-ai/amazon-q.md#amazon-q-developer)
    </details>

24. A healthcare software company needs realistic but fictional patient records to test its applications, without exposing real patient data. Which generative AI use case meets this requirement?

    - A. Sentiment analysis
    - B. Speech recognition
    - C. Image classification
    - D. Synthetic data generation

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Synthetic data generation creates realistic fictional data. The others analyse existing data. [GenAI introduction](../section/gen-ai/genai-introduction.md#capabilities-and-limitations)
    </details>

25. A marketing team wants to create short promotional videos of holiday destinations from text descriptions. Which type of model should it use?

    - A. A clustering algorithm
    - B. A speech-to-text model
    - C. A text-to-video generation model
    - D. A regression model

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Text-to-video models generate video from descriptions. Regression, clustering and speech-to-text do not generate video. [Amazon Nova](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#amazon-nova)
    </details>

26. Which component of the transformer architecture lets the model weigh how important each word is relative to the other words in the input?

    - A. Self-attention
    - B. Min-max scaling
    - C. Batch normalisation
    - D. K-means

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Self-attention weighs relationships between words. The others are preprocessing, clustering or neural network normalisation techniques. [Transformers, diffusion models and GANs](../section/ai-and-ml/ai-and-ml-introduction.md#transformers-diffusion-models-and-gans)
    </details>

27. An application sends long prompts and receives long answers from a foundation model on Amazon Bedrock using on-demand pricing. Which change most directly reduces cost?

    - A. Increase top-p
    - B. Add more few-shot examples
    - C. Increase the temperature
    - D. Reduce the number of input and output tokens

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: With token-based pricing, fewer tokens lower cost. Temperature and top-p change randomness, not price; more examples add tokens. [Token-based pricing](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#token-based-pricing)
    </details>

28. Which of the following are advantages of building on AWS generative AI services such as Amazon Bedrock? (Select TWO.)

    - A. Teams can start without deep ML infrastructure expertise
    - B. A requirement to manage GPU clusters
    - C. Guaranteed factually correct outputs
    - D. Applications can be delivered sooner
    - E. A requirement to train every model from scratch

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A, D

    Explanation: Managed services let teams start without deep infrastructure expertise and deliver sooner. You do not manage GPUs or train from scratch, and no service guarantees correctness. [Why AWS for generative AI](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#why-aws-for-generative-ai)
    </details>

29. A company needs guaranteed, consistent capacity for a customer-facing generative AI application with steady high traffic. Which Amazon Bedrock pricing option fits best?

    - A. Free tier
    - B. Provisioned throughput
    - C. Spot pricing for Lambda
    - D. On-demand pricing only

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Provisioned throughput reserves capacity for steady high-volume workloads. On-demand suits variable traffic; the others do not apply. [Throughput and pricing](../section/gen-ai/amazon-bedrock.md#throughput-and-pricing)
    </details>

## Domain 3 · Applications of Foundation Models

30. Match the evaluation method to its description.

    1. Automatic evaluation  2. Human evaluation  3. Business metrics  
    A. Reviewers rate outputs  B. Metrics computed on benchmark or custom datasets  C. Measures such as user satisfaction or conversion  

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: 1-B, 2-A, 3-C

    Explanation: Evaluation methods.
    </details>

31. Which Bedrock feature lets you compare models using automatic or human evaluation?

    - A. Knowledge Bases
    - B. Guardrails
    - C. Model evaluation
    - D. Prompt Management

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Bedrock model evaluation supports automatic and human evaluation.
    </details>

32. Which is a benefit of prompt templates?

    - A. Automatic fine-tuning of the model
    - B. Lower inference cost per token
    - C. Guaranteed factual accuracy
    - D. Consistent prompts across tasks

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Templates give consistency.
    </details>

33. Which TWO help reduce hallucinations? (Select TWO.)

    - A. Removing retrieved context from the prompt
    - B. Grounding answers with RAG
    - C. Guardrails with grounding checks
    - D. Raising the temperature

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B, C

    Explanation: Grounding reduces hallucinations. [Responsible AI](../section/ai-challenges-and-responsibilities/responsible-ai.md)
    </details>

34. Which fine-tuning type uses unlabelled domain text?

    - A. Continued pre-training
    - B. Zero-shot prompting
    - C. Instruction-based fine-tuning
    - D. RAG

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Continued pre-training uses unlabelled data. [Amazon Bedrock](../section/gen-ai/amazon-bedrock.md)
    </details>

35. Instruction-based fine-tuning data consists of:

    - A. Prompt–completion pairs
    - B. Unlabelled domain text
    - C. Human rankings of responses
    - D. Retrieved documents added to the prompt

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Prompt–completion pairs.
    </details>

36. Fine-tuning is a form of:

    - A. Unsupervised learning
    - B. Reinforcement learning
    - C. Self-supervised pre-training from scratch
    - D. Transfer learning

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Fine-tuning is transfer learning.
    </details>

37. In Bedrock automatic model evaluation, what compares model answers with benchmark answers?

    - A. A human review workforce only
    - B. Metrics or a judge model
    - C. A human only
    - D. The embedding model used for retrieval

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Automatic evaluation uses metrics or a judge model.
    </details>

38. Match the prompting technique to the scenario.

    1. Zero-shot  2. Few-shot  3. Chain-of-thought  4. RAG  
    A. Need consistent output format  B. Need external or current information  C. Quick task relying on model knowledge  D. Complex multi-step reasoning  

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: 1-C, 2-A, 3-D, 4-B

    Explanation: Technique selection. [Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md)
    </details>

### Case study

*Scenario:* A healthcare company wants an internal assistant that answers staff questions using frequently updated clinical guidelines stored in Amazon S3. Answers must cite sources. The assistant must not reveal patient identifiers, and low-confidence or sensitive answers should be reviewed by clinicians. The company also needs records of who accessed the system.

39. Which approach best keeps answers current without retraining?

    - A. RAG with a Bedrock knowledge base
    - B. Raising temperature
    - C. Batch transform
    - D. Continued pre-training every day

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: RAG updates with documents and supports citations.
    </details>

40. Which TWO help prevent exposure of patient identifiers? (Select TWO.)

    - A. Amazon Comprehend Medical PHI detection
    - B. Removing logging
    - C. Guardrails sensitive information filters
    - D. Increasing top-k

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A, C

    Explanation: Guardrails filters and Comprehend Medical PHI detection.
    </details>

41. Which service records API activity for access auditing?

    - A. AWS Config
    - B. AWS CloudTrail
    - C. Amazon CloudWatch metrics
    - D. AWS Trusted Advisor

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: CloudTrail.
    </details>

42. In a RAG application, how does the system decide which stored passages are most relevant to a user question?

    - A. It picks passages at random
    - B. It compares the embedding of the question with the embeddings of the passages and returns the closest ones
    - C. It returns the longest passages
    - D. It returns the most recently uploaded passages

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Retrieval compares embeddings, which represent meaning, and returns the passages whose embeddings are closest to the question embedding. ([Vector stores](../section/gen-ai/vector-stores-and-genai-building-blocks.md))
    </details>

43. A retailer wants a support model to answer in its brand's tone and use its product names, without adding long examples to every prompt. Which customisation approach fits best?

    - A. Zero-shot prompting
    - B. Raising temperature
    - C. Fine-tuning
    - D. Prompt caching

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Fine-tuning teaches style and terminology in the model. Zero-shot prompting may not capture brand tone; temperature and caching do not teach style. [Customisation](../section/gen-ai/amazon-bedrock.md#customisation-fine-tuning-vs-continued-pre-training)
    </details>

44. A financial publisher wants its foundation model to keep up with new market vocabulary. It plans to keep training the model on large volumes of newly published, unlabelled articles. Which method is this?

    - A. Negative prompting
    - B. Instruction tuning
    - C. Zero-shot prompting
    - D. Continued pre-training

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Continued pre-training uses unlabelled domain text to adapt a model. Instruction tuning needs labelled pairs; the others are prompting techniques. [Amazon Bedrock](../section/gen-ai/amazon-bedrock.md#customisation-fine-tuning-vs-continued-pre-training)
    </details>

45. A foundation model gets multi-step maths problems wrong when asked only for the final answer, although it can do each calculation. Which prompting technique is most likely to help?

    - A. Chain-of-thought prompting
    - B. Shortening the prompt to one word
    - C. System prompts that set a persona
    - D. Increasing temperature

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Chain-of-thought asks the model to reason step by step. A persona system prompt does not add reasoning steps; higher temperature adds randomness; shorter prompts give less guidance. [Prompt engineering](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md#prompt-engineering-32)
    </details>

46. A developer needs a model to return output in an exact JSON structure. Zero-shot prompts sometimes return malformed JSON. What should the developer try first?

    - A. Switch to batch inference
    - B. Add few-shot examples that show the exact JSON format
    - C. Increase temperature
    - D. Remove the format instructions

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Few-shot examples show the exact format. Higher temperature makes output less predictable; removing instructions hurts; batch inference does not change format. [Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md#prompt-engineering-32)
    </details>

47. An image generation team wants images that never contain text or watermarks. Which prompt technique helps?

    - A. Increasing temperature
    - B. A negative prompt that excludes text and watermarks
    - C. Increasing maximum output length
    - D. Chain-of-thought prompting

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Negative prompts say what to avoid. The others do not exclude content. [Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md#prompt-engineering-32)
    </details>

## Domain 4 · Guidelines for Responsible AI

48. Which model type is generally highly interpretable?

    - A. Large ensemble
    - B. LLM
    - C. Deep neural network
    - D. Decision tree

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Decision trees.
    </details>

49. Which plot shows how one feature affects predictions while others are held constant?

    - A. ROC curve
    - B. Histogram
    - C. Partial dependence plot
    - D. Confusion matrix

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Partial dependence plot.
    </details>

50. A loan approval model approves applicants from one demographic group at a much higher rate than others with similar profiles. Which responsible AI concern does this raise?

    - A. Throughput
    - B. Latency
    - C. Fairness and bias
    - D. Elasticity

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Unequal outcomes for similar profiles across groups is a fairness and bias problem. The others are performance characteristics. [Bias and fairness](../section/ai-challenges-and-responsibilities/responsible-ai.md#bias-and-fairness)
    </details>

51. Which AWS service can detect bias in training data and models and explain predictions with feature attributions?

    - A. Amazon SageMaker Clarify
    - B. Amazon SageMaker Model Monitor
    - C. Amazon SageMaker Model Cards
    - D. Amazon SageMaker Ground Truth

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Clarify detects bias and explains predictions. The others are speech, transcription or cost services. [Responsible AI](../section/ai-challenges-and-responsibilities/responsible-ai.md#bias-and-fairness)
    </details>

52. A company must document each deployed model's intended use, training data sources, evaluation results and known limitations. Which AWS feature meets this requirement?

    - A. Amazon SageMaker Model Dashboard
    - B. AWS AI Service Cards
    - C. Amazon SageMaker Clarify
    - D. Amazon SageMaker Model Cards

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Model Cards document intended use, data, results and limitations. The others do not document models. [Transparency and explainability](../section/ai-challenges-and-responsibilities/responsible-ai.md#transparency-and-explainability)
    </details>

53. Before adopting Amazon Rekognition face matching, a company wants documentation on how the service is meant to be used, where it falls short, and how AWS designed it responsibly. Which AWS resource should it consult?

    - A. Amazon SageMaker Model Cards
    - B. AWS AI Service Cards
    - C. AWS Artifact reports
    - D. Amazon SageMaker Clarify documentation

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: AWS AI Service Cards describe intended uses, limitations and responsible AI design of AWS AI services. The others are pricing, monitoring or catalog tools. [AWS AI Service Cards](../section/ai-challenges-and-responsibilities/responsible-ai.md#aws-ai-service-cards)
    </details>

54. A wildlife group is building an image dataset to train a classifier. Which dataset characteristics best align with responsible AI principles?

    - A. Collected from a single region only
    - B. Unreviewed images scraped without checking rights
    - C. Varied content, collected from trustworthy sources, with each category fairly represented
    - D. As large as possible, regardless of source

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Diverse, reputable and balanced data supports responsible AI. Size alone, narrow sources and unreviewed scraping do not. [Characteristics of datasets](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#characteristics-of-datasets-for-responsible-ai)
    </details>

55. A startup plans to train a picture-generation model on a very large collection of images gathered from websites. What should it do before training?

    - A. Check that it is legally allowed to use the pictures, for example through licences
    - B. Reduce the number of training epochs
    - C. Train first and check rights later
    - D. Increase image resolution

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Confirming rights or licences avoids legal risk. Resolution and epochs are technical settings; checking later is too late. [Legal risks](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#legal-risks-of-working-with-generative-ai)
    </details>

56. An advertising agency uses an AI voice model to imitate a well-known presenter without the presenter's consent. Which responsible AI and legal issue does this raise?

    - A. Cold starts
    - B. Intellectual property and personality rights infringement
    - C. Underfitting
    - D. Data drift

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Cloning a person's voice without consent raises intellectual property and personality rights issues. The others are model or infrastructure issues. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#legal-risks-of-working-with-generative-ai)
    </details>

## Domain 5 · Security, Compliance and Governance

57. Which TWO are examples of prompt misuse risks? (Select TWO.)

    - A. Data poisoning
    - B. Prompt leaking
    - C. Training data leakage
    - D. Jailbreaking

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B, D

    Explanation: Jailbreaking and prompt leaking.
    </details>

58. Match the risk.

    1. Poisoning  2. Jailbreaking  3. Hallucination  
    A. Bypassing model safety constraints  B. Injecting malicious data into training data  C. Confident but false output  

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: 1-B, 2-A, 3-C

    Explanation: Risk definitions.
    </details>

59. Which data lineage element records licences and terms of use of datasets?

    - A. Data retention policy
    - B. Source citation
    - C. Feature attribution
    - D. Model evaluation report

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Source citation.
    </details>

60. A compliance team needs a record of every API call made to Amazon Bedrock, including who made the call and when. Which AWS service provides this?

    - A. AWS CloudTrail
    - B. AWS Trusted Advisor
    - C. Amazon CloudWatch metrics
    - D. AWS Artifact

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: CloudTrail records API calls. CloudWatch metrics track performance; Trusted Advisor gives recommendations; Artifact provides compliance reports. [Security service details](../section/aws-security-services/security-compliance-and-governance.md#security-service-details)
    </details>

61. A company needs to keep the inputs sent to and outputs returned by its Amazon Bedrock models for content review. Which feature fits?

    - A. AWS CloudTrail event history
    - B. Amazon Bedrock model evaluation
    - C. Amazon Bedrock Prompt Management
    - D. Model invocation logging to Amazon S3 or Amazon CloudWatch Logs

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Model invocation logging records prompts and responses. The others do not log model inputs and outputs. [Other features and monitoring](../section/gen-ai/amazon-bedrock.md#other-features-and-monitoring)
    </details>

62. A financial company must give auditors AWS compliance reports, for example SOC and ISO reports. Which AWS service should it use?

    - A. Amazon Macie
    - B. Amazon Inspector
    - C. AWS Artifact
    - D. AWS Config

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Artifact provides compliance reports. Inspector scans vulnerabilities; Macie finds sensitive data; Config tracks configuration. [Security, compliance and governance](../section/aws-security-services/security-compliance-and-governance.md#security-service-details)
    </details>

63. A security team wants ongoing checks that SageMaker AI notebook instances do not allow direct internet access, with alerts for any that do. Which AWS service fits?

    - A. AWS CloudTrail
    - B. AWS Config
    - C. AWS Trusted Advisor
    - D. Amazon Inspector

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Config evaluates resource configurations against rules over time. The others do not check configurations. [Security, compliance and governance](../section/aws-security-services/security-compliance-and-governance.md#security-service-details)
    </details>

64. A company stores training data in Amazon S3 and wants to find files that contain personal data such as passport numbers. Which AWS service should it use?

    - A. Amazon Macie
    - B. Amazon Comprehend PII detection
    - C. Amazon Inspector
    - D. AWS Config

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Macie discovers sensitive data in S3. The others are translation, speech or cost services. [Security, compliance and governance](../section/aws-security-services/security-compliance-and-governance.md#security-service-details)
    </details>

65. A company's security policy requires that it controls and rotates the encryption keys used for its Amazon Bedrock custom models and knowledge base data. What should it use?

    - A. AWS KMS customer managed keys
    - B. AWS Trusted Advisor
    - C. Amazon CloudWatch
    - D. AWS Artifact

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Customer managed KMS keys give control over key policies and rotation. The others do not manage encryption keys. [Securing AI systems](../section/aws-security-services/security-compliance-and-governance.md#securing-ai-systems)
    </details>

---

Back to the [practice test list](tests.md) · [README](../README.md)

# Practice Test 1

65 original questions. Each question is followed directly by a collapsible **Answer** block with the correct answer and explanation. Multiple-response questions are marked **(Select TWO.)** or similar.

| Domain | Questions |
|---|---|
| Domain 1 · Fundamentals of AI and ML | 1–13 (13) |
| Domain 2 · Fundamentals of Generative AI | 14–29 (16) |
| Domain 3 · Applications of Foundation Models | 30–47 (18) |
| Domain 4 · Guidelines for Responsible AI | 48–56 (9) |
| Domain 5 · Security, Compliance and Governance | 57–65 (9) |

## Domain 1 · Fundamentals of AI and ML

1. Which option correctly orders the terms from broadest to narrowest?

    - A. AI → deep learning → ML
    - B. ML → AI → deep learning
    - C. Deep learning → ML → AI
    - D. AI → ML → deep learning

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: AI contains ML, and ML contains deep learning. [AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md#key-terms)
    </details>

2. A retailer wants to group customers by purchasing behaviour without predefined labels. Which learning type fits?

    - A. Unsupervised clustering
    - B. Supervised classification
    - C. Reinforcement learning
    - D. Regression

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Grouping unlabeled data by similarity is clustering. Classification and regression need labels, and reinforcement learning learns from rewards. [AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md#learning-types)
    </details>

3. A model predicts house prices. Which metric measures the average absolute error?

    - A. F1
    - B. MAE
    - C. AUC
    - D. Accuracy

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: MAE is the average absolute error; accuracy, F1 and AUC are classification metrics. Accuracy, F1 and AUC are classification metrics. [AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md#evaluation-metrics)
    </details>

4. A model scores 99% on training data but 70% on new data. What is the most likely issue?

    - A. Data leakage in test set only
    - B. Underfitting
    - C. Overfitting
    - D. High bias

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Great training performance with poor generalisation is overfitting (high variance). Underfitting and high bias mean the model is too simple and performs poorly even on training data.
    </details>

5. Which dataset split is used to tune hyperparameters?

    - A. Production
    - B. Test
    - C. Training
    - D. Validation

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Validation data tunes hyperparameters; test data is for final evaluation. The training split fits the model parameters.
    </details>

6. A fraud team needs a prediction for each card transaction while the customer is still at the checkout, within milliseconds. Which inference type fits?

    - A. Real-time
    - B. Asynchronous inference
    - C. Serverless inference
    - D. Batch

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Real-time inference keeps an endpoint running to serve low-latency predictions. Serverless inference can add cold-start latency after idle periods, asynchronous inference queues requests for later processing, and batch inference processes large amounts of data offline.
    </details>

7. A company wants to calculate sales tax, which follows a fixed formula. What is the best approach?

    - A. Train a regression model
    - B. Use clustering
    - C. Use rule-based logic
    - D. Use a foundation model

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Fixed rules do not need ML. Regression, clustering and foundation models would add cost and uncertainty without improving an exact calculation.
    </details>

8. Which technique lets a model learn from data by creating its own labels, as BERT does by predicting masked words?

    - A. Supervised regression
    - B. Self-supervised learning
    - C. Reinforcement learning
    - D. Clustering

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Self-supervised learning creates labels from the data itself. Supervised regression needs labelled targets, reinforcement learning learns from rewards, and clustering groups similar records.
    </details>

9. Which SageMaker feature helps business analysts build ML models without code?

    - A. SageMaker Role Manager
    - B. SageMaker Canvas
    - C. SageMaker Ground Truth
    - D. SageMaker Pipelines

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: SageMaker Canvas is no-code ML. Role Manager manages permissions, Ground Truth labels data, and Pipelines automates ML workflows. [Amazon SageMaker](../section/sagemaker/aws-sagemaker.md)
    </details>

10. Which SageMaker inference option is best for large payloads up to 1 GB with processing times up to an hour, with near real-time needs?

    - A. Serverless
    - B. Real-time
    - C. Batch transform
    - D. Asynchronous

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Asynchronous inference supports large payloads and long processing. Real-time endpoints have smaller payload and timeout limits, and batch transform is for offline jobs.
    </details>

11. Which service monitors deployed models for data drift and model quality drift?

    - A. SageMaker Clarify
    - B. SageMaker Data Wrangler
    - C. SageMaker Model Monitor
    - D. SageMaker Model Dashboard

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Model Monitor tracks data quality, model quality, bias and feature attribution drift of deployed models. Clarify detects bias and explains predictions but does not monitor drift over time, Data Wrangler prepares data, and Model Dashboard gives an overview of models.
    </details>

12. Out of 100 predictions: TP = 40, FP = 10, FN = 20, TN = 30. What is recall?

    - A. 0.67
    - B. 0.80
    - C. 0.57
    - D. 0.70

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Recall = TP/(TP+FN) = 40/60 ≈ 0.67. Precision would be TP/(TP+FP) = 40/50 = 0.80.
    </details>

13. An online grocery company wants to predict whether each customer will stop ordering in the next three months. It has years of order history labelled with whether each customer later left. Which type of problem is this?

    - A. Clustering
    - B. Regression
    - C. Dimensionality reduction
    - D. Binary classification

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: The target is one of two categories (will leave or will stay), predicted from labelled history, so this is binary classification. Regression predicts a continuous number, clustering finds groups without labels, and dimensionality reduction reduces the number of features. ([AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md#learning-types))
    </details>

## Domain 2 · Fundamentals of Generative AI

14. Why can the same prompt produce different answers from an LLM?

    - A. The model retrains each time
    - B. Next tokens are sampled from a probability distribution
    - C. The prompt changes automatically
    - D. The model stores previous answers

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Token sampling makes generation non-deterministic. The model weights stay fixed; variation comes from sampling. [GenAI introduction](../section/gen-ai/genai-introduction.md)
    </details>

15. Which parameter most directly controls randomness of generated output?

    - A. Stop sequence
    - B. Max tokens only
    - C. Top-k
    - D. Temperature

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Temperature controls randomness. Stop sequences end generation, and max tokens limits length.
    </details>

16. A company wants to build a generative AI chatbot using foundation models from several providers through an API, without managing infrastructure. Which service fits?

    - A. Amazon Bedrock
    - B. Amazon SageMaker JumpStart
    - C. Amazon Q Developer
    - D. Amazon Comprehend

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Bedrock provides managed API access to foundation models from several providers without managing infrastructure. SageMaker JumpStart deploys models to endpoints in your own account, Q Developer is a coding assistant, and Comprehend analyses text.
    </details>

17. Employees want conversational answers drawn from internal documents, and each employee should only see content they are permitted to access. Which service fits best?

    - A. Amazon Q Developer
    - B. Amazon Bedrock with no retrieval or access controls
    - C. Amazon Quick
    - D. Amazon Polly

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Amazon Quick is the AI assistant for work listed in exam guide 1.2. It can connect company data and apply document-level access controls, so answers use only content the user is allowed to see. Amazon Q Developer is a coding assistant, a model without retrieval cannot answer from internal documents, and Polly converts text to speech. ([Amazon Quick and Amazon Q](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#amazon-quick-and-amazon-q))
    </details>

18. Which statement about hallucinations is correct?

    - A. They occur only in image models
    - B. They are caused only by high temperature
    - C. They are the same as biased outputs
    - D. They are plausible but incorrect outputs

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Hallucinations are plausible but incorrect outputs. Hallucinations can occur in text models and are not the same as latency.
    </details>

19. Which model family generates images by learning to reverse a process of adding noise?

    - A. Generative adversarial networks (GANs)
    - B. Diffusion models
    - C. Variational autoencoders
    - D. Recurrent neural networks

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Diffusion models learn to reverse a process that gradually adds noise. GANs use a generator and a discriminator, variational autoencoders encode and decode data, and recurrent networks process sequences.
    </details>

20. A team tunes the temperature, top-p and top-k settings of a prompt to change how varied the answers are. Which of these settings does **not** influence how long the response takes (prompt latency)?

    - A. Number of output tokens
    - B. Model size
    - C. Temperature
    - D. Number of input tokens

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Latency depends mainly on model size and the number of input and output tokens. Temperature, top-p and top-k change how the next token is chosen, which affects variety but not how long the response takes.
    </details>

21. A trainer wants a no-code playground where students can experiment with foundation models and build small generative AI apps without an AWS account setup. Which AWS offering fits?

    - A. PartyRock
    - B. Amazon SageMaker Canvas
    - C. Amazon Bedrock Studio notebooks
    - D. Amazon Q Developer

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: PartyRock is a no-code generative AI playground for building small apps. SageMaker Canvas is a no-code tool for building ML models, Bedrock notebooks and Q Developer are aimed at developers.
    </details>

22. A developer builds a question-answering app and wants the model to consider only a small set of the most likely next tokens at each step. Which inference parameter directly limits how many candidate tokens are considered?

    - A. Temperature
    - B. Top-k
    - C. Max tokens
    - D. Stop sequence

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Top-k keeps only the k most probable tokens as candidates for the next token. Temperature scales the probabilities, max tokens limits response length, and a stop sequence ends generation. ([GenAI introduction](../section/gen-ai/genai-introduction.md#inference-parameters))
    </details>

23. A company runs a Bedrock application that sends the same long product catalogue at the start of thousands of requests every day. Which feature can reuse the processed catalogue across requests to lower latency and input cost?

    - A. Prompt caching
    - B. Provisioned Throughput
    - C. Batch inference
    - D. Model distillation

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Prompt caching reuses the processed prefix of repeated prompts, which reduces latency and the cost of repeated input tokens. Distillation creates a smaller model, batch inference processes large jobs offline, and Provisioned Throughput reserves capacity. ([Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#prompt-caching))
    </details>

24. A media company wants one Amazon-built model family, available through Amazon Bedrock, that can handle text, images, video and audio. Which family should it evaluate?

    - A. Amazon Kendra
    - B. Amazon Lex
    - C. Amazon Nova
    - D. Amazon Titan Image Generator

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Amazon Nova models, built by Amazon and offered through Bedrock, cover text, image, video and speech tasks. Kendra is enterprise search and Lex builds conversational bots; neither is a foundation model family. ([Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#amazon-nova))
    </details>

25. A startup wants developers to build AI agents in code with an open-source SDK that supports multiple models and tools. Which AWS offering fits?

    - A. Amazon Q Business
    - B. PartyRock
    - C. Amazon Polly
    - D. Strands Agents

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Strands Agents is an open-source toolkit that developers use to write AI agents in code. Q Business is an enterprise assistant, PartyRock is a no-code playground, and Polly converts text to speech. ([Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#aws-services-for-agentic-and-generative-ai-guide-12))
    </details>

26. A company wants office staff to analyse spreadsheets, create charts and carry out everyday work tasks by typing requests in plain language in a single assistant. Which AWS service fits best?

    - A. Amazon Textract
    - B. AWS Glue
    - C. Amazon Quick
    - D. Amazon Translate

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Amazon Quick is an AI-powered assistant for work that answers questions, analyses data and automates tasks. Textract extracts text from documents, Translate translates text, and Glue is a data integration service. ([Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#amazon-quick-and-amazon-q))
    </details>

27. A bank wants to modernise its mainframe applications and move them to the cloud with AI assistance. Which AWS service is designed for this kind of migration and modernisation?

    - A. AWS Transform
    - B. Amazon Rekognition
    - C. Amazon Personalize
    - D. Amazon Kendra

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: AWS Transform uses AI to help modernise workloads such as mainframe, VMware and .NET applications. Personalize recommends items, Rekognition analyses images, and Kendra provides enterprise search. ([Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#aws-transform))
    </details>

28. A developer wants an AI agent to connect to many external tools and data sources through one open, standard protocol instead of writing a separate integration for each tool. What provides this?

    - A. Provisioned Throughput
    - B. A negative prompt
    - C. A stop sequence
    - D. Model Context Protocol (MCP)

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: MCP is an open standard that lets models and agents connect to tools and data sources in a uniform way. Stop sequences and negative prompts control generated output, and Provisioned Throughput is a Bedrock pricing option. ([Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#core-agentic-concepts-named-in-the-exam-guide))
    </details>

29. A retailer evaluates its generative AI shopping assistant. Which TWO of these measures show business value rather than output quality? (Select TWO.)

    - A. Perplexity
    - B. ROUGE score
    - C. Conversion rate
    - D. BERTScore
    - E. Average handle time of customer chats

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C, E

    Explanation: Conversion rate and average handle time measure business impact. Perplexity, ROUGE and BERTScore measure model output quality. ([Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#why-aws-for-generative-ai))
    </details>

## Domain 3 · Applications of Foundation Models

30. A prompt includes three examples of input and desired output. Which technique is this?

    - A. Zero-shot
    - B. Negative prompting
    - C. Fine-tuning
    - D. Few-shot

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: A few examples means few-shot prompting. Zero-shot gives no examples, negative prompting says what to avoid, and fine-tuning changes model weights. [Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md)
    </details>

31. A prompt says "Think through the problem step by step." Which technique is this?

    - A. Embedding
    - B. One-shot
    - C. Chain-of-thought
    - D. Zero-shot

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Step-by-step reasoning is chain-of-thought. Embeddings are numeric vectors, and one-shot and zero-shot refer to the number of examples.
    </details>

32. A support bot must answer using the latest product manuals stored in S3, with citations, without retraining the model. What is the best approach?

    - A. Fine-tune the model on the current manuals every time they change
    - B. Retrieval Augmented Generation
    - C. Continued pre-training
    - D. Prompt caching of the manuals

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: RAG retrieves current documents without retraining. Fine-tuning and continued pre-training change the model and would need retraining when manuals change.
    </details>

33. A company wants the model to consistently write in its brand voice and has thousands of labelled examples. Which approach fits best?

    - A. Fine-tuning
    - B. Zero-shot prompting only
    - C. Retrieval Augmented Generation
    - D. Continued pre-training on unlabelled text

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Fine-tuning on labelled examples adapts style and behaviour. Prompting alone is less consistent for style, RAG adds knowledge rather than style, and continued pre-training uses unlabelled text.
    </details>

34. Which metric is commonly used to evaluate machine translation quality?

    - A. ROUGE
    - B. BLEU
    - C. Perplexity
    - D. Accuracy

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: BLEU evaluates translation. ROUGE is mainly used for summarisation, perplexity measures language modelling, and accuracy is a classification metric.
    </details>

35. Which metric is commonly used to evaluate summarisation?

    - A. BLEU
    - B. AUC
    - C. ROUGE
    - D. Perplexity

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: ROUGE evaluates summarisation. BLEU is mainly used for translation, perplexity measures language modelling, and AUC is a classification metric.
    </details>

36. Which prompt component tells the model what **not** to include?

    - A. Input data
    - B. Context
    - C. Output indicator
    - D. Negative prompt

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Negative prompts specify what to avoid. Input data and context provide information, and an output indicator describes the desired format or length.
    </details>

37. Which prompt component describes the audience, such as "for 10th grade students"?

    - A. Context
    - B. Output indicator
    - C. Negative prompt
    - D. Instruction

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Context gives background such as the audience. The output indicator describes the desired output format.
    </details>

38. Which evaluation method uses people to rate outputs for helpfulness and safety?

    - A. Human evaluation
    - B. Automatic evaluation with ROUGE
    - C. Benchmark evaluation with BLEU
    - D. Perplexity measurement

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Human evaluation uses people to rate outputs for qualities such as helpfulness and safety. ROUGE, BLEU and perplexity are automatic metrics.
    </details>

39. A travel company wants its chatbot to answer questions about flight schedules that change every hour, without retraining or fine-tuning the model. Which approach fits best?

    - A. Continued pre-training
    - B. Increasing temperature
    - C. Instruction fine-tuning
    - D. Retrieval Augmented Generation from the live schedule data

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: RAG adds current data to the prompt at query time, so answers stay up to date without changing the model. Continued pre-training and fine-tuning change model weights and need retraining when data changes, and temperature only affects randomness. ([Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md#customisation-options-general-aws-knowledge))
    </details>

40. A Bedrock Knowledge Bases application retrieves passages but often returns passages that are similar in wording yet about the wrong product. Which change is most likely to improve retrieval relevance?

    - A. Increase the temperature
    - B. Use metadata filtering on the product field
    - C. Remove the embedding model
    - D. Lower max tokens

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Metadata filtering restricts retrieval to chunks whose metadata, such as product, matches, which removes irrelevant passages. Temperature and max tokens affect generation, not retrieval, and embeddings are required for vector search. ([Amazon Bedrock](../section/gen-ai/amazon-bedrock.md#rag-details))
    </details>

41. A team sets up Amazon Bedrock Knowledge Bases and must choose where to store the document embeddings. Which of the following can serve as vector stores for this? (Select TWO.)

    - A. Amazon OpenSearch Serverless
    - B. Amazon DynamoDB
    - C. Amazon Aurora PostgreSQL with pgvector
    - D. Amazon ElastiCache for Redis
    - E. Amazon Redshift

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A, C

    Explanation: OpenSearch Serverless and Aurora PostgreSQL with pgvector can store and search vector embeddings. DynamoDB, ElastiCache and Redshift are not vector stores for Bedrock Knowledge Bases. ([Vector stores and GenAI building blocks](../section/gen-ai/vector-stores-and-genai-building-blocks.md#bedrock-knowledge-bases-vector-stores))
    </details>

42. An insurance assistant on Amazon Bedrock must complete tasks such as "check my claim status" and "update my address" by calling internal APIs. Which AWS service lets the model plan the steps and call those APIs?

    - A. Amazon Bedrock batch inference
    - B. Amazon Bedrock model evaluation jobs
    - C. Amazon Bedrock AgentCore
    - D. Amazon Bedrock Guardrails

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Amazon Bedrock AgentCore is the platform for deploying and operating AI agents that plan steps and use tools or APIs. Guardrails filter content, evaluation jobs compare models, and batch inference runs offline jobs. ([Amazon Bedrock AgentCore](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#amazon-bedrock-agentcore))
    </details>

43. A customer chatbot sometimes answers with facts that are not supported by the company's documents. Which Amazon Bedrock Guardrails policy checks whether responses are grounded in the source information?

    - A. Contextual grounding checks
    - B. Denied topics
    - C. Word filters
    - D. Content filters for hate

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Contextual grounding checks detect responses that are not supported by the reference source or are irrelevant to the question. Word filters, denied topics and content filters block specific words, topics or harmful categories. ([Amazon Bedrock](../section/gen-ai/amazon-bedrock.md#guardrails))
    </details>

44. A company wants its foundation model to follow instructions more reliably. It prepares a dataset of instruction and response pairs and trains the model on them. Which fine-tuning method is this?

    - A. Prompt caching
    - B. Continued pre-training
    - C. Instruction fine-tuning
    - D. Domain adaptation with unlabelled text

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Instruction fine-tuning trains a model on labelled instruction–response pairs so it follows instructions better. Continued pre-training and domain adaptation use unlabelled text, and prompt caching does not train the model. ([Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md#training-and-fine-tuning-terms-33-general-aws-knowledge))
    </details>

45. A prompt gives the model exactly one example of the task before asking it to answer a new input. What is this technique called?

    - A. Zero-shot prompting
    - B. Chain-of-thought prompting
    - C. Few-shot prompting
    - D. One-shot prompting

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: One-shot prompting provides a single example. Zero-shot gives none, few-shot gives several, and chain-of-thought asks for step-by-step reasoning. ([Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md#prompt-engineering-32))
    </details>

46. A developer wants generated summaries to end as soon as the model writes the marker "### END". Which inference setting should the developer use?

    - A. A stop sequence
    - B. Top-p
    - C. Top-k
    - D. Temperature

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: A stop sequence tells the model to stop generating when it produces that text. Top-p, temperature and top-k control how varied the output is. ([GenAI introduction](../section/gen-ai/genai-introduction.md#inference-parameters))
    </details>

47. A team evaluates a language model and wants a metric that measures how well the model predicts the next token; lower values mean better predictions. Which metric is this?

    - A. Recall
    - B. Perplexity
    - C. Silhouette score
    - D. Mean absolute error

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Perplexity measures how well a language model predicts a sample, and lower perplexity is better. Recall is a classification metric, the silhouette score evaluates clustering, and MAE measures regression error. ([Vector stores and GenAI building blocks](../section/gen-ai/vector-stores-and-genai-building-blocks.md#evaluation-metrics-for-generative-models))
    </details>

## Domain 4 · Guidelines for Responsible AI

48. A facial recognition model is trained mostly on one demographic group. Which bias is this?

    - A. Measurement bias
    - B. Sampling bias
    - C. Label bias
    - D. Confirmation bias

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Under-representation of groups is sampling bias. Confirmation bias and measurement bias come from different sources, such as the person interpreting results or faulty measurement. [Responsible AI](../section/ai-challenges-and-responsibilities/responsible-ai.md)
    </details>

49. Which SageMaker feature detects bias and explains predictions using SHAP values?

    - A. SageMaker Model Monitor
    - B. SageMaker Model Cards
    - C. SageMaker Studio
    - D. SageMaker Clarify

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Clarify detects bias and explains predictions. Model Monitor watches deployed models for drift, Model Cards document models, and Studio is the ML development environment.
    </details>

50. Which tool documents a model's intended use, risk rating, training details and limitations for audits?

    - A. SageMaker Model Dashboard
    - B. AWS Artifact
    - C. SageMaker Model Cards
    - D. Amazon SageMaker Feature Store

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Model Cards document a model's intended use, risk rating, training details and limitations. Model Dashboard gives an overview of models, Artifact provides AWS compliance reports, and Feature Store stores features.
    </details>

51. A bank wants loan decisions that the model makes with low confidence to be reviewed by people before final approval. Which approach meets this requirement?

    - A. Amazon SageMaker Clarify reports
    - B. Amazon SageMaker Model Monitor alerts
    - C. Human-in-the-loop review of low-confidence predictions
    - D. Amazon Bedrock Guardrails word filters

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Human-in-the-loop review sends low-confidence or high-stakes predictions to people before they are used. Clarify explains predictions and detects bias, Model Monitor watches deployed models for drift, and Guardrails filter generative AI content. ([Hallucination detection and grounding](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#hallucination-detection-and-grounding))
    </details>

52. Which statement describes a trade-off of complex deep learning models?

    - A. They are always more interpretable than linear models
    - B. They need less training data than simpler models
    - C. They are always easier to explain
    - D. They can be accurate but harder to interpret

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Complex models can be accurate but less interpretable. They are not free of bias, they need data, and they are usually harder to explain than simple models.
    </details>

53. A public-sector chatbot must work well for users who use screen readers, speak different languages and have different levels of digital skills. Which feature of responsible AI does this describe?

    - A. Determinism
    - B. Throughput
    - C. Inclusivity
    - D. Elasticity

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Inclusivity means designing AI systems that work for people with different abilities, backgrounds and needs. Determinism, elasticity and throughput are technical properties, not responsible AI features. ([Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#features-of-responsible-ai))
    </details>

54. An AI image generator creates pictures that closely resemble a photographer's copyrighted work. Which legal concern does this raise?

    - A. Underfitting
    - B. Latency
    - C. Data residency violation
    - D. Intellectual property infringement

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Output that copies protected creative work raises intellectual property and copyright infringement risk. Data residency is about where data is stored, and underfitting and latency are model performance issues. ([Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#legal-risks-of-working-with-generative-ai))
    </details>

55. Before training a model, a team checks that its dataset represents the populations the model will serve, comes from trusted sources, and has accurate labels. Which of the following are characteristics of a responsible dataset? (Select TWO.)

    - A. Labels that were never reviewed
    - B. Only data from a single demographic group
    - C. Representativeness of the target population
    - D. Curated data from reliable sources
    - E. Data collected without regard to consent

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C, D

    Explanation: A responsible dataset is representative and curated from reliable sources. Unreviewed labels, missing consent and data from only one group undermine responsible AI. ([Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#characteristics-of-datasets-for-responsible-ai))
    </details>

56. A company wants published AWS documentation about how an AWS AI service such as Rekognition is meant to be used, its limits and its responsible AI choices. Which AWS resource provides this?

    - A. AWS AI Service Cards
    - B. Amazon CloudWatch dashboards
    - C. AWS Artifact reports
    - D. SageMaker Model Cards

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: AWS publishes AI Service Cards that explain how each AWS AI service should be used and where its limits lie. Artifact provides compliance reports, Model Cards document a customer's own models, and CloudWatch dashboards show operational metrics. ([Responsible AI](../section/ai-challenges-and-responsibilities/responsible-ai.md#aws-ai-service-cards))
    </details>

## Domain 5 · Security, Compliance and Governance

57. Which service manages encryption keys for data at rest?

    - A. AWS Secrets Manager
    - B. AWS KMS
    - C. Amazon Macie
    - D. AWS Certificate Manager

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: KMS manages encryption keys. Secrets Manager stores secrets such as passwords, Macie finds sensitive data, and Certificate Manager manages TLS certificates. [Security, compliance and governance](../section/aws-security-services/security-compliance-and-governance.md)
    </details>

58. A compliance team needs a record of who made each API call in the AWS account, including calls to AI services, and when. Which service records API calls for auditing?

    - A. AWS CloudTrail
    - B. Amazon CloudWatch metrics
    - C. AWS Config
    - D. AWS Trusted Advisor

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: CloudTrail logs API activity, including who made each call and when. CloudWatch metrics track performance, Config tracks resource configurations, and Trusted Advisor gives best-practice checks.
    </details>

59. Which service helps download AWS compliance reports?

    - A. AWS Audit Manager
    - B. AWS Artifact
    - C. AWS Config
    - D. AWS Trusted Advisor

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Artifact provides on-demand access to AWS compliance reports. Audit Manager collects evidence for audits, Config checks configuration compliance, and Trusted Advisor gives best-practice checks.
    </details>

60. Which feature helps block harmful content and denied topics in Bedrock applications?

    - A. Amazon Bedrock Knowledge Bases
    - B. Amazon Bedrock Model Evaluation
    - C. Amazon Bedrock Prompt Management
    - D. Guardrails for Amazon Bedrock

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Bedrock Guardrails filter harmful content and block denied topics. Knowledge Bases provide RAG, model evaluation scores outputs, and Prompt Management manages prompts.
    </details>

61. How can Amazon Quick make sure users only receive answers from documents they are allowed to see?

    - A. It encrypts all answers with a separate key per user
    - B. It relies on each user to filter the answers manually
    - C. It checks the user's identity against document-level access controls when answering
    - D. It limits answers to documents uploaded by that user in the session

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Amazon Quick can apply document-level access controls and evaluates the user's identity at query time, so answers use only content that user may view. Encryption protects data but does not decide which documents a user may see. ([Amazon Quick and Amazon Q](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#amazon-quick-and-amazon-q))
    </details>

62. Which principle means granting only the permissions needed to perform a task?

    - A. Least privilege
    - B. Defence in depth
    - C. Separation of duties
    - D. Shared responsibility

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Least privilege limits access to what is needed. Defence in depth uses several layers of controls, separation of duties splits tasks between people, and shared responsibility divides duties between AWS and the customer.
    </details>

63. A security team wants to locate objects that hold personal identifiers such as driving licence numbers and credit card numbers, stored in Amazon S3. Which AWS service fits this need?

    - A. Amazon Comprehend PII detection
    - B. Amazon Inspector
    - C. AWS Config
    - D. Amazon Macie

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Amazon Macie scans S3 buckets and flags objects that contain personal or other sensitive data. Comprehend can detect PII in text you send it, Inspector scans for vulnerabilities, and Config tracks configurations. ([Security, compliance and governance](../section/aws-security-services/security-compliance-and-governance.md#security-services))
    </details>

64. A company must continuously check whether its resources, including SageMaker AI resources, comply with configuration rules, and track configuration changes over time. Which AWS service fits?

    - A. AWS Config
    - B. AWS CloudTrail
    - C. AWS Artifact
    - D. Amazon Inspector

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: AWS Config records resource configurations and evaluates them against rules for compliance. CloudTrail records API calls, Artifact provides compliance reports, and Inspector scans for vulnerabilities. ([Security, compliance and governance](../section/aws-security-services/security-compliance-and-governance.md#security-services))
    </details>

65. A logistics firm develops an in-house dispatch assistant that sends requests to a hosted foundation model through Amazon Bedrock, without training or fine-tuning it. Under the AWS Generative AI Security Scoping Matrix, where does this use case fall?

    - A. Scope 1: Consumer app
    - B. Scope 3: Pre-trained models
    - C. Scope 5: Self-trained models
    - D. Scope 2: Enterprise app

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Building your own application on an existing third-party foundation model accessed through an API is Scope 3. Scope 1 is a public consumer app, Scope 2 is an enterprise app with embedded AI, and Scope 5 is training a model from scratch. ([Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#generative-ai-security-scoping-matrix))
    </details>

---

Back to the [practice test list](tests.md) · [README](../README.md)

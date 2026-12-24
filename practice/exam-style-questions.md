# Exam-Style Questions (Iteration 5)

90 original questions written in the style of the AIF-C01 exam: scenario-based stems, qualifiers such as "LEAST operational overhead", and only the two question types in exam guide 1.2 (multiple choice and multiple response). They are weighted by domain and lean toward topics that came up often in the practice sets Ron supplied (see [exam-style patterns](exam-style-patterns.md)). No source question text is used.

| Domain | Questions | Count |
|---|---|---|
| 1 · Fundamentals of AI and ML | E1–E18 | 18 |
| 2 · Fundamentals of GenAI | E19–E40 | 22 |
| 3 · Applications of Foundation Models | E41–E65 | 25 |
| 4 · Guidelines for Responsible AI | E66–E78 | 13 |
| 5 · Security, Compliance, and Governance | E79–E90 | 12 |

Multiple-response questions are marked **(Select TWO.)** or **(Select THREE.)**. Each question is followed directly by its answer and explanation.

## Domain 1 · Fundamentals of AI and ML

### E1. A logistics company wants to estimate delivery duration in minutes from distance, traffic level and time of day. Its records of past deliveries include how long each one actually took. Which approach fits this problem?

- A. Supervised binary classification
- B. Reinforcement learning
- C. Unsupervised clustering
- D. Supervised regression

**Answer:** D
**Explanation:** Predicting a number from labelled history is supervised regression. C has no labels; A predicts categories; B learns from rewards. [01 · Learning types](../notes/01-ai-ml-fundamentals.md#learning-types)

---

### E2. A streaming service has millions of viewing records with no labels. It wants to discover groups of viewers with similar habits for marketing. Which technique should it use?

- A. Linear regression
- B. Binary classification
- C. Clustering
- D. Reinforcement learning

**Answer:** C
**Explanation:** Grouping unlabelled records by similarity is clustering. A and B need labels; D needs rewards. [01](../notes/01-ai-ml-fundamentals.md#learning-types)

---

### E3. A robotics team trains a warehouse robot to pick items. The robot receives a positive score for successful picks and a negative score for dropping items, and it improves through trial and error. Which learning type is this?

- A. Unsupervised learning
- B. Reinforcement learning
- C. Supervised learning
- D. Semi-supervised learning

**Answer:** B
**Explanation:** Learning from rewards and penalties through trial and error is reinforcement learning. C needs labelled examples, A finds structure without rewards, D uses a few labels plus many unlabelled records. [01](../notes/01-ai-ml-fundamentals.md#learning-types)

---

### E4. An energy company trains a demand model that gets nearly all training examples right but performs much worse on held-out data. Which actions can help? (Select TWO.)

- A. Train for more epochs on the same data
- B. Remove the validation set
- C. Add regularisation
- D. Collect more diverse training data
- E. Increase model complexity

**Answer:** C, D
**Explanation:** Regularisation and more diverse data reduce overfitting. A and E make overfitting worse; B removes the check for it. [01 · Reducing overfitting](../notes/01-ai-ml-fundamentals.md#reducing-overfitting)

---

### E5. A bank deploys a fraud detection model. After several months its accuracy drops, although the application code has not changed. Investigation shows that fraudsters have changed their behaviour. What is the most likely cause?

- A. Data drift
- B. Overfitting during training
- C. A labelling error in the original test set
- D. Underfitting

**Answer:** A
**Explanation:** Production data changing over time is data drift. Overfitting and underfitting are training-time fit problems; a test-set labelling error would not appear only after months. [03 · Model Monitor types](../notes/03-sagemaker.md#model-monitor-types)

---

### E6. A hospital evaluates a model that screens for a rare disease. Missing a sick patient is far more costly than a false alarm. Which metric should the team prioritise?

- A. Mean absolute error
- B. R-squared
- C. Precision
- D. Recall

**Answer:** D
**Explanation:** Recall measures how many actual positives are found, so it matters when missed positives are costly. Precision focuses on false alarms; MAE and R-squared are regression metrics. [01 · Evaluation metrics](../notes/01-ai-ml-fundamentals.md#evaluation-metrics)

---

### E7. A real estate company trains a model to predict sale prices. The team wants an error metric expressed in the same currency units as the price that penalises large errors more heavily. Which metric fits?

- A. Area under the ROC curve
- B. Root mean squared error (RMSE)
- C. BLEU
- D. F1 score

**Answer:** B
**Explanation:** RMSE is in the target's units and penalises large errors. F1 and AUC are classification metrics; BLEU evaluates translation. [01](../notes/01-ai-ml-fundamentals.md#evaluation-metrics)

---

### E8. A media company wants captions generated automatically for its podcast videos. Which AWS service should it choose?

- A. Amazon Transcribe
- B. Amazon Translate
- C. Amazon Polly
- D. Amazon Comprehend

**Answer:** A
**Explanation:** Transcribe converts speech to text, which subtitles need. Polly is text to speech; Translate changes language; Comprehend analyses text. [04 · Transcribe](../notes/04-aws-ai-services.md#amazon-transcribe)

---

### E9. An e-learning provider wants lesson text turned into natural-sounding audio for students. Which AWS service should it choose?

- A. Amazon Lex
- B. Amazon Rekognition
- C. Amazon Polly
- D. Amazon Transcribe

**Answer:** C
**Explanation:** Polly converts text to speech. Transcribe does the reverse; Lex builds chatbots; Rekognition analyses images. [04 · Polly](../notes/04-aws-ai-services.md#amazon-polly)

---

### E10. An insurance company receives thousands of scanned claim forms each day and needs the form fields and tables loaded into a database, with minimal custom development. Which AWS service fits?

- A. Amazon Rekognition
- B. Amazon Comprehend
- C. Amazon Translate
- D. Amazon Textract

**Answer:** D
**Explanation:** Textract extracts text, forms and tables from scanned documents. Rekognition is for image and video analysis; Comprehend analyses text; Translate translates. [04 · Textract](../notes/04-aws-ai-services.md#amazon-textract)

---

### E11. A photo-sharing app wants uploaded pictures that contain inappropriate content to be flagged automatically. Which AWS service should it choose?

- A. Amazon Textract
- B. Amazon Transcribe
- C. Amazon Rekognition
- D. Amazon Personalize

**Answer:** C
**Explanation:** Rekognition content moderation detects inappropriate images. The others handle documents, audio or text. [04 · Rekognition](../notes/04-aws-ai-services.md#amazon-rekognition)

---

### E12. A support team wants to find the main topics in thousands of customer emails and the overall sentiment of each email. Which AWS service should it use?

- A. Amazon Comprehend
- B. Amazon Textract
- C. Amazon Polly
- D. Amazon Forecast

**Answer:** A
**Explanation:** Comprehend provides topic modelling and sentiment analysis. Polly is speech synthesis; Forecast predicts time series; Textract extracts document text. [04 · Comprehend](../notes/04-aws-ai-services.md#amazon-comprehend)

---

### E13. Which of the following are examples of unstructured data? (Select TWO.)

- A. A relational table of orders
- B. A spreadsheet of employee IDs and salaries
- C. Customer support call recordings
- D. Scanned handwritten letters
- E. A CSV file of daily sales totals

**Answer:** C, D
**Explanation:** Audio and handwritten documents have no predefined tabular structure. E, A and B are structured tabular data. [01 · Types of data](../notes/01-ai-ml-fundamentals.md#types-of-data)

---

### E14. A retailer records daily sales for each store over five years and wants to predict sales for the next quarter. What type of data is this?

- A. Image data
- B. Time-series data
- C. Graph data
- D. Unstructured text

**Answer:** B
**Explanation:** Values recorded over time are time-series data. The others do not fit sales over time. [01](../notes/01-ai-ml-fundamentals.md#types-of-data)

---

### E15. A telecom company wants to approve or reject SIM activations while the customer waits at the counter, within a second. Which type of inferencing is required?

- A. Batch inferencing
- B. Offline reporting
- C. Scheduled nightly scoring
- D. Real-time inferencing

**Answer:** D
**Explanation:** A response within a second while the customer waits needs real-time inferencing. Batch and scheduled scoring run later. [01 · Inferencing types](../notes/01-ai-ml-fundamentals.md#inferencing-types)

---

### E16. A company needs to score 50 million archived records once a month. Results are not needed immediately. Which SageMaker AI inference option is most cost-effective?

- A. A real-time endpoint that runs all month
- B. A serverless endpoint kept warm
- C. Batch transform
- D. An asynchronous endpoint with always-on instances

**Answer:** C
**Explanation:** Batch transform scores large datasets offline without a persistent endpoint. Always-on real-time or asynchronous instances cost more for a monthly job; serverless suits intermittent online traffic. [03 · Deployment and inference options](../notes/03-sagemaker.md#deployment-and-inference-options)

---

### E17. A marketing analyst who does not write code wants to predict customer churn from spreadsheet data. Which AWS service lets the analyst do this with the least effort?

- A. Amazon SageMaker Canvas
- B. Amazon EC2 with a custom training script
- C. Amazon SageMaker Studio notebooks with a custom script
- D. Amazon SageMaker Autopilot through the SDK

**Answer:** A
**Explanation:** SageMaker Canvas is a no-code ML tool. B and C need code, and Autopilot through the SDK also needs code. [03 · Tools suite](../notes/03-sagemaker.md#tools-suite)

---

### E18. A utility company wants to detect unusual readings from smart meters, but it has no labelled examples of anomalies. Which approach fits best?

- A. Supervised classification
- B. Unsupervised anomaly detection
- C. Instruction fine-tuning
- D. Regression

**Answer:** B
**Explanation:** Without labels, anomaly detection finds unusual records in an unsupervised way. A and D need labels; C adapts language models. [01](../notes/01-ai-ml-fundamentals.md#learning-types)

---

## Domain 2 · Fundamentals of GenAI

### E19. A developer reads that a foundation model is billed per input and output token. What does "token" mean here?

- A. A vector that stores the meaning of a document
- B. A GPU instance type
- C. An API credential
- D. A small piece of text, often a whole word or a word fragment, that the model processes

**Answer:** D
**Explanation:** A token is a unit of text such as a word or sub-word. A credential is unrelated; a meaning vector is an embedding; tokens are not instance types. [02 · Core concepts](../notes/02-generative-ai-fundamentals.md#core-concepts)

---

### E20. Which term describes numeric vectors that represent the meaning of text, so that texts with similar meanings are close together?

- A. Embeddings
- B. Tokens
- C. Hyperparameters
- D. Stop sequences

**Answer:** A
**Explanation:** Embeddings are numeric meaning vectors. Tokens are text units; hyperparameters are training settings; stop sequences end generation. [10 · Tokens, embeddings and context windows](../notes/10-vector-stores-and-genai-building-blocks.md#tokens-embeddings-and-context-windows)

---

### E21. A company wants to build a generative AI assistant on foundation models from several providers through one managed API, with no model hosting of its own. Which AWS service fits?

- A. Amazon EC2
- B. Amazon Bedrock
- C. Amazon SageMaker JumpStart
- D. Amazon Q Developer

**Answer:** B
**Explanation:** Bedrock gives managed API access to foundation models from Amazon and other providers. EC2 requires you to host models yourself, JumpStart deploys models to endpoints in your own account, and Q Developer is a coding assistant. [02 · AWS generative AI services](../notes/02-generative-ai-fundamentals.md#aws-generative-ai-services)

---

### E22. A travel company's chatbot gives confident answers about a visa rule that changed recently, but the answers reflect the old rule. What is the most likely reason?

- A. The temperature is too low
- B. The model is deployed in the wrong Region
- C. The model's knowledge is limited to its training data cutoff
- D. The output length is too short

**Answer:** C
**Explanation:** Models know information only up to their training cutoff; RAG can supply newer information. Temperature, Region and output length do not explain outdated facts. [02 · LLM characteristics](../notes/02-generative-ai-fundamentals.md#llm-characteristics)

---

### E23. Which of the following are known limitations or risks of generative AI? (Select TWO.)

- A. Inability to generate text
- B. Hallucinations
- C. Non-deterministic outputs
- D. No compute cost
- E. Always producing identical outputs

**Answer:** B, C
**Explanation:** Hallucinations and non-determinism are known limitations. Generative AI does generate text, outputs vary, and compute costs money. [02 · Capabilities and limitations](../notes/02-generative-ai-fundamentals.md#capabilities-and-limitations)

---

### E24. An AI assistant completes multi-step goals on its own: it plans, calls APIs, checks results and continues until the goal is met. Which term describes this?

- A. Batch inference
- B. One-hot encoding
- C. Dimensionality reduction
- D. Agentic AI

**Answer:** D
**Explanation:** Agentic AI plans and acts over multiple steps with tools. The others are data preparation, inference or encoding concepts. [15 · Agentic AI](../notes/15-agentic-ai-and-new-aws-genai-services.md#agentic-ai)

---

### E25. A company builds AI agents that must connect to several internal tools and databases. The team wants one open, standard interface instead of writing a custom integration for each tool. What should it use?

- A. Model Context Protocol (MCP)
- B. A separate custom API integration for each tool
- C. Amazon Bedrock Guardrails
- D. AWS Step Functions workflows written by hand

**Answer:** A
**Explanation:** MCP is an open standard for connecting agents to tools and data. The others are storage, cost or encoding features. [15 · Core agentic concepts](../notes/15-agentic-ai-and-new-aws-genai-services.md#core-agentic-concepts-named-in-the-exam-guide)

---

### E26. A company wants to run AI agents in production securely and at scale, using its preferred agent framework and foundation model, and without managing infrastructure. Which AWS service fits?

- A. AWS Lambda functions orchestrated by hand
- B. Amazon SageMaker AI endpoints
- C. Amazon Bedrock AgentCore
- D. Strands Agents running on self-managed servers

**Answer:** C
**Explanation:** AgentCore deploys and operates agents at scale with any framework and model. The others are not agent hosting platforms. [15 · AgentCore](../notes/15-agentic-ai-and-new-aws-genai-services.md#amazon-bedrock-agentcore)

---

### E27. A research workflow uses one coordinating agent that splits a request into subtasks and assigns each subtask to a specialised agent, then combines the results. Which multi-agent pattern is this?

- A. Batch transform
- B. Supervisor (orchestrator) and worker agents
- C. Data labelling
- D. A single zero-shot prompt

**Answer:** B
**Explanation:** A coordinator delegating to specialised agents is the supervisor–worker pattern. The others are not multi-agent patterns. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#core-agentic-concepts-named-in-the-exam-guide)

---

### E28. An agent remembers a user's preferences from earlier sessions and uses them in a new session. Which agent capability is this?

- A. Tokenization
- B. Prompt caching
- C. Long-term memory
- D. Stop sequences

**Answer:** C
**Explanation:** Long-term memory persists across sessions. Tokenization splits text; prompt caching reuses processed context; stop sequences end output. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#core-agentic-concepts-named-in-the-exam-guide)

---

### E29. A company wants business users to ask questions in natural language, get charts from company data, automate routine tasks and run research, all in one AI assistant for work. Which AWS service is listed in the current exam guide for this?

- A. Amazon Quick
- B. Amazon Q Developer
- C. Amazon Bedrock playgrounds
- D. Amazon SageMaker Canvas

**Answer:** A
**Explanation:** Amazon Quick combines analytics, automation, research and app building for work. Q Developer targets software development, playgrounds are for testing prompts, and Canvas builds ML models. [15 · Amazon Quick and Amazon Q](../notes/15-agentic-ai-and-new-aws-genai-services.md#amazon-quick-and-amazon-q)

---

### E30. A bank runs hundreds of older Java applications and wants AI help to move them to a newer Java version while keeping manual work low. Which capability fits best?

- A. AWS Transform for mainframe modernisation
- B. Amazon Q Developer transformation capability
- C. Amazon Q Business
- D. Amazon Bedrock Knowledge Bases

**Answer:** B
**Explanation:** Amazon Q Developer's transformation capability upgrades code such as Java. AWS Transform focuses on modernising workloads such as mainframe, VMware and .NET, Q Business answers questions from enterprise content, and Knowledge Bases provide RAG. [02 · Amazon Q Developer](../notes/02-generative-ai-fundamentals.md#amazon-q-developer)

---

### E31. A healthcare software company needs realistic but fictional patient records to test its applications, without exposing real patient data. Which generative AI use case meets this requirement?

- A. Sentiment analysis
- B. Speech recognition
- C. Image classification
- D. Synthetic data generation

**Answer:** D
**Explanation:** Synthetic data generation creates realistic fictional data. The others analyse existing data. [02](../notes/02-generative-ai-fundamentals.md#capabilities-and-limitations)

---

### E32. A marketing team wants to create short promotional videos of holiday destinations from text descriptions. Which type of model should it use?

- A. A clustering algorithm
- B. A speech-to-text model
- C. A text-to-video generation model
- D. A regression model

**Answer:** C
**Explanation:** Text-to-video models generate video from descriptions. Regression, clustering and speech-to-text do not generate video. [15 · Amazon Nova](../notes/15-agentic-ai-and-new-aws-genai-services.md#amazon-nova)

---

### E33. Which component of the transformer architecture lets the model weigh how important each word is relative to the other words in the input?

- A. Self-attention
- B. Min-max scaling
- C. Batch normalisation
- D. K-means

**Answer:** A
**Explanation:** Self-attention weighs relationships between words. The others are preprocessing, clustering or neural network normalisation techniques. [01 · Transformers, diffusion models and GANs](../notes/01-ai-ml-fundamentals.md#transformers-diffusion-models-and-gans)

---

### E34. An application sends long prompts and receives long answers from a foundation model on Amazon Bedrock using on-demand pricing. Which change most directly reduces cost?

- A. Increase top-p
- B. Add more few-shot examples
- C. Increase the temperature
- D. Reduce the number of input and output tokens

**Answer:** D
**Explanation:** With token-based pricing, fewer tokens lower cost. Temperature and top-p change randomness, not price; more examples add tokens. [15 · Token-based pricing](../notes/15-agentic-ai-and-new-aws-genai-services.md#token-based-pricing)

---

### E35. Which of the following are advantages of building on AWS generative AI services such as Amazon Bedrock? (Select TWO.)

- A. Teams can start without deep ML infrastructure expertise
- B. A requirement to manage GPU clusters
- C. Guaranteed factually correct outputs
- D. Applications can be delivered sooner
- E. A requirement to train every model from scratch

**Answer:** A, D
**Explanation:** Managed services let teams start without deep infrastructure expertise and deliver sooner. You do not manage GPUs or train from scratch, and no service guarantees correctness. [15 · Why AWS for generative AI](../notes/15-agentic-ai-and-new-aws-genai-services.md#why-aws-for-generative-ai)

---

### E36. A company needs guaranteed, consistent capacity for a customer-facing generative AI application with steady high traffic. Which Amazon Bedrock pricing option fits best?

- A. Free tier
- B. Provisioned throughput
- C. Spot pricing for Lambda
- D. On-demand pricing only

**Answer:** B
**Explanation:** Provisioned throughput reserves capacity for steady high-volume workloads. On-demand suits variable traffic; the others do not apply. [09 · Throughput and pricing](../notes/09-amazon-bedrock.md#throughput-and-pricing)

---

### E37. Which of the following are business metrics that can measure the value of a generative AI application? (Select TWO.)

- A. Conversion rate
- B. Perplexity
- C. Number of model parameters
- D. BLEU
- E. Customer lifetime value

**Answer:** A, E
**Explanation:** Customer lifetime value and conversion rate are business metrics. Perplexity and BLEU are model metrics; parameter count measures model size. [02 · Iteration 4](../notes/02-generative-ai-fundamentals.md#iteration-4--additions-from-exam-guide-12)

---

### E38. A developer carefully selects the system instructions, retrieved documents, conversation history and tool results that are sent to a model, so the model has the right information within its context window. What is this practice called?

- A. Feature scaling
- B. Hyperparameter tuning
- C. Context engineering
- D. Data labelling

**Answer:** C
**Explanation:** Context engineering manages everything placed in the model's context. The others are data preparation, labelling or training tasks. [15 · Context engineering](../notes/15-agentic-ai-and-new-aws-genai-services.md#context-engineering)

---

### E39. A developer wants to move an application between foundation models from different providers on Amazon Bedrock while keeping the same request and response handling code. Which Amazon Bedrock API provides one consistent format across supported models?

- A. The Converse API
- B. The InvokeModel API with provider-specific request bodies
- C. Amazon Bedrock Prompt Management
- D. Amazon Bedrock batch inference

**Answer:** A
**Explanation:** The Converse API provides a consistent request and response format across Bedrock models. The others belong to storage, compliance or speech services. [09 · Amazon Bedrock in depth](../notes/09-amazon-bedrock.md)

---

### E40. Which statement best describes a foundation model compared with a traditional ML model?

- A. It requires labelled data for every task
- B. It can only perform one task and must be trained from scratch for each use
- C. It cannot generate text
- D. It is pre-trained on large amounts of broad data and can be adapted to many tasks

**Answer:** D
**Explanation:** Foundation models are pre-trained broadly and adapted to many tasks. They are not limited to one task, can generate text, and are often pre-trained without task labels. [02 · Core concepts](../notes/02-generative-ai-fundamentals.md#core-concepts)

---

## Domain 3 · Applications of Foundation Models

### E41. A legal team wants its assistant to answer questions from thousands of internal contracts that change every week, and to cite the source documents. Which approach meets these requirements with the least ongoing effort?

- A. Increasing the temperature
- B. Retrieval Augmented Generation with Amazon Bedrock Knowledge Bases
- C. Fine-tuning the model every week
- D. Pre-training a new foundation model every week

**Answer:** B
**Explanation:** RAG retrieves current documents at query time and can cite sources, without retraining. Weekly pre-training or fine-tuning is costly; temperature does not add knowledge. [09 · Knowledge Bases](../notes/09-amazon-bedrock.md#knowledge-bases-rag)

---

### E42. A retailer wants a support model to answer in its brand's tone and use its product names, without adding long examples to every prompt. Which customisation approach fits best?

- A. Zero-shot prompting
- B. Raising temperature
- C. Fine-tuning
- D. Prompt caching

**Answer:** C
**Explanation:** Fine-tuning teaches style and terminology in the model. Zero-shot prompting may not capture brand tone; temperature and caching do not teach style. [09 · Customisation](../notes/09-amazon-bedrock.md#customisation-fine-tuning-vs-continued-pre-training)

---

### E43. A financial publisher wants its foundation model to keep up with new market vocabulary. It plans to keep training the model on large volumes of newly published, unlabelled articles. Which method is this?

- A. Negative prompting
- B. Instruction tuning
- C. Zero-shot prompting
- D. Continued pre-training

**Answer:** D
**Explanation:** Continued pre-training uses unlabelled domain text to adapt a model. Instruction tuning needs labelled pairs; the others are prompting techniques. [09](../notes/09-amazon-bedrock.md#customisation-fine-tuning-vs-continued-pre-training)

---

### E44. A foundation model gets multi-step maths problems wrong when asked only for the final answer, although it can do each calculation. Which prompting technique is most likely to help?

- A. Chain-of-thought prompting
- B. Shortening the prompt to one word
- C. System prompts that set a persona
- D. Increasing temperature

**Answer:** A
**Explanation:** Chain-of-thought asks the model to reason step by step. A persona system prompt does not add reasoning steps; higher temperature adds randomness; shorter prompts give less guidance. [05 · Prompt engineering](../notes/05-foundation-model-applications.md#prompt-engineering-32)

---

### E45. A developer needs a model to return output in an exact JSON structure. Zero-shot prompts sometimes return malformed JSON. What should the developer try first?

- A. Switch to batch inference
- B. Add few-shot examples that show the exact JSON format
- C. Increase temperature
- D. Remove the format instructions

**Answer:** B
**Explanation:** Few-shot examples show the exact format. Higher temperature makes output less predictable; removing instructions hurts; batch inference does not change format. [05](../notes/05-foundation-model-applications.md#prompt-engineering-32)

---

### E46. An image generation team wants images that never contain text or watermarks. Which prompt technique helps?

- A. Increasing temperature
- B. A negative prompt that excludes text and watermarks
- C. Increasing maximum output length
- D. Chain-of-thought prompting

**Answer:** B
**Explanation:** Negative prompts say what to avoid. The others do not exclude content. [05](../notes/05-foundation-model-applications.md#prompt-engineering-32)

---

### E47. A company wants model outputs to be more creative and varied for brainstorming. How should it adjust the inference parameters?

- A. Add stop sequences
- B. Reduce maximum output tokens
- C. Increase temperature
- D. Decrease temperature toward zero

**Answer:** C
**Explanation:** Higher temperature increases variety. Lower temperature makes output more focused; output length and stop sequences control length. [02 · Inference parameters](../notes/02-generative-ai-fundamentals.md#inference-parameters)

---

### E48. A production application needs consistent, repeatable answers to the same question. How should the team adjust temperature?

- A. Lower it toward zero
- B. Temperature has no effect on consistency
- C. Raise it toward its maximum
- D. Leave it and increase top-k

**Answer:** A
**Explanation:** Lower temperature gives more deterministic output. Higher temperature or top-k increases variety. [02](../notes/02-generative-ai-fundamentals.md#inference-parameters)

---

### E49. An application sends the same long system instructions and reference manual with every user request to a model on Amazon Bedrock, which increases latency and input token cost. Which feature can help?

- A. Raising top-k
- B. Model distillation only
- C. Batch transform
- D. Prompt caching

**Answer:** D
**Explanation:** Prompt caching reuses repeated context to reduce latency and input token cost. Top-k changes token choice, distillation is a separate model change, and batch transform is offline inference. [15 · Prompt caching](../notes/15-agentic-ai-and-new-aws-genai-services.md#prompt-caching)

---

### E50. Several teams edit prompts for an assistant often. The company wants to track prompt changes, compare versions and roll back if needed. Which Amazon Bedrock feature fits?

- A. Knowledge base chunking
- B. Prompt Management with prompt versions
- C. Guardrails word filters
- D. Provisioned throughput

**Answer:** B
**Explanation:** Prompt Management saves versions and compares variants. Word filters, chunking and provisioned throughput do not manage prompt versions. [15 · Prompt versioning and management](../notes/15-agentic-ai-and-new-aws-genai-services.md#prompt-versioning-and-management)

---

### E51. A company wants a smaller, faster and cheaper model that performs nearly as well as a large model on one specific task. Which technique fits best?

- A. Raising top-p
- B. Pre-training from scratch
- C. Model distillation
- D. Increasing context window size

**Answer:** C
**Explanation:** Distillation trains a smaller student model to imitate a larger teacher. Pre-training is expensive; context size and top-p do not shrink models. [15 · Model distillation](../notes/15-agentic-ai-and-new-aws-genai-services.md#model-distillation)

---

### E52. A team includes a few labelled examples in the prompt so the model learns the task without any change to its weights. What is this called?

- A. Continued pre-training
- B. Reinforcement learning from human feedback
- C. Domain adaptation with labelled pairs
- D. In-context learning

**Answer:** D
**Explanation:** In-context learning learns from examples in the prompt without changing weights. A changes weights; C is fine-tuning; B uses human rankings in training. [15 · In-context learning](../notes/15-agentic-ai-and-new-aws-genai-services.md#in-context-learning)

---

### E53. A company fine-tunes a model by collecting human rankings of several responses to the same prompt and training the model to prefer the higher-ranked responses. Which technique is this?

- A. RLHF (reinforcement learning from human feedback)
- B. K-means clustering
- C. Continued pre-training
- D. Data augmentation

**Answer:** A
**Explanation:** RLHF uses human rankings to train preferences. Clustering groups data, continued pre-training uses unlabelled text, and augmentation creates extra training examples. [01 · RLHF](../notes/01-ai-ml-fundamentals.md#reinforcement-learning-from-human-feedback-rlhf)

---

### E54. Which AWS service can store and search vector embeddings for a RAG application using the pgvector extension?

- A. AWS Glue
- B. Amazon RDS for PostgreSQL
- C. Amazon DynamoDB
- D. Amazon Redshift Serverless only

**Answer:** B
**Explanation:** RDS for PostgreSQL supports pgvector. DynamoDB is a key-value store; the others are not pgvector stores. [10 · Vector stores on AWS](../notes/10-vector-stores-and-genai-building-blocks.md#vector-stores-on-aws)

---

### E55. Which capability of Amazon OpenSearch Service supports storing and searching vector embeddings?

- A. Full-text spell checking only
- B. Log ingestion only
- C. k-nearest neighbour (k-NN) vector search
- D. Index lifecycle deletion

**Answer:** C
**Explanation:** OpenSearch Service provides k-NN vector search. The others are not vector search features. [10](../notes/10-vector-stores-and-genai-building-blocks.md#vector-stores-on-aws)

---

### E56. A RAG application splits documents before creating embeddings. Why does the chunking strategy matter?

- A. Chunk size and overlap affect whether each passage keeps enough context to be useful for retrieval
- B. Chunking changes the model's weights
- C. Chunking only affects billing currency
- D. Chunking encrypts the documents

**Answer:** A
**Explanation:** Chunk size and overlap affect context and retrieval quality. Chunking does not change weights, encrypt data or change currency. [09 · RAG details](../notes/09-amazon-bedrock.md#rag-details)

---

### E57. A RAG chatbot for an appliance maker often leaves out warranty details because it retrieves only two passages, while the relevant details are spread over five. What is the best adjustment?

- A. Increase temperature
- B. Remove the knowledge base
- C. Decrease the maximum output tokens
- D. Retrieve more passages for each question

**Answer:** D
**Explanation:** Retrieving more passages gives the model the missing information. Output length, temperature and removing the knowledge base do not fix missing retrieval. [09](../notes/09-amazon-bedrock.md#knowledge-bases-rag)

---

### E58. A RAG application gives poor retrieval results. The team finds that documents were embedded with one embedding model and user questions with a different one. What should it do?

- A. Use the same embedding model for documents and queries
- B. Switch to batch inference
- C. Increase the output length
- D. Increase temperature

**Answer:** A
**Explanation:** Documents and queries must use the same embedding model to share a vector space. The other settings do not fix embedding mismatch. [10](../notes/10-vector-stores-and-genai-building-blocks.md#tokens-embeddings-and-context-windows)

---

### E59. An HR assistant built on Amazon Bedrock Knowledge Bases must answer each employee using only the policy documents for that employee's country. Which feature meets this requirement?

- A. Negative prompting
- B. Increasing temperature
- C. Provisioned throughput
- D. Metadata filtering on retrieval queries

**Answer:** D
**Explanation:** Metadata filtering limits retrieval to documents matching attributes such as country. The others do not restrict retrieved documents. [09](../notes/09-amazon-bedrock.md#knowledge-bases-rag)

---

### E60. A localisation team wants an automatic score that compares machine-translated manuals with professional reference translations. Which metric is designed for this?

- A. RMSE
- B. BLEU
- C. AUC
- D. Recall

**Answer:** B
**Explanation:** BLEU compares translations with references. RMSE is for regression, recall for classification, AUC for classification ranking. [05 · Evaluating foundation models](../notes/05-foundation-model-applications.md#evaluating-foundation-models-34-general-aws-knowledge)

---

### E61. A team wants to judge qualities such as helpfulness and tone across thousands of responses, without hiring human reviewers. Which approach fits best?

- A. RMSE
- B. ROUGE only
- C. Amazon Bedrock model evaluation using a judge model (LLM-as-a-judge)
- D. A confusion matrix

**Answer:** C
**Explanation:** A judge model scores subjective qualities at scale without human reviewers. ROUGE, confusion matrices and RMSE measure other things. [15 · LLM-as-a-judge](../notes/15-agentic-ai-and-new-aws-genai-services.md#llm-as-a-judge)

---

### E62. A team evaluates a RAG application and wants to measure whether each answer is supported by the retrieved passages rather than invented. Which measure fits best?

- A. Training loss
- B. Token count
- C. Faithfulness (groundedness)
- D. Throughput

**Answer:** C
**Explanation:** Faithfulness measures whether answers are supported by retrieved sources. The others measure training, speed or size. [15 · Evaluating RAG, agents and workflows](../notes/15-agentic-ai-and-new-aws-genai-services.md#evaluating-rag-agents-and-workflows)

---

### E63. Which measure best shows whether a deployed AI agent achieves its business goal of resolving support requests?

- A. Size of the vector store
- B. Task completion rate
- C. Number of model parameters
- D. Number of prompt versions

**Answer:** B
**Explanation:** Task completion rate shows whether the agent achieves its goal. The others measure size or versions. [15](../notes/15-agentic-ai-and-new-aws-genai-services.md#evaluating-rag-agents-and-workflows)

---

### E64. A company deploys a foundation model application and later collects user ratings and corrections on responses to guide improvements. Which stage of the foundation model lifecycle is this?

- A. Data selection
- B. Pre-training
- C. Model selection
- D. Feedback

**Answer:** D
**Explanation:** Collecting user ratings after deployment is the feedback stage. The others happen before deployment. [02](../notes/02-generative-ai-fundamentals.md#core-concepts)

---

### E65. A summarisation app receives user-submitted documents. Sometimes text inside a document is followed as if it were a new instruction. Which prompt engineering practice reduces this risk?

- A. Mark where the document starts and ends with clear separators, such as XML-style tags
- B. Remove the system prompt
- C. Increase maximum output tokens
- D. Increase temperature

**Answer:** A
**Explanation:** Delimiters separate user content from instructions. Temperature, removing the system prompt and output length do not separate content. [12 · Prompt misuse](../notes/12-genai-challenges-and-risks.md#prompt-misuse)

---

## Domain 4 · Guidelines for Responsible AI

### E66. A loan approval model approves applicants from one demographic group at a much higher rate than others with similar profiles. Which responsible AI concern does this raise?

- A. Throughput
- B. Latency
- C. Fairness and bias
- D. Elasticity

**Answer:** C
**Explanation:** Unequal outcomes for similar profiles across groups is a fairness and bias problem. The others are performance characteristics. [06 · Bias and fairness](../notes/06-responsible-ai.md#bias-and-fairness)

---

### E67. Which AWS service can detect bias in training data and models and explain predictions with feature attributions?

- A. Amazon SageMaker Clarify
- B. Amazon SageMaker Model Monitor
- C. Amazon SageMaker Model Cards
- D. Amazon SageMaker Ground Truth

**Answer:** A
**Explanation:** Clarify detects bias and explains predictions. The others are speech, transcription or cost services. [06](../notes/06-responsible-ai.md#bias-and-fairness)

---

### E68. A company must document each deployed model's intended use, training data sources, evaluation results and known limitations. Which AWS feature meets this requirement?

- A. Amazon SageMaker Model Dashboard
- B. AWS AI Service Cards
- C. Amazon SageMaker Clarify
- D. Amazon SageMaker Model Cards

**Answer:** D
**Explanation:** Model Cards document intended use, data, results and limitations. The others do not document models. [06 · Transparency and explainability](../notes/06-responsible-ai.md#transparency-and-explainability)

---

### E69. Before adopting Amazon Rekognition face matching, a company wants documentation on how the service is meant to be used, where it falls short, and how AWS designed it responsibly. Which AWS resource should it consult?

- A. Amazon SageMaker Model Cards
- B. AWS AI Service Cards
- C. AWS Artifact reports
- D. Amazon SageMaker Clarify documentation

**Answer:** B
**Explanation:** AWS AI Service Cards describe intended uses, limitations and responsible AI design of AWS AI services. The others are pricing, monitoring or catalog tools. [06 · AWS AI Service Cards](../notes/06-responsible-ai.md#aws-ai-service-cards)

---

### E70. A wildlife group is building an image dataset to train a classifier. Which dataset characteristics best align with responsible AI principles?

- A. Collected from a single region only
- B. Unreviewed images scraped without checking rights
- C. Varied content, collected from trustworthy sources, with each category fairly represented
- D. As large as possible, regardless of source

**Answer:** C
**Explanation:** Diverse, reputable and balanced data supports responsible AI. Size alone, narrow sources and unreviewed scraping do not. [16 · Characteristics of datasets](../notes/16-responsible-ai-security-governance-additions.md#characteristics-of-datasets-for-responsible-ai)

---

### E71. A startup plans to train a picture-generation model on a very large collection of images gathered from websites. What should it do before training?

- A. Check that it is legally allowed to use the pictures, for example through licences
- B. Reduce the number of training epochs
- C. Train first and check rights later
- D. Increase image resolution

**Answer:** A
**Explanation:** Confirming rights or licences avoids legal risk. Resolution and epochs are technical settings; checking later is too late. [16 · Legal risks](../notes/16-responsible-ai-security-governance-additions.md#legal-risks-of-working-with-generative-ai)

---

### E72. An advertising agency uses an AI voice model to imitate a well-known presenter without the presenter's consent. Which responsible AI and legal issue does this raise?

- A. Cold starts
- B. Intellectual property and personality rights infringement
- C. Underfitting
- D. Data drift

**Answer:** B
**Explanation:** Cloning a person's voice without consent raises intellectual property and personality rights issues. The others are model or infrastructure issues. [16](../notes/16-responsible-ai-security-governance-additions.md#legal-risks-of-working-with-generative-ai)

---

### E73. A team measures a model's accuracy separately for each demographic group and finds that one group has a much higher error rate. Which technique is this?

- A. Prompt caching
- B. Token counting
- C. Batch transform
- D. Subgroup analysis

**Answer:** D
**Explanation:** Subgroup analysis compares performance across groups. The others are unrelated techniques. [16 · Detecting and monitoring bias](../notes/16-responsible-ai-security-governance-additions.md#detecting-and-monitoring-bias-trustworthiness-and-truthfulness)

---

### E74. A company chooses between a very large model and a smaller model that meets its quality needs. Which choice better reflects responsible model selection with environmental sustainability in mind?

- A. Retrain from scratch for each request
- B. Ignore energy use
- C. Always use the largest model
- D. Choose the smaller model if it satisfies the quality requirement

**Answer:** D
**Explanation:** The smallest model that meets requirements uses less energy. The others waste resources. [16 · Responsible model selection](../notes/16-responsible-ai-security-governance-additions.md#responsible-model-selection-environmental-considerations-and-sustainability)

---

### E75. A bank must explain to regulators why each loan was approved or declined. The team considers using a large language model. Which limitation of generative AI is most relevant?

- A. Inability to process numbers
- B. Lack of multilingual support
- C. Limited interpretability of how the model reaches its outputs
- D. Inability to run on AWS

**Answer:** C
**Explanation:** LLMs are hard to interpret, which conflicts with explainability requirements. They can process numbers, support many languages and run on AWS. [06 · Transparency and explainability](../notes/06-responsible-ai.md#transparency-and-explainability)

---

### E76. Which of the following support transparency of an AI model? (Select TWO.)

- A. Publishing model cards
- B. Removing licence information
- C. Documenting training data sources and known limitations
- D. Hiding the intended use
- E. Keeping all evaluation results secret

**Answer:** A, C
**Explanation:** Documenting data and limitations and publishing model cards support transparency. E, D and B reduce it. [16 · Tools and factors for transparency](../notes/16-responsible-ai-security-governance-additions.md#tools-and-factors-for-transparency)

---

### E77. An AI assistant lets users give a thumbs up or thumbs down on each answer, and shows users which sources it used. Which human-centered design principles does this apply? (Select TWO.)

- A. User-feedback mechanisms
- B. Removing explanations
- C. Increasing model size
- D. Disabling logging
- E. AI decision transparency

**Answer:** A, E
**Explanation:** Ratings are user feedback; showing sources supports decision transparency. The others do not. [16 · Human-centered design](../notes/16-responsible-ai-security-governance-additions.md#human-centered-design-for-explainable-ai)

---

### E78. A hiring platform uses AI to rank candidates. Which practice best follows responsible AI guidance?

- A. Train only on past hires without checking for bias
- B. Test the system for discrimination against protected groups and keep human review
- C. Let the AI make final decisions without review
- D. Keep the decision process secret

**Answer:** B
**Explanation:** Testing for discrimination and keeping humans involved is responsible. The others ignore bias or transparency. [06 · Responsible AI lifecycle](../notes/06-responsible-ai.md#responsible-ai-lifecycle)

---

## Domain 5 · Security, Compliance, and Governance

### E79. A compliance team needs a record of every API call made to Amazon Bedrock, including who made the call and when. Which AWS service provides this?

- A. AWS CloudTrail
- B. AWS Trusted Advisor
- C. Amazon CloudWatch metrics
- D. AWS Artifact

**Answer:** A
**Explanation:** CloudTrail records API calls. CloudWatch metrics track performance; Trusted Advisor gives recommendations; Artifact provides compliance reports. [07 · Security service details](../notes/07-security-compliance-governance.md#security-service-details)

---

### E80. A company needs to keep the inputs sent to and outputs returned by its Amazon Bedrock models for content review. Which feature fits?

- A. AWS CloudTrail event history
- B. Amazon Bedrock model evaluation
- C. Amazon Bedrock Prompt Management
- D. Model invocation logging to Amazon S3 or Amazon CloudWatch Logs

**Answer:** D
**Explanation:** Model invocation logging records prompts and responses. The others do not log model inputs and outputs. [09 · Other features and monitoring](../notes/09-amazon-bedrock.md#other-features-and-monitoring)

---

### E81. A financial company must give auditors AWS compliance reports, for example SOC and ISO reports. Which AWS service should it use?

- A. Amazon Macie
- B. Amazon Inspector
- C. AWS Artifact
- D. AWS Config

**Answer:** C
**Explanation:** Artifact provides compliance reports. Inspector scans vulnerabilities; Macie finds sensitive data; Config tracks configuration. [07](../notes/07-security-compliance-governance.md#security-service-details)

---

### E82. A security team wants ongoing checks that SageMaker AI notebook instances do not allow direct internet access, with alerts for any that do. Which AWS service fits?

- A. AWS CloudTrail
- B. AWS Config
- C. AWS Trusted Advisor
- D. Amazon Inspector

**Answer:** B
**Explanation:** Config evaluates resource configurations against rules over time. The others do not check configurations. [07](../notes/07-security-compliance-governance.md#security-service-details)

---

### E83. A company stores training data in Amazon S3 and wants to find files that contain personal data such as passport numbers. Which AWS service should it use?

- A. Amazon Macie
- B. Amazon Comprehend PII detection
- C. Amazon Inspector
- D. AWS Config

**Answer:** A
**Explanation:** Macie discovers sensitive data in S3. The others are translation, speech or cost services. [07](../notes/07-security-compliance-governance.md#security-service-details)

---

### E84. A company's security policy requires that it controls and rotates the encryption keys used for its Amazon Bedrock custom models and knowledge base data. What should it use?

- A. AWS KMS customer managed keys
- B. AWS Trusted Advisor
- C. Amazon CloudWatch
- D. AWS Artifact

**Answer:** A
**Explanation:** Customer managed KMS keys give control over key policies and rotation. The others do not manage encryption keys. [07 · Securing AI systems](../notes/07-security-compliance-governance.md#securing-ai-systems)

---

### E85. A RAG chatbot sometimes includes personal information found in the source documents. Which two actions would best lower this risk? (Select TWO.)

- A. Mask personal information in source documents before they are indexed
- B. Retrieve more documents per query
- C. Publish conversation logs publicly
- D. Configure Guardrails sensitive information filters to block personal data in responses
- E. Increase temperature

**Answer:** A, D
**Explanation:** Removing PII before indexing and filtering outputs both reduce leakage. Higher temperature, more documents and public logs increase or do not reduce risk. [16 · Hallucination detection and grounding](../notes/16-responsible-ai-security-governance-additions.md#hallucination-detection-and-grounding)

---

### E86. Users try to trick a support chatbot by entering instructions that make it ignore its system prompt. What is this attack called, and which feature helps mitigate it?

- A. Underfitting; more epochs
- B. Data drift; Model Monitor
- C. Prompt injection; Amazon Bedrock Guardrails prompt attack filters
- D. Overfitting; regularisation

**Answer:** C
**Explanation:** Injected instructions that override the system prompt are prompt injection; Guardrails can filter prompt attacks. The others are model fit or drift issues. [12 · Prompt misuse](../notes/12-genai-challenges-and-risks.md#prompt-misuse)

---

### E87. A hospital requires that patient data used by its AI system stays in a specific country. Which data governance requirement is this?

- A. Tokenization
- B. Data residency
- C. Data augmentation
- D. Prompt caching

**Answer:** B
**Explanation:** Keeping data in a specific location is data residency. The others are unrelated techniques. [07 · Governance](../notes/07-security-compliance-governance.md#governance)

---

### E88. Company policy says raw training files stored in Amazon S3 must be removed automatically six months after they are uploaded, with minimal ongoing effort. Which solution fits?

- A. Move the data to Amazon EC2 instance storage
- B. Write a script run manually each week
- C. Delete objects by hand
- D. Configure an S3 Lifecycle rule that expires objects after six months

**Answer:** D
**Explanation:** An S3 Lifecycle rule deletes objects automatically. Manual scripts and deletion need ongoing effort; EC2 storage is not durable storage for retention. [07 · Governance strategies](../notes/07-security-compliance-governance.md#governance-strategies)

---

### E89. A company uses a public third-party generative AI chatbot with no enterprise agreement. According to the Generative AI Security Scoping Matrix, which scope is this?

- A. Scope 1: Consumer app
- B. Scope 4: Fine-tuned models
- C. Scope 5: Self-trained models
- D. Scope 2: Enterprise app

**Answer:** A
**Explanation:** Using a public third-party generative AI service without an enterprise agreement is Scope 1. Scope 2 is an enterprise app with a vendor relationship; Scopes 4–5 involve fine-tuning or training models. [16 · Generative AI Security Scoping Matrix](../notes/16-responsible-ai-security-governance-additions.md#generative-ai-security-scoping-matrix)

---

### E90. A company deploys AI agents that call internal tools. It wants to manage each agent's identity and credentials, and to enforce fine-grained rules on which tools an agent may call. Which capabilities meet these requirements? (Select TWO.)

- A. Amazon Bedrock AgentCore Identity
- B. Policy in AgentCore
- C. AgentCore Gateway
- D. AgentCore Runtime
- E. Amazon Bedrock Guardrails

**Answer:** A, B
**Explanation:** AgentCore Identity manages agent identity and credentials; Policy in AgentCore enforces rules on agent actions. The others are unrelated services. [16 · Securing agents](../notes/16-responsible-ai-security-governance-additions.md#securing-agents-agentcore-identity-and-policy-in-agentcore)

## Score sheet

| Domain | Questions | Correct | Percent |
|---|---|---|---|
| 1 | E1–E18 (18) | | |
| 2 | E19–E40 (22) | | |
| 3 | E41–E65 (25) | | |
| 4 | E66–E78 (13) | | |
| 5 | E79–E90 (12) | | |
| **Total** | 90 | | |

More practice: [mock exam 2](mock-exam-2.md) · [domain drills](domain-drills.md)

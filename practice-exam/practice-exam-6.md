# Practice Test 6

50 original questions. Each question is followed directly by a collapsible **Answer** block with the correct answer and explanation. Multiple-response questions are marked **(Select TWO.)** or similar.

| Domain | Questions |
|---|---|
| Domain 1 · Fundamentals of AI and ML | 1–12 (12) |
| Domain 2 · Fundamentals of Generative AI | 13–19 (7) |
| Domain 3 · Applications of Foundation Models | 20–34 (15) |
| Domain 4 · Guidelines for Responsible AI | 35–42 (8) |
| Domain 5 · Security, Compliance and Governance | 43–50 (8) |

## Domain 1 · Fundamentals of AI and ML

1. An energy company trains a demand model that gets nearly all training examples right but performs much worse on held-out data. Which actions can help? (Select TWO.)

    - A. Train for more epochs on the same data
    - B. Remove the validation set
    - C. Add regularisation
    - D. Collect more diverse training data
    - E. Increase model complexity

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C, D

    Explanation: Regularisation and more diverse data reduce overfitting. A and E make overfitting worse; B removes the check for it. [Reducing overfitting](../section/ai-and-ml/ai-and-ml-introduction.md#reducing-overfitting)
    </details>

2. A bank deploys a fraud detection model. After several months its accuracy drops, although the application code has not changed. Investigation shows that fraudsters have changed their behaviour. What is the most likely cause?

    - A. Data drift
    - B. Overfitting during training
    - C. A labelling error in the original test set
    - D. Underfitting

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Production data changing over time is data drift. Overfitting and underfitting are training-time fit problems; a test-set labelling error would not appear only after months. [Model Monitor types](../section/sagemaker/aws-sagemaker.md#model-monitor-types)
    </details>

3. A hospital evaluates a model that screens for a rare disease. Missing a sick patient is far more costly than a false alarm. Which metric should the team prioritise?

    - A. Mean absolute error
    - B. R-squared
    - C. Precision
    - D. Recall

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Recall measures how many actual positives are found, so it matters when missed positives are costly. Precision focuses on false alarms; MAE and R-squared are regression metrics. [Evaluation metrics](../section/ai-and-ml/ai-and-ml-introduction.md#evaluation-metrics)
    </details>

4. A real estate company trains a model to predict sale prices. The team wants an error metric expressed in the same currency units as the price that penalises large errors more heavily. Which metric fits?

    - A. Area under the ROC curve
    - B. Root mean squared error (RMSE)
    - C. BLEU
    - D. F1 score

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: RMSE is in the target's units and penalises large errors. F1 and AUC are classification metrics; BLEU evaluates translation. [AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md#evaluation-metrics)
    </details>

5. A media company wants captions generated automatically for its podcast videos. Which AWS service should it choose?

    - A. Amazon Transcribe
    - B. Amazon Translate
    - C. Amazon Polly
    - D. Amazon Comprehend

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Transcribe converts speech to text, which subtitles need. Polly is text to speech; Translate changes language; Comprehend analyses text. [Transcribe](../section/aws-managed-ai-services/aws-managed-ai-services.md#amazon-transcribe)
    </details>

6. An e-learning provider wants lesson text turned into natural-sounding audio for students. Which AWS service should it choose?

    - A. Amazon Lex
    - B. Amazon Rekognition
    - C. Amazon Polly
    - D. Amazon Transcribe

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Polly converts text to speech. Transcribe does the reverse; Lex builds chatbots; Rekognition analyses images. [Polly](../section/aws-managed-ai-services/aws-managed-ai-services.md#amazon-polly)
    </details>

7. An insurance company receives thousands of scanned claim forms each day and needs the form fields and tables loaded into a database, with minimal custom development. Which AWS service fits?

    - A. Amazon Rekognition
    - B. Amazon Comprehend
    - C. Amazon Translate
    - D. Amazon Textract

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Textract extracts text, forms and tables from scanned documents. Rekognition is for image and video analysis; Comprehend analyses text; Translate translates. [Textract](../section/aws-managed-ai-services/aws-managed-ai-services.md#amazon-textract)
    </details>

8. A photo-sharing app wants uploaded pictures that contain inappropriate content to be flagged automatically. Which AWS service should it choose?

    - A. Amazon Textract
    - B. Amazon Transcribe
    - C. Amazon Rekognition
    - D. Amazon Personalize

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Rekognition content moderation detects inappropriate images. The others handle documents, audio or text. [Rekognition](../section/aws-managed-ai-services/aws-managed-ai-services.md#amazon-rekognition)
    </details>

9. A support team wants to find the main topics in thousands of customer emails and the overall sentiment of each email. Which AWS service should it use?

    - A. Amazon Comprehend
    - B. Amazon Textract
    - C. Amazon Polly
    - D. Amazon Forecast

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Comprehend provides topic modelling and sentiment analysis. Polly is speech synthesis; Forecast predicts time series; Textract extracts document text. [Comprehend](../section/aws-managed-ai-services/aws-managed-ai-services.md#amazon-comprehend)
    </details>

10. Which of the following are examples of unstructured data? (Select TWO.)

    - A. A relational table of orders
    - B. A spreadsheet of employee IDs and salaries
    - C. Customer support call recordings
    - D. Scanned handwritten letters
    - E. A CSV file of daily sales totals

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C, D

    Explanation: Audio and handwritten documents have no predefined tabular structure. E, A and B are structured tabular data. [Types of data](../section/ai-and-ml/ai-and-ml-introduction.md#types-of-data)
    </details>

11. A retailer records daily sales for each store over five years and wants to predict sales for the next quarter. What type of data is this?

    - A. Image data
    - B. Time-series data
    - C. Graph data
    - D. Unstructured text

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Values recorded over time are time-series data. The others do not fit sales over time. [AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md#types-of-data)
    </details>

12. A telecom company wants to approve or reject SIM activations while the customer waits at the counter, within a second. Which type of inferencing is required?

    - A. Batch inferencing
    - B. Offline reporting
    - C. Scheduled nightly scoring
    - D. Real-time inferencing

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: A response within a second while the customer waits needs real-time inferencing. Batch and scheduled scoring run later. [Inferencing types](../section/ai-and-ml/ai-and-ml-introduction.md#inferencing-types)
    </details>

## Domain 2 · Fundamentals of Generative AI

13. Which of the following are business metrics that can measure the value of a generative AI application? (Select TWO.)

    - A. Conversion rate
    - B. Perplexity
    - C. Number of model parameters
    - D. BLEU
    - E. Customer lifetime value

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A, E

    Explanation: Customer lifetime value and conversion rate are business metrics. Perplexity and BLEU are model metrics; parameter count measures model size. [Exam guide additions](../section/gen-ai/genai-introduction.md#exam-guide-12-additions)
    </details>

14. A developer carefully selects the system instructions, retrieved documents, conversation history and tool results that are sent to a model, so the model has the right information within its context window. What is this practice called?

    - A. Feature scaling
    - B. Hyperparameter tuning
    - C. Context engineering
    - D. Data labelling

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Context engineering manages everything placed in the model's context. The others are data preparation, labelling or training tasks. [Context engineering](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#context-engineering)
    </details>

15. A developer wants to move an application between foundation models from different providers on Amazon Bedrock while keeping the same request and response handling code. Which Amazon Bedrock API provides one consistent format across supported models?

    - A. The Converse API
    - B. The InvokeModel API with provider-specific request bodies
    - C. Amazon Bedrock Prompt Management
    - D. Amazon Bedrock batch inference

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: The Converse API provides a consistent request and response format across Bedrock models. The others belong to storage, compliance or speech services. [Amazon Bedrock](../section/gen-ai/amazon-bedrock.md)
    </details>

16. Which statement best describes a foundation model compared with a traditional ML model?

    - A. It requires labelled data for every task
    - B. It can only perform one task and must be trained from scratch for each use
    - C. It cannot generate text
    - D. It is pre-trained on large amounts of broad data and can be adapted to many tasks

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Foundation models are pre-trained broadly and adapted to many tasks. They are not limited to one task, can generate text, and are often pre-trained without task labels. [Core concepts](../section/gen-ai/genai-introduction.md#core-concepts)
    </details>

17. What does context engineering involve?

    - A. Choosing which foundation model to fine-tune
    - B. Compressing prompts to reduce token cost
    - C. Labelling data for instruction tuning
    - D. Choosing the right information to place in the model's context, such as instructions, retrieved documents, history and tool results

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Context engineering is the practice of choosing and arranging the information in the model's context, such as instructions, retrieved documents, history and tool results. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#context-engineering)
    </details>

18. Under token-based pricing, which change most directly lowers the cost of a summarisation application?

    - A. Requesting shorter summaries
    - B. Adding more examples to every prompt
    - C. Raising temperature
    - D. Increasing top-k

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: With token-based pricing, shorter outputs use fewer output tokens and so cost less. More examples add input tokens, and temperature and top-k do not change the token count. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#token-based-pricing)
    </details>

19. What does MCP provide?

    - A. A labelling workforce for training data
    - B. A pricing model for model inference
    - C. A standard way to connect agents to external tools and data
    - D. A vector database for storing embeddings

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: The Model Context Protocol (MCP) is an open standard that connects AI models and agents to external tools and data sources through a common interface. [Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#core-agentic-concepts-named-in-the-exam-guide)
    </details>

## Domain 3 · Applications of Foundation Models

20. A company wants model outputs to be more creative and varied for brainstorming. How should it adjust the inference parameters?

    - A. Add stop sequences
    - B. Reduce maximum output tokens
    - C. Increase temperature
    - D. Decrease temperature toward zero

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Higher temperature increases variety. Lower temperature makes output more focused; output length and stop sequences control length. [Inference parameters](../section/gen-ai/genai-introduction.md#inference-parameters)
    </details>

21. A production application needs consistent, repeatable answers to the same question. How should the team adjust temperature?

    - A. Lower it toward zero
    - B. Temperature has no effect on consistency
    - C. Raise it toward its maximum
    - D. Leave it and increase top-k

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Lower temperature gives more deterministic output. Higher temperature or top-k increases variety. [GenAI introduction](../section/gen-ai/genai-introduction.md#inference-parameters)
    </details>

22. An application sends the same long system instructions and reference manual with every user request to a model on Amazon Bedrock, which increases latency and input token cost. Which feature can help?

    - A. Raising top-k
    - B. Model distillation only
    - C. Batch transform
    - D. Prompt caching

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Prompt caching reuses repeated context to reduce latency and input token cost. Top-k changes token choice, distillation is a separate model change, and batch transform is offline inference. [Prompt caching](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#prompt-caching)
    </details>

23. Several teams edit prompts for an assistant often. The company wants to track prompt changes, compare versions and roll back if needed. Which Amazon Bedrock feature fits?

    - A. Knowledge base chunking
    - B. Prompt Management with prompt versions
    - C. Guardrails word filters
    - D. Provisioned throughput

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Prompt Management saves versions and compares variants. Word filters, chunking and provisioned throughput do not manage prompt versions. [Prompt versioning and management](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#prompt-versioning-and-management)
    </details>

24. A company wants a smaller, faster and cheaper model that performs nearly as well as a large model on one specific task. Which technique fits best?

    - A. Raising top-p
    - B. Pre-training from scratch
    - C. Model distillation
    - D. Increasing context window size

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Distillation trains a smaller student model to imitate a larger teacher. Pre-training is expensive; context size and top-p do not shrink models. [Model distillation](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#model-distillation)
    </details>

25. A team includes a few labelled examples in the prompt so the model learns the task without any change to its weights. What is this called?

    - A. Continued pre-training
    - B. Reinforcement learning from human feedback
    - C. Domain adaptation with labelled pairs
    - D. In-context learning

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: In-context learning learns from examples in the prompt without changing weights. A changes weights; C is fine-tuning; B uses human rankings in training. [In-context learning](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#in-context-learning)
    </details>

26. A company fine-tunes a model by collecting human rankings of several responses to the same prompt and training the model to prefer the higher-ranked responses. Which technique is this?

    - A. RLHF (reinforcement learning from human feedback)
    - B. K-means clustering
    - C. Continued pre-training
    - D. Data augmentation

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: RLHF uses human rankings to train preferences. Clustering groups data, continued pre-training uses unlabelled text, and augmentation creates extra training examples. [RLHF](../section/ai-and-ml/ai-and-ml-introduction.md#reinforcement-learning-from-human-feedback-rlhf)
    </details>

27. Which AWS service can store and search vector embeddings for a RAG application using the pgvector extension?

    - A. AWS Glue
    - B. Amazon RDS for PostgreSQL
    - C. Amazon DynamoDB
    - D. Amazon Redshift Serverless only

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: RDS for PostgreSQL supports pgvector. DynamoDB is a key-value store; the others are not pgvector stores. [Vector stores on AWS](../section/gen-ai/vector-stores-and-genai-building-blocks.md#vector-stores-on-aws)
    </details>

28. Which capability of Amazon OpenSearch Service supports storing and searching vector embeddings?

    - A. Full-text spell checking only
    - B. Log ingestion only
    - C. k-nearest neighbour (k-NN) vector search
    - D. Index lifecycle deletion

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: OpenSearch Service provides k-NN vector search. The others are not vector search features. [Vector stores and GenAI building blocks](../section/gen-ai/vector-stores-and-genai-building-blocks.md#vector-stores-on-aws)
    </details>

29. A RAG application splits documents before creating embeddings. Why does the chunking strategy matter?

    - A. Chunk size and overlap affect whether each passage keeps enough context to be useful for retrieval
    - B. Chunking changes the model's weights
    - C. Chunking only affects billing currency
    - D. Chunking encrypts the documents

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Chunk size and overlap affect context and retrieval quality. Chunking does not change weights, encrypt data or change currency. [RAG details](../section/gen-ai/amazon-bedrock.md#rag-details)
    </details>

30. A RAG chatbot for an appliance maker often leaves out warranty details because it retrieves only two passages, while the relevant details are spread over five. What is the best adjustment?

    - A. Increase temperature
    - B. Remove the knowledge base
    - C. Decrease the maximum output tokens
    - D. Retrieve more passages for each question

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Retrieving more passages gives the model the missing information. Output length, temperature and removing the knowledge base do not fix missing retrieval. [Amazon Bedrock](../section/gen-ai/amazon-bedrock.md#knowledge-bases-rag)
    </details>

31. A RAG application gives poor retrieval results. The team finds that documents were embedded with one embedding model and user questions with a different one. What should it do?

    - A. Use the same embedding model for documents and queries
    - B. Switch to batch inference
    - C. Increase the output length
    - D. Increase temperature

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Documents and queries must use the same embedding model to share a vector space. The other settings do not fix embedding mismatch. [Vector stores and GenAI building blocks](../section/gen-ai/vector-stores-and-genai-building-blocks.md#tokens-embeddings-and-context-windows)
    </details>

32. An HR assistant built on Amazon Bedrock Knowledge Bases must answer each employee using only the policy documents for that employee's country. Which feature meets this requirement?

    - A. Negative prompting
    - B. Increasing temperature
    - C. Provisioned throughput
    - D. Metadata filtering on retrieval queries

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Metadata filtering limits retrieval to documents matching attributes such as country. The others do not restrict retrieved documents. [Amazon Bedrock](../section/gen-ai/amazon-bedrock.md#knowledge-bases-rag)
    </details>

33. A localisation team wants an automatic score that compares machine-translated manuals with professional reference translations. Which metric is designed for this?

    - A. RMSE
    - B. BLEU
    - C. AUC
    - D. Recall

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: BLEU compares translations with references. RMSE is for regression, recall for classification, AUC for classification ranking. [Evaluating foundation models](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md#evaluating-foundation-models-34-general-aws-knowledge)
    </details>

34. A team wants to judge qualities such as helpfulness and tone across thousands of responses, without hiring human reviewers. Which approach fits best?

    - A. RMSE
    - B. ROUGE only
    - C. Amazon Bedrock model evaluation using a judge model (LLM-as-a-judge)
    - D. A confusion matrix

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: A judge model scores subjective qualities at scale without human reviewers. ROUGE, confusion matrices and RMSE measure other things. [LLM-as-a-judge](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#llm-as-a-judge)
    </details>

## Domain 4 · Guidelines for Responsible AI

35. A team measures a model's accuracy separately for each demographic group and finds that one group has a much higher error rate. Which technique is this?

    - A. Prompt caching
    - B. Token counting
    - C. Batch transform
    - D. Subgroup analysis

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Subgroup analysis compares performance across groups. The others are unrelated techniques. [Detecting and monitoring bias](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#detecting-and-monitoring-bias-trustworthiness-and-truthfulness)
    </details>

36. A company chooses between a very large model and a smaller model that meets its quality needs. Which choice better reflects responsible model selection with environmental sustainability in mind?

    - A. Retrain from scratch for each request
    - B. Ignore energy use
    - C. Always use the largest model
    - D. Choose the smaller model if it satisfies the quality requirement

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: The smallest model that meets requirements uses less energy. The others waste resources. [Responsible model selection](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#responsible-model-selection-environmental-considerations-and-sustainability)
    </details>

37. A bank must explain to regulators why each loan was approved or declined. The team considers using a large language model. Which limitation of generative AI is most relevant?

    - A. Inability to process numbers
    - B. Lack of multilingual support
    - C. Limited interpretability of how the model reaches its outputs
    - D. Inability to run on AWS

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: LLMs are hard to interpret, which conflicts with explainability requirements. They can process numbers, support many languages and run on AWS. [Transparency and explainability](../section/ai-challenges-and-responsibilities/responsible-ai.md#transparency-and-explainability)
    </details>

38. Which of the following support transparency of an AI model? (Select TWO.)

    - A. Publishing model cards
    - B. Removing licence information
    - C. Documenting training data sources and known limitations
    - D. Hiding the intended use
    - E. Keeping all evaluation results secret

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A, C

    Explanation: Documenting data and limitations and publishing model cards support transparency. E, D and B reduce it. [Tools and factors for transparency](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#tools-and-factors-for-transparency)
    </details>

39. An AI assistant lets users give a thumbs up or thumbs down on each answer, and shows users which sources it used. Which human-centered design principles does this apply? (Select TWO.)

    - A. User-feedback mechanisms
    - B. Removing explanations
    - C. Increasing model size
    - D. Disabling logging
    - E. AI decision transparency

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A, E

    Explanation: Ratings are user feedback; showing sources supports decision transparency. The others do not. [Human-centered design](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#human-centered-design-for-explainable-ai)
    </details>

40. A hiring platform uses AI to rank candidates. Which practice best follows responsible AI guidance?

    - A. Train only on past hires without checking for bias
    - B. Test the system for discrimination against protected groups and keep human review
    - C. Let the AI make final decisions without review
    - D. Keep the decision process secret

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Testing for discrimination and keeping humans involved is responsible. The others ignore bias or transparency. [Responsible AI lifecycle](../section/ai-challenges-and-responsibilities/responsible-ai.md#responsible-ai-lifecycle)
    </details>

41. Which feature of responsible AI is about serving people with different abilities and backgrounds?

    - A. Inclusivity
    - B. Robustness
    - C. Veracity
    - D. Safety

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Inclusivity means an AI system should work well for people of different backgrounds, languages, abilities and needs. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#features-of-responsible-ai)
    </details>

42. Which consideration is part of responsible model selection?

    - A. Only the lowest price per token
    - B. Environmental impact and sustainability
    - C. Only the largest context window available
    - D. Only the popularity of the model provider

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Responsible model selection considers environmental impact and sustainability, for example by choosing the smallest model that meets the quality requirement. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#responsible-model-selection-environmental-considerations-and-sustainability)
    </details>

## Domain 5 · Security, Compliance and Governance

43. A RAG chatbot sometimes includes personal information found in the source documents. Which two actions would best lower this risk? (Select TWO.)

    - A. Mask personal information in source documents before they are indexed
    - B. Retrieve more documents per query
    - C. Publish conversation logs publicly
    - D. Configure Guardrails sensitive information filters to block personal data in responses
    - E. Increase temperature

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A, D

    Explanation: Removing PII before indexing and filtering outputs both reduce leakage. Higher temperature, more documents and public logs increase or do not reduce risk. [Hallucination detection and grounding](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#hallucination-detection-and-grounding)
    </details>

44. Users try to trick a support chatbot by entering instructions that make it ignore its system prompt. What is this attack called, and which feature helps mitigate it?

    - A. Underfitting; more epochs
    - B. Data drift; Model Monitor
    - C. Prompt injection; Amazon Bedrock Guardrails prompt attack filters
    - D. Overfitting; regularisation

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Injected instructions that override the system prompt are prompt injection; Guardrails can filter prompt attacks. The others are model fit or drift issues. [Prompt misuse](../section/ai-challenges-and-responsibilities/genai-challenges.md#prompt-misuse)
    </details>

45. A hospital requires that patient data used by its AI system stays in a specific country. Which data governance requirement is this?

    - A. Tokenization
    - B. Data residency
    - C. Data augmentation
    - D. Prompt caching

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Keeping data in a specific location is data residency. The others are unrelated techniques. [Governance](../section/aws-security-services/security-compliance-and-governance.md#governance)
    </details>

46. Company policy says raw training files stored in Amazon S3 must be removed automatically six months after they are uploaded, with minimal ongoing effort. Which solution fits?

    - A. Move the data to Amazon EC2 instance storage
    - B. Write a script run manually each week
    - C. Delete objects by hand
    - D. Configure an S3 Lifecycle rule that expires objects after six months

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: An S3 Lifecycle rule deletes objects automatically. Manual scripts and deletion need ongoing effort; EC2 storage is not durable storage for retention. [Governance strategies](../section/aws-security-services/security-compliance-and-governance.md#governance-strategies)
    </details>

47. A company uses a public third-party generative AI chatbot with no enterprise agreement. According to the Generative AI Security Scoping Matrix, which scope is this?

    - A. Scope 1: Consumer app
    - B. Scope 4: Fine-tuned models
    - C. Scope 5: Self-trained models
    - D. Scope 2: Enterprise app

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Using a public third-party generative AI service without an enterprise agreement is Scope 1. Scope 2 is an enterprise app with a vendor relationship; Scopes 4–5 involve fine-tuning or training models. [Generative AI Security Scoping Matrix](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#generative-ai-security-scoping-matrix)
    </details>

48. A company deploys AI agents that call internal tools. It wants to manage each agent's identity and credentials, and to enforce fine-grained rules on which tools an agent may call. Which capabilities meet these requirements? (Select TWO.)

    - A. Amazon Bedrock AgentCore Identity
    - B. Policy in AgentCore
    - C. AgentCore Gateway
    - D. AgentCore Runtime
    - E. Amazon Bedrock Guardrails

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A, B

    Explanation: AgentCore Identity manages agent identity and credentials; Policy in AgentCore enforces rules on agent actions. The others are unrelated services. [Securing agents](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#securing-agents-agentcore-identity-and-policy-in-agentcore)
    </details>

49. Which capability manages identity and access for AI agents in Amazon Bedrock AgentCore?

    - A. AgentCore Gateway
    - B. Policy in AgentCore
    - C. AgentCore Runtime
    - D. AgentCore Identity

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Amazon Bedrock AgentCore Identity manages identity and credentials for AI agents. Policy in AgentCore controls what an agent may do. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#securing-agents-agentcore-identity-and-policy-in-agentcore)
    </details>

50. Which capability applies deterministic rules to limit what an agent can do?

    - A. Policy in AgentCore
    - B. AgentCore Identity
    - C. AgentCore Memory
    - D. Amazon Bedrock Guardrails

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Policy in AgentCore applies deterministic, fine-grained rules to limit the actions and tools an agent can use. [Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#securing-agents-agentcore-identity-and-policy-in-agentcore)
    </details>

---

Back to the [practice test list](tests.md) · [README](../README.md)

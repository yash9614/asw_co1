# Practice Questions (AIF-C01 style)

100 original practice questions written for this repo, not exam dumps. Each question is followed directly by its answer and explanation. Review links point to the notes. Questions are grouped by domain; Q1–Q40 are the original set and Q41–Q100 are new.

| Section | Questions |
|---|---|
| [Domain 1 · AI and ML fundamentals](#domain-1--ai-and-ml-fundamentals) | Q1–Q12, Q41–Q48 (20) |
| [Domain 2 · Generative AI fundamentals](#domain-2--generative-ai-fundamentals) | Q13–Q20, Q49–Q64 (24) |
| [Domain 3 · Foundation model applications](#domain-3--foundation-model-applications) | Q21–Q29, Q65–Q83 (28) |
| [Domain 4 · Responsible AI](#domain-4--responsible-ai) | Q30–Q34, Q84–Q92 (14) |
| [Domain 5 · Security, compliance and governance](#domain-5--security-compliance-and-governance) | Q35–Q40, Q93–Q100 (14) |

## Domain 1 · AI and ML fundamentals

### Q1. Which option correctly orders the terms from broadest to narrowest?

- A. AI → deep learning → ML
- B. ML → AI → deep learning
- C. Deep learning → ML → AI
- D. AI → ML → deep learning

**Answer:** D
**Explanation:** AI contains ML, and ML contains deep learning. [01](../notes/01-ai-ml-fundamentals.md#key-terms)

---

### Q2. A retailer wants to group customers by purchasing behaviour without predefined labels. Which learning type fits?

- A. Unsupervised clustering
- B. Supervised classification
- C. Reinforcement learning
- D. Regression

**Answer:** A
**Explanation:** Grouping unlabeled data by similarity is clustering. Classification and regression need labels, and reinforcement learning learns from rewards. [01](../notes/01-ai-ml-fundamentals.md#learning-types)

---

### Q3. A model predicts house prices. Which metric measures the average absolute error?

- A. F1
- B. MAE
- C. AUC
- D. Accuracy

**Answer:** B
**Explanation:** MAE is the average absolute error; accuracy, F1 and AUC are classification metrics. Accuracy, F1 and AUC are classification metrics. [01](../notes/01-ai-ml-fundamentals.md#evaluation-metrics)

---

### Q4. A model scores 99% on training data but 70% on new data. What is the most likely issue?

- A. Data leakage in test set only
- B. Underfitting
- C. Overfitting
- D. High bias

**Answer:** C
**Explanation:** Great training performance with poor generalisation is overfitting (high variance). Underfitting and high bias mean the model is too simple and performs poorly even on training data.

---

### Q5. Which dataset split is used to tune hyperparameters?

- A. Production
- B. Test
- C. Training
- D. Validation

**Answer:** D
**Explanation:** Validation data tunes hyperparameters; test data is for final evaluation. The training split fits the model parameters.

---

### Q6. A fraud team needs predictions on each transaction within milliseconds. Which inference type fits?

- A. Real-time
- B. Offline reporting
- C. Scheduled ETL
- D. Batch

**Answer:** A
**Explanation:** Real-time inference serves low-latency predictions. Batch inference processes large amounts of data offline, so it is not suited to millisecond responses.

---

### Q7. A company wants to calculate sales tax, which follows a fixed formula. What is the best approach?

- A. Train a regression model
- B. Use clustering
- C. Use rule-based logic
- D. Use a foundation model

**Answer:** C
**Explanation:** Fixed rules do not need ML. Regression, clustering and foundation models would add cost and uncertainty without improving an exact calculation.

---

### Q8. Which technique lets a model learn from data by creating its own labels, as BERT does by predicting masked words?

- A. Supervised regression
- B. Self-supervised learning
- C. Reinforcement learning
- D. Clustering

**Answer:** B
**Explanation:** Self-supervised learning creates labels from the data itself. Supervised regression needs labelled targets, reinforcement learning learns from rewards, and clustering groups similar records.

---

### Q9. Which SageMaker feature helps business analysts build ML models without code?

- A. SageMaker Role Manager
- B. SageMaker Canvas
- C. SageMaker Ground Truth
- D. SageMaker Pipelines

**Answer:** B
**Explanation:** SageMaker Canvas is no-code ML. Role Manager manages permissions, Ground Truth labels data, and Pipelines automates ML workflows. [03](../notes/03-sagemaker.md)

---

### Q10. Which SageMaker inference option is best for large payloads up to 1 GB with processing times up to an hour, with near real-time needs?

- A. Serverless
- B. Real-time
- C. Batch transform
- D. Asynchronous

**Answer:** D
**Explanation:** Asynchronous inference supports large payloads and long processing. Real-time endpoints have smaller payload and timeout limits, and batch transform is for offline jobs.

---

### Q11. Which service monitors deployed models for data drift and model quality drift?

- A. Amazon Textract
- B. SageMaker Data Wrangler
- C. SageMaker Model Monitor
- D. Amazon Polly

**Answer:** C
**Explanation:** Model Monitor tracks data quality, model quality, bias and feature attribution drift. Textract extracts text from documents, Data Wrangler prepares data, and Polly converts text to speech.

---

### Q12. Out of 100 predictions: TP = 40, FP = 10, FN = 20, TN = 30. What is recall?

- A. 0.67
- B. 0.80
- C. 0.57
- D. 0.70

**Answer:** A
**Explanation:** Recall = TP/(TP+FN) = 40/60 ≈ 0.67. Precision would be TP/(TP+FP) = 40/50 = 0.80.

---

### Q41. An online grocery company wants to predict whether each customer will stop ordering in the next three months. It has years of order history labelled with whether each customer later left. Which type of problem is this?

- A. Clustering
- B. Regression
- C. Dimensionality reduction
- D. Binary classification

**Answer:** D
**Explanation:** The target is one of two categories (will leave or will stay), predicted from labelled history, so this is binary classification. Regression predicts a continuous number, clustering finds groups without labels, and dimensionality reduction reduces the number of features. ([01](../notes/01-ai-ml-fundamentals.md#learning-types))

---

### Q42. A manufacturer collects temperature and vibration readings from machines every minute and wants to forecast next week's readings to plan maintenance. Which type of data is this?

- A. Unstructured text data
- B. Graph data
- C. Time-series data
- D. Image data

**Answer:** C
**Explanation:** Measurements recorded in time order and used to forecast future values are time-series data. The readings are numeric, not images or free text, and graph data describes relationships between entities. ([01](../notes/01-ai-ml-fundamentals.md#types-of-data))

---

### Q43. A data science team wants to start a computer vision project quickly by using a model that someone else has already trained, then adapting it to the team's own images. Which SageMaker capability is designed for this?

- A. SageMaker Model Monitor
- B. SageMaker JumpStart
- C. SageMaker Data Wrangler
- D. SageMaker Ground Truth

**Answer:** B
**Explanation:** SageMaker JumpStart offers pre-trained models and solution templates that teams can deploy or fine-tune. Ground Truth labels data, Model Monitor watches deployed models for drift, and Data Wrangler prepares and transforms data. ([03](../notes/03-sagemaker.md#tools-suite))

---

### Q44. A company has 200,000 product photos and needs them labelled with product categories by human workers before training an image classifier. Which SageMaker feature should it use?

- A. SageMaker Ground Truth
- B. SageMaker Canvas
- C. SageMaker Clarify
- D. SageMaker Feature Store

**Answer:** A
**Explanation:** SageMaker Ground Truth builds labelled datasets with human labellers. Feature Store stores and reuses features, Clarify detects bias and explains predictions, and Canvas lets business users build models without code. ([03](../notes/03-sagemaker.md#tools-suite))

---

### Q45. Several teams at a bank keep recomputing the same customer features, such as average monthly spend, and get slightly different results. Which SageMaker feature lets them store, share and reuse features consistently for training and inference?

- A. Amazon Rekognition
- B. SageMaker Automatic Model Tuning
- C. SageMaker Experiments
- D. SageMaker Feature Store

**Answer:** D
**Explanation:** SageMaker Feature Store is a central repository for features that can be reused across teams for both training and inference. Automatic Model Tuning searches hyperparameter values, Experiments organises training runs, and Rekognition analyses images. ([03](../notes/03-sagemaker.md#feature-store-details))

---

### Q46. An ML team wants to try every combination of a small set of hyperparameter values and pick the combination with the best validation score. Which tuning strategy is this?

- A. Early stopping
- B. Grid search
- C. Random search
- D. Data augmentation

**Answer:** B
**Explanation:** Grid search evaluates every combination in the specified grid. Random search samples combinations instead, early stopping ends training when validation performance stops improving, and data augmentation creates varied training examples. ([01](../notes/01-ai-ml-fundamentals.md#hyperparameters))

---

### Q47. A streaming company tests a new recommendation model. Which TWO of these measures reflect business impact rather than predictive quality? (Select TWO.)

- A. Customer satisfaction score
- B. F1 score
- C. Precision
- D. Area under the ROC curve
- E. Revenue per user

**Answer:** A, E
**Explanation:** Customer satisfaction and revenue per user measure business outcomes. Precision, AUC and F1 measure how well the model predicts and are model performance metrics. ([01](../notes/01-ai-ml-fundamentals.md#iteration-4--additions-from-exam-guide-12))

---

### Q48. An e-commerce company wants to show each shopper products that similar shoppers also viewed. Which type of ML system is this?

- A. Recommendation system
- B. Forecasting
- C. Anomaly detection
- D. Speech recognition

**Answer:** A
**Explanation:** Suggesting items based on the behaviour of similar users is a recommendation task (Amazon Personalize is the AWS service for it). Anomaly detection finds unusual records, forecasting predicts future values, and speech recognition turns audio into text. ([01](../notes/01-ai-ml-fundamentals.md#iteration-4--additions-from-exam-guide-12))

---

## Domain 2 · Generative AI fundamentals

### Q13. Why can the same prompt produce different answers from an LLM?

- A. The model retrains each time
- B. Next tokens are sampled from a probability distribution
- C. The prompt changes automatically
- D. The model stores previous answers

**Answer:** B
**Explanation:** Token sampling makes generation non-deterministic. The model weights stay fixed; variation comes from sampling. [02](../notes/02-generative-ai-fundamentals.md)

---

### Q14. Which parameter most directly controls randomness of generated output?

- A. Stop sequence
- B. Max tokens only
- C. Batch size
- D. Temperature

**Answer:** D
**Explanation:** Temperature controls randomness. Stop sequences end generation, and max tokens limits length.

---

### Q15. A company wants to build a generative AI chatbot using foundation models from several providers through an API, without managing infrastructure. Which service fits?

- A. Amazon Bedrock
- B. Amazon Rekognition
- C. AWS Glue
- D. Amazon Forecast

**Answer:** A
**Explanation:** Bedrock provides managed access to foundation models via API. Rekognition analyses images, Glue is data integration, and Forecast predicts time series.

---

### Q16. Employees want conversational answers from internal documents, respecting their access permissions. Which service fits best?

- A. Amazon Q Developer
- B. Amazon Polly
- C. Amazon Q Business
- D. Amazon Translate

**Answer:** C
**Explanation:** Amazon Q Business answers from enterprise data respecting permissions. Q Developer helps developers with code, while Polly and Translate handle speech and translation.

---

### Q17. Which statement about hallucinations is correct?

- A. They occur only in image models
- B. They are always caused by low temperature
- C. They are the same as latency
- D. They are plausible but incorrect outputs

**Answer:** D
**Explanation:** Hallucinations are plausible but incorrect outputs. Hallucinations can occur in text models and are not the same as latency.

---

### Q18. Which model family generates images by learning to reverse a process of adding noise?

- A. Linear regression
- B. Diffusion models
- C. K-means
- D. Decision trees

**Answer:** B
**Explanation:** Diffusion models denoise from random noise. Linear regression, k-means and decision trees are traditional ML models.

---

### Q19. Which factor does **not** influence prompt latency, according to the course notes?

- A. Number of output tokens
- B. Model size
- C. Temperature
- D. Number of input tokens

**Answer:** C
**Explanation:** The notes state latency is not influenced by temperature, top-p or top-k. Latency depends on model size and the number of input and output tokens.

---

### Q20. Which AWS offering is a no-code playground for experimenting with generative AI apps?

- A. PartyRock
- B. Amazon Kendra
- C. Amazon Textract
- D. AWS Artifact

**Answer:** A
**Explanation:** PartyRock is a no-code generative AI playground. Kendra is enterprise search, Textract extracts document text, and Artifact provides compliance reports.

---

### Q49. A developer builds a question-answering app and wants the model to consider only a small set of the most likely next tokens at each step. Which inference parameter directly limits how many candidate tokens are considered?

- A. Temperature
- B. Top-k
- C. Max tokens
- D. Stop sequence

**Answer:** B
**Explanation:** Top-k keeps only the k most probable tokens as candidates for the next token. Temperature scales the probabilities, max tokens limits response length, and a stop sequence ends generation. ([02](../notes/02-generative-ai-fundamentals.md#inference-parameters))

---

### Q50. A company runs a Bedrock application that sends the same long product catalogue at the start of thousands of requests every day. Which feature can reuse the processed catalogue across requests to lower latency and input cost?

- A. Prompt caching
- B. Provisioned Throughput
- C. Batch inference
- D. Model distillation

**Answer:** A
**Explanation:** Prompt caching reuses the processed prefix of repeated prompts, which reduces latency and the cost of repeated input tokens. Distillation creates a smaller model, batch inference processes large jobs offline, and Provisioned Throughput reserves capacity. ([15](../notes/15-agentic-ai-and-new-aws-genai-services.md#prompt-caching))

---

### Q51. A media company wants one Amazon-built model family, available through Amazon Bedrock, that can handle text, images, video and audio. Which family should it evaluate?

- A. Amazon Kendra
- B. Amazon Lex
- C. Amazon Nova
- D. Amazon Titan Image Generator

**Answer:** C
**Explanation:** Amazon Nova models, built by Amazon and offered through Bedrock, cover text, image, video and speech tasks. Kendra is enterprise search and Lex builds conversational bots; neither is a foundation model family. ([15](../notes/15-agentic-ai-and-new-aws-genai-services.md#amazon-nova))

---

### Q52. A startup wants developers to build AI agents in code with an open-source SDK that supports multiple models and tools. Which AWS offering fits?

- A. Amazon Q Business
- B. PartyRock
- C. Amazon Polly
- D. Strands Agents

**Answer:** D
**Explanation:** Strands Agents is an open-source toolkit that developers use to write AI agents in code. Q Business is an enterprise assistant, PartyRock is a no-code playground, and Polly converts text to speech. ([15](../notes/15-agentic-ai-and-new-aws-genai-services.md#aws-services-for-agentic-and-generative-ai-guide-12))

---

### Q53. A company wants office staff to analyse spreadsheets, create charts and carry out everyday work tasks by typing requests in plain language in a single assistant. Which AWS service fits best?

- A. Amazon Textract
- B. AWS Glue
- C. Amazon Quick
- D. Amazon Translate

**Answer:** C
**Explanation:** Amazon Quick is an AI-powered assistant for work that answers questions, analyses data and automates tasks. Textract extracts text from documents, Translate translates text, and Glue is a data integration service. ([15](../notes/15-agentic-ai-and-new-aws-genai-services.md#amazon-quick-and-amazon-q))

---

### Q54. A bank wants to modernise its mainframe applications and move them to the cloud with AI assistance. Which AWS service is designed for this kind of migration and modernisation?

- A. AWS Transform
- B. Amazon Rekognition
- C. Amazon Personalize
- D. Amazon Kendra

**Answer:** A
**Explanation:** AWS Transform uses AI to help modernise workloads such as mainframe, VMware and .NET applications. Personalize recommends items, Rekognition analyses images, and Kendra provides enterprise search. ([15](../notes/15-agentic-ai-and-new-aws-genai-services.md#aws-transform))

---

### Q55. A developer wants an AI agent to connect to many external tools and data sources through one open, standard protocol instead of writing a separate integration for each tool. What provides this?

- A. Provisioned Throughput
- B. A negative prompt
- C. A stop sequence
- D. Model Context Protocol (MCP)

**Answer:** D
**Explanation:** MCP is an open standard that lets models and agents connect to tools and data sources in a uniform way. Stop sequences and negative prompts control generated output, and Provisioned Throughput is a Bedrock pricing option. ([15](../notes/15-agentic-ai-and-new-aws-genai-services.md#core-agentic-concepts-named-in-the-exam-guide))

---

### Q56. A retailer evaluates its generative AI shopping assistant. Which TWO of these measures show business value rather than output quality? (Select TWO.)

- A. Perplexity
- B. ROUGE score
- C. Conversion rate
- D. BERTScore
- E. Average handle time of customer chats

**Answer:** C, E
**Explanation:** Conversion rate and average handle time measure business impact. Perplexity, ROUGE and BERTScore measure model output quality. ([15](../notes/15-agentic-ai-and-new-aws-genai-services.md#why-aws-for-generative-ai))

---

### Q57. An app sends a long conversation history plus a large document to a model, and the model returns an error saying the input is too long. Which limit has been exceeded?

- A. The number of stop sequences
- B. The context window
- C. The temperature range
- D. The batch size

**Answer:** B
**Explanation:** The context window is the maximum number of tokens a model can consider in one request, including input and output. Batch size, temperature and stop sequences do not set this limit. ([10](../notes/10-vector-stores-and-genai-building-blocks.md#tokens-embeddings-and-context-windows))

---

### Q58. A company processes 2 million archived support tickets through a foundation model overnight to produce summaries. No user is waiting for the results, and the company wants a lower price than on-demand. Which Amazon Bedrock option fits?

- A. Real-time inference endpoints
- B. Provisioned Throughput
- C. Batch inference
- D. PartyRock

**Answer:** C
**Explanation:** Bedrock batch inference processes large volumes of requests offline at a discounted price. Provisioned Throughput reserves capacity for steady real-time traffic, real-time endpoints serve interactive requests, and PartyRock is a playground. ([09](../notes/09-amazon-bedrock.md#throughput-and-pricing))

---

### Q59. Which TWO of the following are drawbacks a team should plan for when using generative AI? (Select TWO.)

- A. It can produce toxic or biased content
- B. It always gives the same answer for the same prompt
- C. It needs no data at all
- D. It cannot generate text
- E. It can produce output that infringes copyright

**Answer:** A, E
**Explanation:** Generative AI can produce toxic or biased content and output that copies protected material. Its output is non-deterministic, it is trained on large amounts of data, and generating text is one of its main capabilities. ([02](../notes/02-generative-ai-fundamentals.md#capabilities-and-limitations))

---

### Q60. A developer wants a coding assistant that explains unfamiliar code, suggests fixes and helps upgrade applications inside the IDE. Which Amazon Q product is designed for developers?

- A. Amazon Q Business
- B. Amazon Comprehend
- C. Amazon QuickSight
- D. Amazon Q Developer

**Answer:** D
**Explanation:** Amazon Q Developer helps developers write, explain, debug and upgrade code. Q Business answers questions from company data, QuickSight is business intelligence, and Comprehend analyses text. ([02](../notes/02-generative-ai-fundamentals.md#amazon-q-developer))

---

### Q61. A company wants to run a small language model on factory devices with limited memory, where sending data to the cloud is not possible. Which statement best explains why a small language model fits?

- A. Small language models need less compute and memory, which suits edge devices
- B. Small language models can only run on GPUs in the cloud
- C. Small language models cannot run outside the cloud
- D. Small language models always outperform large ones

**Answer:** A
**Explanation:** Small language models need less compute and memory, so they can run on edge devices. They are not always more accurate than large models, they are trained on data, and they can run locally. ([01](../notes/01-ai-ml-fundamentals.md#small-vs-large-language-models-slide-edge-inferencing))

---

### Q62. A mobile app wants to generate product descriptions and also create matching product images from text. Which capability of generative AI is being used?

- A. Regression
- B. Multimodal generation
- C. Clustering of customers
- D. Classification of images

**Answer:** B
**Explanation:** Generating different types of content, such as text and images, is multimodal generative AI. Regression, classification and clustering are traditional ML tasks. ([02](../notes/02-generative-ai-fundamentals.md#core-concepts))

---

### Q63. A company compares foundation models for its app. Which of the following are factors to consider when choosing a model on Amazon Bedrock? (Select TWO.)

- A. Cost and supported languages
- B. The name of the IAM user
- C. The number of S3 buckets in the account
- D. The colour of the AWS console theme
- E. Model size and latency

**Answer:** A, E
**Explanation:** Model choice depends on factors such as size, latency, cost, supported languages, modality and accuracy for the task. Console themes, bucket counts and user names are unrelated. ([09](../notes/09-amazon-bedrock.md#model-choice-factors))

---

### Q64. An agent keeps track of the current conversation so it can refer back to what the user said earlier in the same session, but forgets it when the session ends. Which type of memory is this?

- A. Model weights
- B. Short-term memory
- C. A vector database index
- D. Long-term memory

**Answer:** B
**Explanation:** Short-term memory holds context within a session, while long-term memory keeps information across sessions. A vector index stores embeddings, and model weights are learned parameters. ([15](../notes/15-agentic-ai-and-new-aws-genai-services.md#core-agentic-concepts-named-in-the-exam-guide))

---

## Domain 3 · Foundation model applications

### Q21. A prompt includes three examples of input and desired output. Which technique is this?

- A. Zero-shot
- B. Negative prompting
- C. Fine-tuning
- D. Few-shot

**Answer:** D
**Explanation:** A few examples means few-shot prompting. Zero-shot gives no examples, negative prompting says what to avoid, and fine-tuning changes model weights. [05](../notes/05-foundation-model-applications.md)

---

### Q22. A prompt says "Think through the problem step by step." Which technique is this?

- A. Embedding
- B. One-shot
- C. Chain-of-thought
- D. Zero-shot

**Answer:** C
**Explanation:** Step-by-step reasoning is chain-of-thought. Embeddings are numeric vectors, and one-shot and zero-shot refer to the number of examples.

---

### Q23. A support bot must answer using the latest product manuals stored in S3, with citations, without retraining the model. What is the best approach?

- A. Fine-tune on old manuals
- B. Retrieval Augmented Generation
- C. Continued pre-training
- D. Increase temperature

**Answer:** B
**Explanation:** RAG retrieves current documents without retraining. Fine-tuning and continued pre-training change the model and would need retraining when manuals change.

---

### Q24. A company wants the model to consistently write in its brand voice and has thousands of labelled examples. Which approach fits best?

- A. Fine-tuning
- B. Zero-shot prompting only
- C. Lowering max tokens
- D. Batch inference

**Answer:** A
**Explanation:** Fine-tuning on labelled examples adapts style and behaviour. Prompting alone is less consistent for style, and max tokens and batch inference do not change style.

---

### Q25. Which metric is commonly used to evaluate machine translation quality?

- A. RMSE
- B. BLEU
- C. Recall only
- D. Silhouette score

**Answer:** B
**Explanation:** BLEU evaluates translation. RMSE is for regression, recall for classification, and the silhouette score for clustering.

---

### Q26. Which metric is commonly used to evaluate summarisation?

- A. Accuracy
- B. AUC
- C. ROUGE
- D. MAE

**Answer:** C
**Explanation:** ROUGE evaluates summarisation. Accuracy and AUC are classification metrics, and MAE is a regression metric.

---

### Q27. Which prompt component tells the model what **not** to include?

- A. Input data
- B. Context
- C. Stop sequence
- D. Negative prompt

**Answer:** D
**Explanation:** Negative prompts specify what to avoid. Input data and context provide information, and a stop sequence ends generation.

---

### Q28. Which prompt component describes the audience, such as "for 10th grade students"?

- A. Context
- B. Output indicator
- C. Negative prompt
- D. Token

**Answer:** A
**Explanation:** Context gives background such as the audience. The output indicator describes the desired output format.

---

### Q29. Which evaluation method uses people to rate outputs for helpfulness and safety?

- A. Human evaluation
- B. Hyperparameter tuning
- C. Cross-validation
- D. Confusion matrix only

**Answer:** A
**Explanation:** Human evaluation rates outputs subjectively. Tuning and cross-validation are automated procedures, and a confusion matrix counts prediction outcomes.

---

### Q65. A travel company wants its chatbot to answer questions about flight schedules that change every hour, without retraining or fine-tuning the model. Which approach fits best?

- A. Continued pre-training
- B. Increasing temperature
- C. Instruction fine-tuning
- D. Retrieval Augmented Generation from the live schedule data

**Answer:** D
**Explanation:** RAG adds current data to the prompt at query time, so answers stay up to date without changing the model. Continued pre-training and fine-tuning change model weights and need retraining when data changes, and temperature only affects randomness. ([05](../notes/05-foundation-model-applications.md#customisation-options-general-aws-knowledge))

---

### Q66. A Bedrock Knowledge Bases application retrieves passages but often returns passages that are similar in wording yet about the wrong product. Which change is most likely to improve retrieval relevance?

- A. Increase the temperature
- B. Use metadata filtering on the product field
- C. Remove the embedding model
- D. Lower max tokens

**Answer:** B
**Explanation:** Metadata filtering restricts retrieval to chunks whose metadata, such as product, matches, which removes irrelevant passages. Temperature and max tokens affect generation, not retrieval, and embeddings are required for vector search. ([09](../notes/09-amazon-bedrock.md#rag-details))

---

### Q67. A team sets up Amazon Bedrock Knowledge Bases and must choose where to store the document embeddings. Which of the following can serve as vector stores for this? (Select TWO.)

- A. Amazon OpenSearch Serverless
- B. Amazon Transcribe
- C. Amazon Aurora PostgreSQL with pgvector
- D. Amazon Polly
- E. AWS CloudTrail

**Answer:** A, C
**Explanation:** OpenSearch Serverless and Aurora PostgreSQL with pgvector can store and search vector embeddings. Polly, CloudTrail and Transcribe are not vector stores. ([10](../notes/10-vector-stores-and-genai-building-blocks.md#iteration-4--bedrock-knowledge-bases-vector-stores))

---

### Q68. An insurance assistant on Amazon Bedrock must complete tasks such as "check my claim status" and "update my address" by calling internal APIs. Which Bedrock feature lets the model plan the steps and call those APIs?

- A. Batch inference
- B. Model evaluation jobs
- C. Amazon Bedrock Agents
- D. Amazon Bedrock Guardrails

**Answer:** C
**Explanation:** Bedrock Agents use a foundation model to break a request into steps and call action groups or APIs to complete it. Guardrails filter content, evaluation jobs compare models, and batch inference runs offline jobs. ([09](../notes/09-amazon-bedrock.md#agents))

---

### Q69. A customer chatbot sometimes answers with facts that are not supported by the company's documents. Which Amazon Bedrock Guardrails policy checks whether responses are grounded in the source information?

- A. Contextual grounding checks
- B. Denied topics
- C. Word filters
- D. Content filters for hate

**Answer:** A
**Explanation:** Contextual grounding checks detect responses that are not supported by the reference source or are irrelevant to the question. Word filters, denied topics and content filters block specific words, topics or harmful categories. ([09](../notes/09-amazon-bedrock.md#guardrails))

---

### Q70. A company wants its foundation model to follow instructions more reliably. It prepares a dataset of instruction and response pairs and trains the model on them. Which fine-tuning method is this?

- A. Prompt caching
- B. Continued pre-training
- C. Instruction fine-tuning
- D. Domain adaptation with unlabelled text

**Answer:** C
**Explanation:** Instruction fine-tuning trains a model on labelled instruction–response pairs so it follows instructions better. Continued pre-training and domain adaptation use unlabelled text, and prompt caching does not train the model. ([05](../notes/05-foundation-model-applications.md#training-and-fine-tuning-terms-33-general-aws-knowledge))

---

### Q71. A prompt gives the model exactly one example of the task before asking it to answer a new input. What is this technique called?

- A. Zero-shot prompting
- B. Chain-of-thought prompting
- C. Few-shot prompting
- D. One-shot prompting

**Answer:** D
**Explanation:** One-shot prompting provides a single example. Zero-shot gives none, few-shot gives several, and chain-of-thought asks for step-by-step reasoning. ([05](../notes/05-foundation-model-applications.md#prompt-engineering-32))

---

### Q72. A developer wants generated summaries to end as soon as the model writes the marker "### END". Which inference setting should the developer use?

- A. A stop sequence
- B. Top-p
- C. Top-k
- D. Temperature

**Answer:** A
**Explanation:** A stop sequence tells the model to stop generating when it produces that text. Top-p, temperature and top-k control how varied the output is. ([02](../notes/02-generative-ai-fundamentals.md#inference-parameters))

---

### Q73. A team evaluates a language model and wants a metric that measures how well the model predicts the next token; lower values mean better predictions. Which metric is this?

- A. Recall
- B. Perplexity
- C. Silhouette score
- D. Mean absolute error

**Answer:** B
**Explanation:** Perplexity measures how well a language model predicts a sample, and lower perplexity is better. Recall is a classification metric, the silhouette score evaluates clustering, and MAE measures regression error. ([10](../notes/10-vector-stores-and-genai-building-blocks.md#evaluation-metrics-for-generative-models))

---

### Q74. A team wants an automatic metric that uses embeddings to compare the meaning of generated summaries with reference summaries, rather than exact word overlap. Which metric fits?

- A. ROUGE
- B. BERTScore
- C. BLEU
- D. Accuracy

**Answer:** B
**Explanation:** BERTScore uses contextual embeddings to measure semantic similarity between generated and reference text. ROUGE and BLEU rely on word overlap, and accuracy is a classification metric. ([10](../notes/10-vector-stores-and-genai-building-blocks.md#evaluation-metrics-for-generative-models))

---

### Q75. A company wants to compare several foundation models on Amazon Bedrock before choosing one, using built-in benchmark datasets and automatic scoring, and later a human review team. Which Bedrock feature should it use?

- A. Guardrails
- B. Prompt caching
- C. Knowledge Bases
- D. Model evaluation

**Answer:** D
**Explanation:** Bedrock model evaluation runs automatic evaluations with benchmark tasks and metrics, and supports human evaluation with a work team. The other features do not compare models. ([09](../notes/09-amazon-bedrock.md#model-evaluation))

---

### Q76. A prompt template for a support assistant contains placeholders such as {{customer_name}} and {{issue}} that are filled in for each request. Why would the team use prompt templates?

- A. They make prompts reusable and consistent across requests
- B. They remove the need for a foundation model
- C. They guarantee that answers are always correct
- D. They retrain the model for each customer

**Answer:** A
**Explanation:** Prompt templates let teams reuse the same prompt structure with different values, which keeps prompts consistent. They do not train the model, replace it, or guarantee correctness. ([05](../notes/05-foundation-model-applications.md#iteration-2--prompt-engineering-detail-from-the-slides))

---

### Q77. A company needs its assistant to adopt specialised medical terminology and style. It has millions of unlabelled medical documents but very few labelled examples. Which customisation approach fits best?

- A. Zero-shot prompting only
- B. Lowering temperature
- C. Continued pre-training (domain adaptation) on the unlabelled documents
- D. Raising max tokens

**Answer:** C
**Explanation:** Continued pre-training on a large unlabelled domain corpus adapts the model to domain language. Zero-shot prompting does not teach new terminology well, and temperature and max tokens do not change what the model knows. ([09](../notes/09-amazon-bedrock.md#customisation-fine-tuning-vs-continued-pre-training))

---

### Q78. A team wants the model to write product reviews but never mention competitor brands. Which prompt technique should it use?

- A. A negative prompt
- B. Chain-of-thought prompting
- C. Increasing top-k
- D. Few-shot prompting

**Answer:** A
**Explanation:** Negative prompting names the content the output must leave out, here competitor brands. Chain-of-thought encourages reasoning, few-shot gives examples, and top-k controls diversity. ([05](../notes/05-foundation-model-applications.md#prompt-engineering-32))

---

### Q79. A company evaluates its AI agent that handles returns. Which of the following best measure whether the agent meets its goals? (Select TWO.)

- A. The average time and cost to resolve a return
- B. The percentage of return requests completed successfully without human help
- C. The size of the context window
- D. The number of tokens in the system prompt
- E. The number of parameters in the model

**Answer:** A, B
**Explanation:** Task completion rate and resolution time or cost show whether the agent achieves its business goal. Parameter counts, context window size and prompt length describe the model or setup, not outcomes. ([15](../notes/15-agentic-ai-and-new-aws-genai-services.md#evaluating-rag-agents-and-workflows))

---

### Q80. A RAG application gives answers that cite the wrong passages. The team wants to evaluate the retrieval step separately from generation. Which measure checks the retrieval step?

- A. The temperature used for generation
- B. The number of output tokens
- C. The model's training cost
- D. Whether the retrieved passages contain the information needed to answer the question

**Answer:** D
**Explanation:** Retrieval is evaluated by checking whether the retrieved passages are relevant and contain the needed information (retrieval relevance). Temperature, output length and training cost do not measure retrieval quality. ([15](../notes/15-agentic-ai-and-new-aws-genai-services.md#evaluating-rag-agents-and-workflows))

---

### Q81. A developer designs the information sent to a model for each request, choosing which system instructions, retrieved documents, tool outputs and conversation turns to include and how to order them. Which practice is this?

- A. Hyperparameter tuning
- B. Model distillation
- C. Context engineering
- D. Data labelling

**Answer:** C
**Explanation:** Context engineering is the practice of selecting and organising everything placed in the model's context. Hyperparameter tuning adjusts training settings, labelling adds targets to data, and distillation trains a smaller model. ([15](../notes/15-agentic-ai-and-new-aws-genai-services.md#context-engineering))

---

### Q82. A publisher runs a summarisation app on Amazon Bedrock and pays on demand. Which change would most directly lower its monthly bill?

- A. Adding more examples to every prompt
- B. Reducing the number of input and output tokens
- C. Increasing the length of the input documents
- D. Raising the temperature

**Answer:** B
**Explanation:** With on-demand pricing, the bill grows with the tokens sent and received, so shorter prompts and responses cost less. Longer inputs, more examples and higher temperature do not reduce token usage. ([15](../notes/15-agentic-ai-and-new-aws-genai-services.md#token-based-pricing))

---

### Q83. After deploying a generative AI application, a team collects thumbs-up and thumbs-down ratings from users and uses them to improve prompts and the model. Which lifecycle stage does this describe?

- A. Data ingestion for the vector store
- B. Feedback and continuous improvement
- C. Tokenisation
- D. Pre-training

**Answer:** B
**Explanation:** Collecting user feedback after deployment and using it to improve the application is the feedback and continuous improvement stage. Pre-training builds the base model, ingestion loads documents, and tokenisation splits text into tokens. ([05](../notes/05-foundation-model-applications.md#iteration-4--additions-from-exam-guide-12))

---

## Domain 4 · Responsible AI

### Q30. A facial recognition model is trained mostly on one demographic group. Which bias is this?

- A. Confirmation bias
- B. Sampling bias
- C. No bias
- D. Measurement bias

**Answer:** B
**Explanation:** Under-representation of groups is sampling bias. Confirmation bias and measurement bias come from different sources, such as the person interpreting results or faulty measurement. [06](../notes/06-responsible-ai.md)

---

### Q31. Which SageMaker feature detects bias and explains predictions using SHAP values?

- A. SageMaker JumpStart
- B. SageMaker Canvas
- C. SageMaker Studio
- D. SageMaker Clarify

**Answer:** D
**Explanation:** Clarify detects bias and explains predictions. JumpStart provides pre-trained models, Canvas is no-code ML, and Studio is the ML development environment.

---

### Q32. Which tool documents a model's intended use, risk rating, training details and limitations for audits?

- A. Amazon Polly
- B. Amazon Translate
- C. SageMaker Model Cards
- D. AWS Lambda

**Answer:** C
**Explanation:** Model Cards document models for governance. Polly and Translate are speech and translation services, and Lambda runs code.

---

### Q33. A bank wants low-confidence loan decisions reviewed by people before final approval. Which service helps?

- A. Amazon Kendra
- B. Amazon Comprehend
- C. Amazon A2I
- D. Amazon Forecast

**Answer:** C
**Explanation:** Amazon A2I routes predictions to human reviewers. Kendra is enterprise search, Comprehend analyses text, and Forecast predicts time series.

---

### Q34. Which statement describes a trade-off of complex deep learning models?

- A. They cannot be biased
- B. They need no data
- C. They are always easy to explain
- D. They can be accurate but harder to interpret

**Answer:** D
**Explanation:** Complex models can be accurate but less interpretable. They are not free of bias, they need data, and they are usually harder to explain than simple models.

---

### Q84. A public-sector chatbot must work well for users who use screen readers, speak different languages and have different levels of digital skills. Which feature of responsible AI does this describe?

- A. Determinism
- B. Throughput
- C. Inclusivity
- D. Elasticity

**Answer:** C
**Explanation:** Inclusivity means designing AI systems that work for people with different abilities, backgrounds and needs. Determinism, elasticity and throughput are technical properties, not responsible AI features. ([16](../notes/16-responsible-ai-security-governance-additions.md#features-of-responsible-ai))

---

### Q85. An AI image generator creates pictures that closely resemble a photographer's copyrighted work. Which legal concern does this raise?

- A. Underfitting
- B. Latency
- C. Data residency violation
- D. Intellectual property infringement

**Answer:** D
**Explanation:** Output that copies protected creative work raises intellectual property and copyright infringement risk. Data residency is about where data is stored, and underfitting and latency are model performance issues. ([16](../notes/16-responsible-ai-security-governance-additions.md#legal-risks-of-working-with-generative-ai))

---

### Q86. Before training a model, a team checks that its dataset represents the populations the model will serve, comes from trusted sources, and has accurate labels. Which of the following are characteristics of a responsible dataset? (Select TWO.)

- A. Labels that were never reviewed
- B. Only data from a single demographic group
- C. Representativeness of the target population
- D. Curated data from reliable sources
- E. Data collected without regard to consent

**Answer:** C, D
**Explanation:** A responsible dataset is representative and curated from reliable sources. Unreviewed labels, missing consent and data from only one group undermine responsible AI. ([16](../notes/16-responsible-ai-security-governance-additions.md#characteristics-of-datasets-for-responsible-ai))

---

### Q87. A company wants published AWS documentation about how an AWS AI service such as Rekognition is meant to be used, its limits and its responsible AI choices. Which AWS resource provides this?

- A. AWS AI Service Cards
- B. Amazon CloudWatch dashboards
- C. AWS Artifact reports
- D. SageMaker Model Cards

**Answer:** A
**Explanation:** AWS publishes AI Service Cards that explain how each AWS AI service should be used and where its limits lie. Artifact provides compliance reports, Model Cards document a customer's own models, and CloudWatch dashboards show operational metrics. ([06](../notes/06-responsible-ai.md#aws-ai-service-cards))

---

### Q88. A team evaluates a credit model separately for each age group and notices that older applicants are rejected far more often than others. Which evaluation technique revealed this?

- A. Cross-validation
- B. Subgroup analysis
- C. Data augmentation
- D. Hyperparameter tuning

**Answer:** B
**Explanation:** Subgroup analysis measures performance for different groups to find disparities. Cross-validation estimates generalisation, tuning searches settings, and augmentation expands training data. ([16](../notes/16-responsible-ai-security-governance-additions.md#detecting-and-monitoring-bias-trustworthiness-and-truthfulness))

---

### Q89. A company wants to reduce the environmental impact of its AI workloads while still meeting quality requirements. Which choice best supports sustainability?

- A. Train a new model from scratch for every request
- B. Choose the smallest model that meets the quality requirements
- C. Keep unused GPU instances running
- D. Always choose the largest available model

**Answer:** B
**Explanation:** Using the smallest model that meets the requirements reduces compute, energy use and cost. Larger models, unnecessary training and idle hardware increase environmental impact. ([16](../notes/16-responsible-ai-security-governance-additions.md#responsible-model-selection-environmental-considerations-and-sustainability))

---

### Q90. A team considers publishing every detail of its model's safety filters, but worries that attackers could use the details to bypass them. Which trade-off is the team facing?

- A. Batch versus real-time inference
- B. Cost versus storage
- C. Safety versus transparency
- D. Latency versus accuracy only

**Answer:** C
**Explanation:** Revealing safety details improves transparency but can weaken safety, which is the safety versus transparency trade-off. The other options are unrelated trade-offs. ([16](../notes/16-responsible-ai-security-governance-additions.md#safety-vs-transparency-trade-off))

---

### Q91. An AI assistant shows users a short reason for each recommendation and lets them correct mistakes. Which human-centered design goal does this support?

- A. Helping users understand and trust the system's decisions
- B. Increasing model size
- C. Reducing the number of users
- D. Hiding that AI is used

**Answer:** A
**Explanation:** Explaining outcomes and allowing feedback helps users understand and trust AI decisions, which is part of human-centered design. Hiding AI use works against transparency, and model size and user counts are unrelated. ([16](../notes/16-responsible-ai-security-governance-additions.md#human-centered-design-for-explainable-ai))

---

### Q92. Which TWO tools or reports help a team spot bias or quality problems once a model is live? (Select TWO.)

- A. Raising the temperature
- B. Removing the validation dataset
- C. SageMaker Model Monitor bias drift monitoring
- D. Turning off logging
- E. SageMaker Clarify bias reports

**Answer:** C, E
**Explanation:** Model Monitor can track bias drift in deployed models, and Clarify produces bias reports for data and models. Disabling logging, removing validation data and changing temperature do not help detect bias. ([06](../notes/06-responsible-ai.md#aws-services-for-responsible-ai))

---

## Domain 5 · Security, compliance and governance

### Q35. Which service manages encryption keys for data at rest?

- A. AWS Glue
- B. AWS KMS
- C. Amazon Polly
- D. Amazon Kendra

**Answer:** B
**Explanation:** KMS manages encryption keys. Glue is data integration, and Polly and Kendra are speech and search services. [07](../notes/07-security-compliance-governance.md)

---

### Q36. Which service records API calls for auditing?

- A. AWS CloudTrail
- B. Amazon Lex
- C. Amazon Personalize
- D. Amazon Transcribe

**Answer:** A
**Explanation:** CloudTrail logs API activity. Lex builds chatbots, Personalize recommends items, and Transcribe converts speech to text.

---

### Q37. Which service helps download AWS compliance reports?

- A. Amazon Forecast
- B. AWS Artifact
- C. Amazon Rekognition
- D. Amazon Q Apps

**Answer:** B
**Explanation:** Artifact provides compliance reports. Forecast, Rekognition and Q Apps do not provide compliance reports.

---

### Q38. Which feature helps block harmful content and denied topics in Bedrock applications?

- A. Amazon Translate
- B. AWS Batch
- C. SageMaker Feature Store
- D. Guardrails for Amazon Bedrock

**Answer:** D
**Explanation:** Bedrock Guardrails filter content and block topics. Translate, Batch and Feature Store do not filter generative AI content.

---

### Q39. How does Amazon Q Business ensure users only receive answers from content they are allowed to see?

- A. It encrypts all answers
- B. It ignores permissions
- C. It uses user identity and permissions, managed through IAM Identity Center
- D. It uses batch inference

**Answer:** C
**Explanation:** Q Business respects user permissions via IAM Identity Center. Encryption alone does not enforce which documents a user may see.

---

### Q40. Which principle means granting only the permissions needed to perform a task?

- A. Least privilege
- B. Eventual consistency
- C. Elasticity
- D. High availability

**Answer:** A
**Explanation:** Least privilege limits access to what is needed. Eventual consistency, elasticity and high availability are system properties, not access principles.

---

### Q93. A security team wants to locate objects that hold personal identifiers such as driving licence numbers and credit card numbers, stored in Amazon S3. Which AWS service fits this need?

- A. Amazon Kendra
- B. AWS Artifact
- C. Amazon Polly
- D. Amazon Macie

**Answer:** D
**Explanation:** Amazon Macie scans S3 buckets and flags objects that contain personal or other sensitive data. Polly converts text to speech, Artifact provides compliance reports, and Kendra is enterprise search. ([07](../notes/07-security-compliance-governance.md#security-services))

---

### Q94. A company must continuously check whether its resources, including SageMaker AI resources, comply with configuration rules, and track configuration changes over time. Which AWS service fits?

- A. AWS Config
- B. Amazon Transcribe
- C. Amazon Translate
- D. Amazon Personalize

**Answer:** A
**Explanation:** AWS Config records resource configurations and evaluates them against rules for compliance. Translate, Personalize and Transcribe are AI services for translation, recommendations and transcription. ([07](../notes/07-security-compliance-governance.md#security-services))

---

### Q95. A logistics firm develops an in-house dispatch assistant that sends requests to a hosted foundation model through Amazon Bedrock, without training or fine-tuning it. Under the AWS Generative AI Security Scoping Matrix, where does this use case fall?

- A. Scope 1: Consumer app
- B. Scope 3: Pre-trained models
- C. Scope 5: Self-trained models
- D. Scope 2: Enterprise app

**Answer:** B
**Explanation:** Building your own application on an existing third-party foundation model accessed through an API is Scope 3. Scope 1 is a public consumer app, Scope 2 is an enterprise app with embedded AI, and Scope 5 is training a model from scratch. ([16](../notes/16-responsible-ai-security-governance-additions.md#generative-ai-security-scoping-matrix))

---

### Q96. A company needs to keep a record of the prompts sent to and the answers its Bedrock models produce so it can review content later. Which Bedrock capability should it enable?

- A. AWS Transform
- B. Amazon Polly lexicons
- C. Model invocation logging
- D. SageMaker Ground Truth

**Answer:** C
**Explanation:** Bedrock model invocation logging records model inputs, outputs and metadata to CloudWatch Logs or S3. Polly lexicons customise pronunciation, Ground Truth labels data, and AWS Transform modernises applications. ([09](../notes/09-amazon-bedrock.md#other-features-and-monitoring))

---

### Q97. A governance team wants to document where each training dataset came from, how it was changed and which licences apply. Which practice is this?

- A. Prompt engineering
- B. Hyperparameter tuning
- C. Tokenisation
- D. Data lineage tracking

**Answer:** D
**Explanation:** Data lineage records the origin, transformations and usage terms of data. Prompt engineering, tuning and tokenisation do not document data origins. ([16](../notes/16-responsible-ai-security-governance-additions.md#source-citation-and-documenting-data-origins))

---

### Q98. An application sends AI traffic from its VPC to AWS services. The security team wants this traffic to stay on the AWS network and never go over the public internet. Which AWS capability supports this?

- A. Amazon Lex
- B. AWS PrivateLink (VPC endpoints)
- C. Amazon Rekognition
- D. PartyRock

**Answer:** B
**Explanation:** AWS PrivateLink, through VPC endpoints, keeps traffic between a VPC and AWS services on the AWS network. The other options are AI services or a playground. ([07](../notes/07-security-compliance-governance.md#security-service-details))

---

### Q99. A security team wants to scan its Amazon EC2 instances, container images and Lambda functions for known software vulnerabilities. Which AWS service fits this need?

- A. Amazon Inspector
- B. Amazon Forecast
- C. Amazon Comprehend
- D. AWS Artifact

**Answer:** A
**Explanation:** Amazon Inspector automatically scans workloads for software vulnerabilities. Comprehend analyses text, Artifact provides compliance reports, and Forecast predicts time series. ([07](../notes/07-security-compliance-governance.md#security-service-details))

---

### Q100. A company runs AI agents in production. Which of the following Amazon Bedrock AgentCore capabilities help secure the agents? (Select TWO.)

- A. Increasing the model temperature
- B. AgentCore Identity, which manages agent identities and credentials
- C. Disabling all authentication
- D. Publishing agent credentials in prompts
- E. AgentCore Policy, which enforces rules about which tools and actions an agent may use

**Answer:** B, E
**Explanation:** AgentCore Identity manages identities and credentials for agents, and AgentCore Policy enforces fine-grained rules on agent actions. Temperature, disabled authentication and exposed credentials do not secure agents. ([16](../notes/16-responsible-ai-security-governance-additions.md#securing-agents-agentcore-identity-and-policy-in-agentcore))

---

Next: [round 2 questions](practice-questions-round2.md) · [mock exam](mock-exam.md)

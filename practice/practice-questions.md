# Practice Questions (AIF-C01 style)

160 original practice questions written for this repo, not exam dumps. Each question is followed directly by its answer and explanation. Review links point to the notes. Questions are grouped by domain; Q1–Q40 are the original set, Q41–Q100 were added earlier, and Q101–Q125 were added in iteration 6, and Q126–Q160 are new in iteration 7.

| Section | Questions |
|---|---|
| [Domain 1 · AI and ML fundamentals](#domain-1--ai-and-ml-fundamentals) | Q1–Q12, Q41–Q48, Q101–Q105, Q126–Q132 (32) |
| [Domain 2 · Generative AI fundamentals](#domain-2--generative-ai-fundamentals) | Q13–Q20, Q49–Q64, Q106–Q111, Q133–Q140 (38) |
| [Domain 3 · Foundation model applications](#domain-3--foundation-model-applications) | Q21–Q29, Q65–Q83, Q112–Q118, Q141–Q150 (45) |
| [Domain 4 · Responsible AI](#domain-4--responsible-ai) | Q30–Q34, Q84–Q92, Q119–Q121, Q151–Q155 (22) |
| [Domain 5 · Security, compliance and governance](#domain-5--security-compliance-and-governance) | Q35–Q40, Q93–Q100, Q122–Q125, Q156–Q160 (23) |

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

### Q101. A credit union wants a model that sorts loan applications into approved or declined, and regulators require the team to document exactly how the model reaches each decision by following its internal steps. Which model type best meets this requirement?

- A. A decision tree
- B. A diffusion model
- C. A deep neural network
- D. A large language model

**Answer:** A
**Explanation:** A decision tree follows a visible path of if-then splits, so the team can document how each decision is made. Neural networks, LLMs and diffusion models are complex black-box models that need separate explanation methods. ([06](../notes/06-responsible-ai.md#iteration-6-from-the-practice-sets))

---

### Q102. A manufacturer has a small dataset of images of a new machine part. Instead of training a vision model from scratch, it starts from a model already trained on millions of general images and adapts it to its parts. Which strategy is this?

- A. Rule-based programming
- B. Unsupervised clustering
- C. Increasing the number of epochs
- D. Transfer learning

**Answer:** D
**Explanation:** Transfer learning reuses knowledge from a pre-trained model for a related task, which saves data, time and compute. Clustering finds groups without labels, changing epochs only changes training length, and rules do not learn from data. ([01](../notes/01-ai-ml-fundamentals.md#iteration-6-from-the-practice-sets))

---

### Q103. A labelling company wants AWS to run the whole data labelling workflow, including supplying a trained expert workforce, so its own staff do not have to build labelling applications or manage labellers. Which SageMaker offering fits?

- A. SageMaker Feature Store
- B. SageMaker Ground Truth Plus
- C. SageMaker Model Monitor
- D. SageMaker Clarify

**Answer:** B
**Explanation:** SageMaker Ground Truth Plus is a turnkey labelling service in which AWS sets up the workflow and an expert workforce labels the data. Ground Truth lets you choose and manage the workforce yourself. Model Monitor watches deployed models, Clarify detects bias and explains predictions, and Feature Store stores features. ([03](../notes/03-sagemaker.md#iteration-6-from-the-practice-sets))

---

### Q104. A team has trained an image model and wants to compile and optimise it so it runs faster and uses fewer resources on edge devices and cloud instances. Which SageMaker capability does this?

- A. SageMaker Canvas
- B. SageMaker Ground Truth
- C. SageMaker Neo
- D. SageMaker Model Cards

**Answer:** C
**Explanation:** SageMaker Neo compiles and optimises trained models for the target hardware so they run faster with less memory. Ground Truth labels data, Canvas builds models without code, and Model Cards document models. ([03](../notes/03-sagemaker.md#iteration-6-from-the-practice-sets))

---

### Q105. An online photo library wants users to search its catalogue by typing a description or by uploading a picture, and get visually and semantically similar photos back. Which type of model should power the search?

- A. A multimodal embedding model
- B. A text-only embedding model
- C. A text summarisation model
- D. An image generation model

**Answer:** A
**Explanation:** A multimodal embedding model maps text and images into one shared vector space, so a text query can match images and an image query can match similar images. A text-only embedding model cannot process images, and generation or summarisation models create content rather than support similarity search. ([10](../notes/10-vector-stores-and-genai-building-blocks.md#iteration-6-from-the-practice-sets))

---

### Q126. A logistics company trained a model that predicts delivery delays. When the deployed model receives data for a new shipment and returns a delay estimate, what is this process called?

- A. Inference
- B. Feature engineering
- C. Hyperparameter tuning
- D. Training

**Answer:** A
**Explanation:** Using a trained model to make predictions on new data is inference. Training is learning from historical data, feature engineering prepares inputs, and tuning searches training settings. ([01](../notes/01-ai-ml-fundamentals.md#key-terms))

---

### Q127. A team building its own large language model from private data wants to lower the environmental impact of training. Which Amazon EC2 instance family is built on AWS chips designed for efficient model training?

- A. C series (compute optimised)
- B. Trn series (AWS Trainium)
- C. T series (burstable)
- D. G series (graphics GPUs)

**Answer:** B
**Explanation:** Trn instances use AWS Trainium, which AWS designed for efficient deep learning training. C and T instances use CPUs, and G instances use GPUs aimed largely at graphics and lighter ML workloads. ([04](../notes/04-aws-ai-services.md#ai-hardware))

---

### Q128. A business analyst with no coding or ML experience wants to forecast holiday demand from internal sales data and external data. Which SageMaker capability lets the analyst build the forecast by selecting values in a visual interface?

- A. Amazon SageMaker Ground Truth
- B. SageMaker Model Monitor
- C. Amazon SageMaker Canvas
- D. Amazon SageMaker Neo

**Answer:** C
**Explanation:** SageMaker Canvas is a no-code visual tool for building models and forecasts. Ground Truth labels data, Model Monitor watches deployed models, and Neo optimises trained models for hardware. ([03](../notes/03-sagemaker.md#tools-suite))

---

### Q129. During training, an engineer sees that validation accuracy is still short of the target, and the model is not overfitting. Which change is most likely to improve accuracy with little extra effort?

- A. Increase the temperature
- B. Reduce the size of the training dataset
- C. Reduce the number of epochs
- D. Train for more epochs so the model sees the data more times

**Answer:** D
**Explanation:** Training for more epochs lets the model learn more from the data, as long as it does not start overfitting. Fewer epochs or less data usually lowers accuracy, and temperature is a setting used when generating output, not during training. ([01](../notes/01-ai-ml-fundamentals.md#hyperparameters))

---

### Q130. A security team wants to spot IP addresses that behave unusually compared with normal traffic, without having labelled examples of attacks. Which approach fits?

- A. Anomaly detection
- B. Linear regression
- C. Speech recognition
- D. Named entity recognition

**Answer:** A
**Explanation:** Anomaly detection learns normal patterns and flags unusual ones, and can work without labelled attacks. Named entity recognition and speech recognition process text and audio, and linear regression predicts numeric values. ([01](../notes/01-ai-ml-fundamentals.md#learning-types))

---

### Q131. A company is deciding between supervised and unsupervised learning for a project. Which statement correctly distinguishes them?

- A. Supervised learning can only be used for images
- B. Supervised learning uses labelled training data, while unsupervised learning finds patterns in unlabelled data
- C. Unsupervised learning always needs more labels than supervised learning
- D. Unsupervised learning requires a reward signal

**Answer:** B
**Explanation:** Supervised learning trains on labelled examples; unsupervised learning finds structure such as clusters in unlabelled data. Unsupervised learning needs no labels, supervised learning works on many data types, and rewards belong to reinforcement learning. ([01](../notes/01-ai-ml-fundamentals.md#learning-types))

---

### Q132. A furniture maker wants to predict the selling price of used furniture from its age, material and condition, using past sales with known prices. Which type of ML problem is this?

- A. Clustering
- B. Anomaly detection
- C. Regression
- D. Reinforcement learning

**Answer:** C
**Explanation:** Predicting a continuous numeric value such as price from labelled history is regression. Clustering groups unlabelled data, anomaly detection finds unusual records, and reinforcement learning learns from rewards. ([01](../notes/01-ai-ml-fundamentals.md#learning-types))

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

### Q106. A software team wants an AI coding assistant that suggests code, shows the source and licence of suggestions that resemble open-source code, and helps upgrade applications. Which AWS service fits?

- A. Amazon Q Developer
- B. AWS Lambda
- C. Amazon Transcribe
- D. Amazon Comprehend

**Answer:** A
**Explanation:** Amazon Q Developer suggests and explains code and can flag suggestions similar to open-source code with reference and licence information. Transcribe converts speech to text, Lambda runs code, and Comprehend analyses text. ([02](../notes/02-generative-ai-fundamentals.md#iteration-6-from-the-practice-sets))

---

### Q107. A publishing company wants to know the maximum amount of text a foundation model can take in and produce in a single request, so it can decide how long its documents can be. Which model attribute should it check?

- A. Temperature
- B. The context window
- C. Batch size
- D. Top-k

**Answer:** B
**Explanation:** The context window is the maximum number of tokens a model can handle in one request. Temperature and top-k control output variety, and batch size is how many samples are processed together. ([02](../notes/02-generative-ai-fundamentals.md#iteration-6-from-the-practice-sets))

---

### Q108. A startup wants to call foundation models on Amazon Bedrock and pay only for what it uses, with no long-term commitment. Which pricing model fits?

- A. On-demand
- B. Spot Instances
- C. Provisioned Throughput
- D. Reserved capacity for one year

**Answer:** A
**Explanation:** On-demand pricing charges per token used and needs no commitment. Provisioned Throughput reserves capacity, usually with a commitment, and Spot Instances are an EC2 pricing option, not a Bedrock one. ([09](../notes/09-amazon-bedrock.md#iteration-6-from-the-practice-sets))

---

### Q109. A research library wants an LLM application that pulls out the main points from scanned reports, transcripts and web articles. Which type of application meets this need?

- A. A translation system
- B. A summarisation application
- C. A speech recognition system
- D. A recommendation engine

**Answer:** B
**Explanation:** Extracting the main points from long texts is summarisation, a core generative AI task. Recommendations suggest items, translation changes language, and speech recognition converts audio to text. ([02](../notes/02-generative-ai-fundamentals.md#iteration-6-from-the-practice-sets))

---

### Q110. An operations team wants to measure how quickly its deployed generative AI application responds to user requests at runtime. Which metric fits?

- A. Number of model parameters
- B. Training time per epoch
- C. Average response time (latency)
- D. Customer lifetime value

**Answer:** C
**Explanation:** Average response time measures how long the application takes to answer at runtime. Training time per epoch and parameter counts describe training or model size, and customer lifetime value is a business metric. ([02](../notes/02-generative-ai-fundamentals.md#iteration-6-from-the-practice-sets))

---

### Q111. A company compares two ways to build a generative AI solution: using a pre-trained foundation model through an API, or training its own model on its proprietary data. Which TWO are typical trade-offs of training or heavily customising its own model? (Select TWO.)

- A. Lower cost
- B. Higher cost
- C. No need for training data
- D. Higher implementation complexity
- E. Less implementation effort

**Answer:** B, D
**Explanation:** Training or heavily customising a model usually costs more and is more complex to implement than using a pre-trained model. It also needs suitable training data, so the other options are wrong. ([09](../notes/09-amazon-bedrock.md#iteration-6-from-the-practice-sets))

---

### Q133. A clothing brand plans to use generative AI to write product descriptions for its online store. Which limitation of generative AI should the brand plan for?

- A. The output can be biased, inaccurate or inappropriate, so human review is needed
- B. Generative AI cannot produce text
- C. Generative AI cannot follow product details given in the prompt
- D. Generative AI cannot work with large datasets

**Answer:** A
**Explanation:** Generative AI can produce biased, inaccurate or inappropriate content, so outputs need review. It generates text, is trained on large datasets, and can use product details supplied in the prompt or through retrieval. ([02](../notes/02-generative-ai-fundamentals.md#capabilities-and-limitations))

---

### Q134. A product manager asks what a foundation model is. Which description is correct?

- A. A database that stores model files
- B. A big, general model trained beforehand on wide-ranging data, which teams can adapt to many later tasks
- C. A theory of how neural networks represent data
- D. A model trained for one narrow task in one domain only

**Answer:** B
**Explanation:** A foundation model is a big general model trained in advance on varied data, and it can be adapted to many tasks. It is not limited to one task, is not a theory, and is not a storage system. ([02](../notes/02-generative-ai-fundamentals.md#core-concepts))

---

### Q135. A company wants to deploy a pre-trained foundation model quickly from a catalogue of models and host it on endpoints in its own AWS account, including inside its VPC. Which SageMaker capability fits best?

- A. Amazon Personalize
- B. PartyRock
- C. Amazon SageMaker JumpStart
- D. Amazon SageMaker Ground Truth

**Answer:** C
**Explanation:** SageMaker JumpStart offers pre-trained and foundation models that can be deployed to SageMaker endpoints in your account. PartyRock is a no-code playground, Personalize gives recommendations, and Ground Truth labels data. ([03](../notes/03-sagemaker.md#tools-suite))

---

### Q136. A company must train a model on its private data and wants the training to have the least environmental impact. Which TWO practices support this goal? (Select TWO.)

- A. Keep idle training instances running
- B. Use energy-efficient training hardware such as AWS Trainium
- C. Choose the smallest model that meets the quality requirement
- D. Always train the largest possible model
- E. Retrain from scratch for every experiment

**Answer:** B, C
**Explanation:** Efficient hardware and the smallest adequate model reduce energy use. Oversized models, idle instances and unnecessary retraining increase environmental impact. ([16](../notes/16-responsible-ai-security-governance-additions.md#responsible-model-selection-environmental-considerations-and-sustainability))

---

### Q137. A sustainability team asks which three pillars are commonly used to describe sustainability. Which answer is correct?

- A. Social, economic and entrepreneurial
- B. Technical, legal and environmental
- C. Scientific, environmental and financial
- D. Social, economic and environmental

**Answer:** D
**Explanation:** Sustainability is commonly described through social, economic and environmental pillars. The other combinations replace one of these pillars. ([16](../notes/16-responsible-ai-security-governance-additions.md#responsible-model-selection-environmental-considerations-and-sustainability))

---

### Q138. A company runs an application that uses few-shot prompting with many examples on Amazon Bedrock on-demand pricing. The application works well, and the company wants to lower its monthly cost. Which change helps?

- A. Reduce the number of tokens in the prompt, for example by using fewer examples
- B. Switch to Provisioned Throughput for a once-a-day workload
- C. Add more examples to the prompt
- D. Fine-tune the model

**Answer:** A
**Explanation:** On-demand pricing depends on tokens, so a shorter prompt with fewer examples lowers cost if quality stays acceptable. Fine-tuning adds training and hosting cost, more examples add tokens, and Provisioned Throughput is meant for steady high-volume traffic. ([15](../notes/15-agentic-ai-and-new-aws-genai-services.md#token-based-pricing))

---

### Q139. A travel company wants a generative AI assistant that writes itineraries, answers questions in several languages and summarises reviews. Which TWO are capabilities of generative AI that support this? (Select TWO.)

- A. Summarising long documents
- B. Guaranteeing factually correct answers
- C. Generating new text from a prompt
- D. Running only on labelled tabular data
- E. Finding patterns in unlabelled data only

**Answer:** A, C
**Explanation:** Generating text and summarising documents are generative AI capabilities. Generative AI cannot guarantee correctness, is not limited to finding patterns or to labelled tabular data. ([02](../notes/02-generative-ai-fundamentals.md#capabilities-and-limitations))

---

### Q140. A company wants employees to experiment with foundation models and build small generative AI apps without writing code. Which AWS offering fits?

- A. AWS Glue
- B. PartyRock
- C. Amazon Inspector
- D. Amazon Macie

**Answer:** B
**Explanation:** PartyRock is a no-code playground for building generative AI apps. Inspector scans for vulnerabilities, Glue is data integration, and Macie finds sensitive data in S3. ([09](../notes/09-amazon-bedrock.md#partyrock))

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

### Q112. A retailer wants an LLM on Amazon Bedrock to label product reviews as positive or negative. Its prompt shows three reviews with their correct labels before the new review to classify. Which prompting technique is this?

- A. Few-shot prompting
- B. Chain-of-thought prompting
- C. Zero-shot prompting
- D. Negative prompting

**Answer:** A
**Explanation:** Giving a few labelled examples in the prompt is few-shot prompting. Zero-shot gives no examples, negative prompting says what to avoid, and chain-of-thought asks for step-by-step reasoning. ([05](../notes/05-foundation-model-applications.md#iteration-6-from-the-practice-sets))

---

### Q113. A bank wants its LLM to give more consistent answers when the same question is asked repeatedly. Which change to the inference parameters helps most?

- A. Increase max tokens
- B. Decrease the temperature
- C. Increase the temperature
- D. Increase top-k

**Answer:** B
**Explanation:** A lower temperature makes the model favour the most likely tokens, so outputs are more focused and consistent. Higher temperature or top-k increases variety, and max tokens only limits length. ([05](../notes/05-foundation-model-applications.md#iteration-6-from-the-practice-sets))

---

### Q114. An online shop wants an LLM to write product descriptions from a clear instruction, with the least operational overhead. It does not want to prepare examples or train the model. Which technique fits?

- A. Continued pre-training
- B. Fine-tuning
- C. Zero-shot prompting
- D. Few-shot prompting

**Answer:** C
**Explanation:** Zero-shot prompting needs only a clear instruction, so it has the least overhead. Few-shot needs prepared examples, and fine-tuning and continued pre-training need training data and compute. ([05](../notes/05-foundation-model-applications.md#iteration-6-from-the-practice-sets))

---

### Q115. A medical research group wants an LLM to answer questions using the group's own knowledge base, FAQs and policies, so answers are more consistent and grounded. Which technique fits?

- A. Reducing the context window
- B. Raising the temperature
- C. Increasing max tokens
- D. Retrieval Augmented Generation (RAG)

**Answer:** D
**Explanation:** RAG retrieves relevant passages from the knowledge base and adds them to the prompt, which grounds answers in the organisation's content. The other options change generation settings or limits, not the information available. ([05](../notes/05-foundation-model-applications.md#iteration-6-from-the-practice-sets))

---

### Q116. A retailer plans to use Agents for Amazon Bedrock to handle thousands of customer support requests each day. Which TWO benefits do Bedrock agents provide? (Select TWO.)

- A. They train new foundation models from scratch
- B. They replace the need for any permissions
- C. They automate repetitive tasks
- D. They orchestrate multi-step workflows by calling APIs
- E. They remove all hallucinations

**Answer:** C, D
**Explanation:** Bedrock agents automate repetitive tasks and orchestrate multi-step workflows by calling APIs or Lambda functions. They use existing foundation models, still need permissions, and do not remove hallucinations. ([09](../notes/09-amazon-bedrock.md#iteration-6-from-the-practice-sets))

---

### Q117. A company wants to fine-tune a text model on Amazon Bedrock with its own data. What format should the labelled training examples have?

- A. Prompt and completion pairs
- B. Only images with bounding boxes
- C. Unlabelled audio files
- D. A list of model hyperparameters

**Answer:** A
**Explanation:** Fine-tuning for text generation uses labelled prompt–completion pairs, commonly stored as JSONL. Bounding boxes are for object detection, unlabelled audio is not labelled text data, and hyperparameters are training settings. ([09](../notes/09-amazon-bedrock.md#iteration-6-from-the-practice-sets))

---

### Q118. A team evaluates a foundation model used for image classification and wants an automatic accuracy measure with low operational overhead. Which approach fits?

- A. Hire human reviewers to rate every image
- B. Measure accuracy on a predefined benchmark dataset with labels
- C. Collect user opinions on social media
- D. Measure the cost of the resources used

**Answer:** B
**Explanation:** Automatic evaluation compares the model's predictions with the labels in a benchmark dataset, which is fast and low overhead. Human review costs more effort, social media opinions are not a measure of accuracy, and cost is not an accuracy metric. ([05](../notes/05-foundation-model-applications.md#iteration-6-from-the-practice-sets))

---

### Q141. A support team prepares examples for customising a Bedrock text model so it replies in the company style. Which TWO requirements must the training data meet? (Select TWO.)

- A. The data is stored as image files
- B. The dataset is in JSON Lines (JSONL) format
- C. Each record contains a prompt and a completion
- D. The data must be unlabelled
- E. The data must be stored in a CSV text file only

**Answer:** B, C
**Explanation:** Bedrock fine-tuning for text uses labelled prompt–completion records in JSONL format. Images, unlabelled data and CSV-only files do not meet this format. ([09](../notes/09-amazon-bedrock.md#fine-tuning-data-formats))

---

### Q142. A company fine-tuned a Bedrock model on data that contained confidential customer details. It now worries that the model could repeat that data in its responses. What should the company do?

- A. Encrypt the responses with AWS KMS
- B. Turn on Amazon Macie for the responses
- C. Mask the responses with dynamic data masking
- D. Remove the fine-tuned model, strip the confidential details out of its training data, and run customisation once more

**Answer:** D
**Explanation:** A customised model can echo what it was trained on, so the fix is to remove it, strip the sensitive details from the data and customise again. Masking or encrypting responses does not stop the model from generating the data, and Macie finds sensitive data in S3. ([09](../notes/09-amazon-bedrock.md#iteration-7-from-practice-set-4))

---

### Q143. A RAG application uses Amazon OpenSearch Service as its vector store. Which OpenSearch capability makes it suitable for finding the most similar document chunks?

- A. Nearest neighbour (k-NN) vector search
- B. Integration with S3 for snapshots
- C. SQL support only
- D. Geospatial queries

**Answer:** A
**Explanation:** OpenSearch supports k-nearest neighbour vector search, which finds embeddings closest to the query embedding. Geospatial queries, snapshots and SQL do not perform vector similarity search. ([10](../notes/10-vector-stores-and-genai-building-blocks.md#vector-stores-on-aws))

---

### Q144. A publisher runs a RAG application over content that is updated daily and wants fast responses for users. Which TWO steps of the RAG pipeline can run offline as batch processing? (Select TWO.)

- A. Creating embeddings for the published content
- B. Generating the answer for the user
- C. Creating embeddings for each user query
- D. Building or updating the search index
- E. Retrieving relevant content for a user query

**Answer:** A, D
**Explanation:** Content embeddings and the search index can be prepared ahead of time in batch, and refreshed when content changes. Query embeddings, retrieval and answer generation happen when the user asks a question. ([09](../notes/09-amazon-bedrock.md#rag-details))

---

### Q145. A children's education app uses Amazon Bedrock to generate new stories. The company must keep hateful or racist content and topics unsuitable for minors out of the stories. Which feature fits?

- A. Amazon Bedrock playgrounds
- B. Amazon Bedrock Guardrails
- C. Amazon GuardDuty
- D. AWS Artifact

**Answer:** B
**Explanation:** Guardrails filter harmful content and block denied topics in generative AI applications. GuardDuty detects threats in AWS accounts and is out of scope for the exam, playgrounds are for testing prompts, and Artifact provides compliance reports. ([09](../notes/09-amazon-bedrock.md#guardrails))

---

### Q146. A support chatbot on Amazon Bedrock was hit by a prompt template attack. Which measure helps reduce the risk of the model being manipulated into unwanted actions or revealing sensitive data?

- A. Use a smaller model only
- B. Reduce the number of input tokens
- C. Use a hardened prompt template that tells the model to detect and refuse attack patterns
- D. Raise the temperature

**Answer:** C
**Explanation:** A well-designed prompt template or system prompt can instruct the model to recognise and refuse manipulative requests, ideally together with Guardrails. Temperature, token limits and model size do not prevent prompt attacks. ([12](../notes/12-genai-challenges-and-risks.md#prompt-misuse))

---

### Q147. A retailer wants to generate personalised product descriptions with a foundation model, with the least operational effort and no training. Which technique fits?

- A. Fine-tuning
- B. Few-shot prompting with many examples
- C. Continued pre-training
- D. Zero-shot prompting

**Answer:** D
**Explanation:** Zero-shot prompting needs only a clear instruction, so it has the least effort. Few-shot needs examples, and fine-tuning and continued pre-training need training data and compute. ([05](../notes/05-foundation-model-applications.md#prompt-engineering-32))

---

### Q148. An online retailer wants its support assistant on Amazon Bedrock to handle repetitive requests and carry out multi-step workflows by calling company APIs. Which Bedrock capability provides this?

- A. Agents for Amazon Bedrock
- B. Model evaluation jobs
- C. Amazon Bedrock playgrounds
- D. Batch inference

**Answer:** A
**Explanation:** Bedrock agents automate repetitive tasks and orchestrate multi-step workflows by calling APIs. Evaluation jobs compare models, batch inference processes offline jobs, and playgrounds test prompts. ([09](../notes/09-amazon-bedrock.md#agents))

---

### Q149. A developer wants to reduce hallucinations in a support bot by giving the model relevant passages from company documents at query time. Which design pattern is this?

- A. Prompt caching
- B. Retrieval Augmented Generation (RAG)
- C. Model distillation
- D. Continued pre-training

**Answer:** B
**Explanation:** RAG retrieves relevant passages and adds them to the prompt so answers are grounded in company data. Distillation makes smaller models, prompt caching reuses repeated context, and continued pre-training changes model weights. ([05](../notes/05-foundation-model-applications.md#customisation-options-general-aws-knowledge))

---

### Q150. A team wants generated answers to be shorter and stop once the model writes a specific marker. Which inference setting controls this?

- A. Temperature
- B. Top-p
- C. A stop sequence
- D. Top-k

**Answer:** C
**Explanation:** A stop sequence ends generation when the marker appears. Top-p, temperature and top-k control how varied the output is. ([02](../notes/02-generative-ai-fundamentals.md#inference-parameters))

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

### Q119. An analyst prepares a report for non-technical executives explaining a forecasting model. Which visual shows how changing one feature affects the model's predictions while the other features are held constant?

- A. A list of training samples
- B. A confusion matrix
- C. A partial dependence plot
- D. The model training code

**Answer:** C
**Explanation:** A partial dependence plot shows how a feature's value affects predictions while other features stay constant, and is easy for non-technical readers to follow. A confusion matrix counts classification outcomes, and code or samples do not explain feature effects. ([06](../notes/06-responsible-ai.md#iteration-6-from-the-practice-sets))

---

### Q120. A team generates images of people in different jobs and finds that the training data mostly shows one ethnicity, so the outputs are biased. Which TWO actions help address this? (Select TWO.)

- A. Increase the temperature
- B. Remove the evaluation step
- C. Add more diverse training images for under-represented groups
- D. Evaluate outputs separately for different demographic groups
- E. Use only the original data

**Answer:** C, D
**Explanation:** Balancing and diversifying the training data, for example with augmentation for under-represented groups, and checking results per demographic group help find and reduce bias. Temperature, skipping evaluation and keeping biased data do not help. ([06](../notes/06-responsible-ai.md#iteration-6-from-the-practice-sets))

---

### Q121. A customer service chatbot built with Amazon Bedrock uses RAG to answer from the company's verified knowledge base. Why does this support responsible AI?

- A. It guarantees that the model never makes mistakes
- B. It removes the need for access control
- C. It makes the model deterministic
- D. It grounds answers in trusted information and can reduce hallucinations

**Answer:** D
**Explanation:** Grounding answers in verified sources supports accuracy and truthfulness, which are responsible AI concerns, and can reduce hallucinations. RAG does not make output deterministic, replace access control, or guarantee correctness. ([06](../notes/06-responsible-ai.md#iteration-6-from-the-practice-sets))

---

### Q151. A diagnostic tool built on a foundation model must be transparent, and its predictions must be explainable to meet regulatory requirements. Which approach fits?

- A. Collect more unlabelled data
- B. Use Amazon Inspector to configure compliance
- C. Encrypt training data with Amazon Macie
- D. Generate metrics, reports and examples with Amazon SageMaker Clarify

**Answer:** D
**Explanation:** SageMaker Clarify provides explainability through feature attributions, reports and examples. Inspector scans for vulnerabilities, Macie finds sensitive data, and more unlabelled data does not explain predictions. ([03](../notes/03-sagemaker.md#clarify-explainability))

---

### Q152. A law firm builds an LLM to help prepare legal documents and wants to avoid harmful or unfair outcomes. Which TWO responsible AI practices should it use? (Select TWO.)

- A. Adjust the temperature
- B. Evaluate the model with fairness metrics
- C. Avoid checking outputs
- D. Increase max tokens
- E. Augment or modify the training data to reduce bias

**Answer:** B, E
**Explanation:** Fairness metrics reveal unfair outcomes, and improving the training data can reduce bias. Temperature and max tokens change generation settings, and skipping output checks increases risk. ([16](../notes/16-responsible-ai-security-governance-additions.md#detecting-and-monitoring-bias-trustworthiness-and-truthfulness))

---

### Q153. A forecasting team writes a report explaining its models to stakeholders. Which item best helps stakeholders see how a single feature influences predictions while other features are held constant?

- A. A partial dependence plot
- B. A table of convergence values
- C. A sample of the training data
- D. The model training code

**Answer:** A
**Explanation:** A partial dependence plot shows how one feature affects predictions while others are held constant. Code, data samples and convergence tables do not show feature effects. ([06](../notes/06-responsible-ai.md#explainability-and-transparency))

---

### Q154. A company uses a generative AI image tool and is worried about harmful or offensive images. Which practice best supports responsible use?

- A. Increase the temperature to maximum
- B. Apply content filters and review outputs before publishing
- C. Publish all outputs without review
- D. Disable logging

**Answer:** B
**Explanation:** Content filters such as Guardrails and human review reduce the chance that harmful outputs reach users. Unreviewed publishing, high temperature and disabled logging increase risk. ([12](../notes/12-genai-challenges-and-risks.md#toxicity))

---

### Q155. A bank wants customers to understand why an AI system declined their application and to be able to give feedback. Which responsible AI feature does this support?

- A. Larger context windows
- B. Higher throughput
- C. Explainability and human-centered design
- D. Lower storage cost

**Answer:** C
**Explanation:** Explaining decisions and collecting feedback are part of explainability and human-centered design. Throughput, storage cost and context windows are technical properties. ([16](../notes/16-responsible-ai-security-governance-additions.md#human-centered-design-for-explainable-ai))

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

### Q122. A Bedrock knowledge base uses documents in an S3 bucket that are encrypted with a customer managed AWS KMS key. Ingestion fails with an access error. What should the team check?

- A. That the S3 bucket is publicly readable
- B. That the documents contain no sensitive information
- C. That the IAM role used by Bedrock is allowed to decrypt with the KMS key
- D. That the prompt asks the model to decrypt the data

**Answer:** C
**Explanation:** Reading SSE-KMS encrypted objects requires permission to use the KMS key, so the role Bedrock uses needs decrypt permission. Making the bucket public is a security risk and does not fix key permissions, prompts cannot grant permissions, and sensitivity is unrelated to the error. ([07](../notes/07-security-compliance-governance.md#iteration-6-from-the-practice-sets))

---

### Q123. A software vendor wants an email whenever AWS publishes a new compliance report or a new version of an agreement. Which AWS service provides this?

- A. Amazon CloudWatch alarms
- B. AWS Data Exchange
- C. Amazon Simple Email Service
- D. AWS Artifact notifications

**Answer:** D
**Explanation:** AWS Artifact lets you subscribe to notifications for new reports and agreements or new versions of them. SES sends email but does not track reports, Data Exchange shares third-party data, and CloudWatch alarms monitor metrics. ([07](../notes/07-security-compliance-governance.md#iteration-6-from-the-practice-sets))

---

### Q124. A company hosts an AI application in a private VPC with no internet access and needs it to call Amazon Bedrock without traffic going over the public internet. Which option fits?

- A. AWS PrivateLink with a VPC endpoint
- B. An internet gateway
- C. AWS Site-to-Site VPN
- D. A NAT gateway

**Answer:** A
**Explanation:** AWS PrivateLink, through interface VPC endpoints, connects a VPC privately to AWS services. Internet and NAT gateways send traffic to the internet, and Site-to-Site VPN connects on-premises networks to AWS. ([07](../notes/07-security-compliance-governance.md#iteration-6-from-the-practice-sets))

---

### Q125. Using the AWS framework that ranks generative AI solutions by how much of the solution the organisation owns, which TWO statements about security responsibility are correct? (Select TWO.)

- A. Responsibility decreases as the organisation builds more of the solution
- B. Scope depends only on the cloud Region
- C. Using a public consumer generative AI app gives the organisation the least ownership
- D. Training a model from scratch gives the organisation the most ownership
- E. Fine-tuning a model gives less ownership than using a public consumer app

**Answer:** C, D
**Explanation:** Responsibility grows with ownership: Scope 1 (consumer app) has the least, and Scope 5 (self-trained model) has the most. Fine-tuning (Scope 4) gives more ownership than a consumer app, and Region does not define the scope. ([16](../notes/16-responsible-ai-security-governance-additions.md#generative-ai-security-scoping-matrix))

---

### Q156. A media company runs workloads on Amazon EC2 and containers. It wants to find software vulnerabilities in EC2 instances and ECR container images and get remediation recommendations. Which AWS service fits?

- A. Amazon Inspector
- B. AWS CloudTrail
- C. AWS Config
- D. AWS Artifact

**Answer:** A
**Explanation:** Amazon Inspector scans EC2 instances, container images and Lambda for vulnerabilities and provides findings. CloudTrail logs API calls, Config tracks configurations, and Artifact provides compliance reports. ([07](../notes/07-security-compliance-governance.md#security-service-details))

---

### Q157. A financial firm wants an audit trail of every API call to Amazon Bedrock, including the time, the identity of the caller and the model accessed. Which AWS service provides this?

- A. AWS Trusted Advisor
- B. AWS CloudTrail
- C. Amazon GuardDuty
- D. AWS Audit Manager

**Answer:** B
**Explanation:** AWS CloudTrail records API calls with details such as time, identity and requested resources. Audit Manager collects audit evidence, Trusted Advisor gives best-practice checks, and GuardDuty detects threats. ([07](../notes/07-security-compliance-governance.md#security-services))

---

### Q158. A company maps its generative AI projects with the AWS framework that ranks them by how much of the solution the company owns. Which of these options leaves the company with the greatest ownership of security responsibilities?

- A. Fine-tuning an existing foundation model with business data
- B. Using a third-party enterprise application with embedded generative AI features
- C. Creating its own generative model entirely from the ground up, using data the company owns
- D. Building an application on an existing third-party foundation model

**Answer:** C
**Explanation:** The highest scope, where the organisation trains its own model from the ground up, gives it the most ownership and therefore the most security responsibility. Enterprise apps, pre-trained models and fine-tuned models are lower scopes. ([16](../notes/16-responsible-ai-security-governance-additions.md#generative-ai-security-scoping-matrix))

---

### Q159. A company wants to control which users and roles can invoke specific Amazon Bedrock models. Which AWS service should it use?

- A. Amazon QuickSight
- B. Amazon Macie
- C. Amazon Rekognition
- D. AWS Identity and Access Management (IAM)

**Answer:** D
**Explanation:** IAM policies define who can call which Bedrock models and actions. Macie finds sensitive data, Rekognition analyses images, and QuickSight is business intelligence. ([07](../notes/07-security-compliance-governance.md#securing-ai-systems))

---

### Q160. A clinic keeps records that feed its prediction models in Amazon S3 buckets and must keep them protected both while stored and while moving across networks. Which TWO measures help? (Select TWO.)

- A. Share access keys in application code
- B. Make the bucket public for easier access
- C. Turn off access logging
- D. Use TLS for data in transit
- E. Encrypt data at rest with AWS KMS

**Answer:** D, E
**Explanation:** KMS encryption protects data at rest and TLS protects data in transit. Public buckets, exposed keys and disabled logging weaken security. ([07](../notes/07-security-compliance-governance.md#securing-ai-systems))

---

Next: [round 2 questions](practice-questions-round2.md) · [mock exam](mock-exam.md)

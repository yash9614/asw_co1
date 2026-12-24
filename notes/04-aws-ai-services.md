# 04 · AWS AI Services

Pre-trained AI services solve common tasks through an API without building a model. Sources: PDF 1 (services overview) and PDF 3 (Comprehend, Translate, Rekognition, Textract, Lex, Polly, Transcribe, Personalize, Forecast, Kendra, Augmented AI, Fraud Detector).

## Which service for which use case

| Need in the question | Service |
|---|---|
| Analyse images or video: objects, scenes, faces, celebrities, moderation | Amazon Rekognition |
| Extract insights from text: entities, key phrases, sentiment, language, topics | Amazon Comprehend |
| Extract medical information from clinical text | Amazon Comprehend Medical |
| Convert text to lifelike speech | Amazon Polly |
| Convert speech to text | Amazon Transcribe |
| Transcribe medical conversations | Amazon Transcribe Medical |
| Translate text between languages | Amazon Translate |
| Build conversational voice or text bots | Amazon Lex |
| Extract text, forms and tables from scanned documents | Amazon Textract |
| Personalised recommendations | Amazon Personalize |
| Time-series forecasting | Amazon Forecast |
| Detect online fraud | Amazon Fraud Detector |
| Enterprise search with natural-language questions | Amazon Kendra |
| Human review of ML predictions | Amazon Augmented AI (A2I) |
| Automated code reviews and performance recommendations | Amazon CodeGuru |
| Detect operational issues in applications | Amazon DevOps Guru |
| Store and analyse health data | Amazon HealthLake |
| Build custom ML models | Amazon SageMaker |
| Build generative AI applications | Amazon Bedrock |
| Generative AI assistant | Amazon Q |

## Language and speech

### Amazon Comprehend
- NLP service that extracts entities (people, places, brands, dates), key phrases, sentiment (positive, negative, neutral, mixed), dominant language, and topics.
- **Custom classification** and **custom entity recognition** for business-specific categories such as product codes.
- Use cases: customer feedback analysis, content organisation, social media monitoring, legal document processing.

### Amazon Translate
- Neural machine translation; real-time and batch translation; automatic source language detection.
- **Custom terminology** keeps brand or industry terms consistent; controls for brevity, formality and profanity masking.
- Use cases: multilingual customer support, e-commerce localisation, call centres.
- Example pipeline from the slides: audio in S3 → Transcribe → Translate → Comprehend → DynamoDB, orchestrated by Lambda.

### Amazon Transcribe
- Speech to text for streaming and recorded audio.
- Custom vocabularies and custom language models for domain terms.
- **Speaker diarization** (identify who spoke when), language identification, **PII redaction**, and call analytics (sentiment, categories).

### Amazon Polly
- Text to lifelike speech with neural voices, low latency.
- **SSML** controls pronunciation, emphasis, pauses and rate; **lexicons** customise pronunciation of specific words such as brand names or acronyms.
- Use cases: voiceovers, audio articles, IVR, education, accessibility.

### Amazon Lex
- Build conversational bots using natural language understanding and automatic speech recognition; supports multi-turn dialogs and integrates with Lambda, Amazon Connect and Polly.

| Component | Meaning | Example |
|---|---|---|
| Intent | Action the user wants | Book a hotel |
| Utterance | Phrase the user says | "I want to book a hotel" |
| Prompt | Question the bot asks | "Which city?" |
| Slot | Parameter to collect | City, dates |
| Fulfillment | Action after collecting input | Invoke Lambda to book |

## Vision and documents

### Amazon Rekognition
- Deep-learning image and video analysis: object and scene detection, facial analysis (age range, emotions, landmarks), celebrity recognition, text in images, content moderation, face comparison.

### Amazon Textract
- Extracts text, handwriting, forms (key-value pairs) and **tables** while preserving table structure.
- Use cases: loan and mortgage applications, invoices, health intake forms, insurance claims, tax forms.

> Textract vs Rekognition: Textract is for documents with structured content; Rekognition is for objects, scenes and faces in images and video.

## Recommendations, forecasting and search

### Amazon Personalize
- Real-time personalised recommendations based on historical and real-time data.
- **Recipes** are predefined algorithms for use cases: user personalisation, similar items, trending/popular items, personalised ranking, user segments.
- Use cases: e-commerce, media, marketing, customer support.

> Exam tip: Personalize is for recommendations, not forecasting.

### Amazon Forecast
- Fully managed time-series forecasting with AutoML; no deep ML expertise needed.
- Can use related data such as holidays, promotions and weather.
- Metrics: MAPE and weighted quantile loss (wQL); explainability available.
- Use cases: retail demand, supply chain, financial planning, workforce planning.

> Exam tip: "forecasting" in a question often points to Amazon Forecast.

### Amazon Kendra
- ML-powered intelligent enterprise search; natural-language questions, FAQ matching, indexing documents across repositories, relevance tuning.
- Use cases: enterprise search, customer service, knowledge management, R&D.

| | Amazon Kendra | Amazon OpenSearch Service |
|---|---|---|
| Best for | Enterprise search, natural-language queries, knowledge management | Log and event analysis, full-text search, real-time analytics |
| Strength | ML relevance, NLP, FAQ matching | Large-scale indexing, dashboards |

> Exam tip: "document search service" often points to Kendra. The slides call the comparison service "Amazon Elasticsearch"; AWS renamed it Amazon OpenSearch Service.

## Human review and fraud

### Amazon Augmented AI (A2I)
- Adds human review to ML predictions, especially low-confidence ones.
- Integrates with AWS AI services and custom SageMaker models.
- Reviewers: your own team, Mechanical Turk, or third-party vendors.
- Reasons for human review: accuracy and quality assurance, edge cases, ethical or sensitive decisions, continuous improvement.

### Amazon Fraud Detector
- Fully managed, AutoML-powered online fraud detection; no ML expertise needed.
- Components: **event** (activity) → **event type** (template of variables) → **entity**; **labels** (fraud/legit); **model**; **rules**; **detector** (model + rules); **outcome**.
- Model types: Online Fraud Insights (new account and online payment fraud), Transaction Fraud Insights (payment transactions), Account Takeover Insights (login anomalies).
- Real-time `GetEventPrediction` API and batch predictions; integrates with EventBridge and Lambda.
- Evaluated with AUC; encrypted with KMS; access via IAM.

## Infrastructure for ML (from the overview slide)

| Service | Purpose |
|---|---|
| AWS Deep Learning AMIs | Preconfigured environments for deep learning |
| AWS Deep Learning Containers | Optimised container images for deep learning |
| Amazon EC2 instances for ML | GPU and accelerator instances for training and inference |
| AWS Inferentia | AWS-designed chips for cost-effective inference |
| AWS Trainium | AWS-designed chips for training (general AWS knowledge) |

> The overview slide lists Amazon Elastic Inference, which AWS has discontinued. Prefer Inferentia or appropriately sized instances for inference cost questions.

Next: [05 · Applications of foundation models](05-foundation-model-applications.md)

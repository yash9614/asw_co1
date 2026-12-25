# AWS Managed AI Services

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
| Time-series forecasting | Amazon Forecast ⚠️ (closed to new customers) |
| Detect online fraud | Amazon Fraud Detector ⚠️ (closed to new customers since November 7, 2025) |
| Enterprise search with natural-language questions | Amazon Kendra ⚠️ (closed to new customers since July 30, 2026) |
| Human review of ML predictions | Amazon Augmented AI (A2I) ⚠️ (closed to new customers) |
| Automated code reviews and performance recommendations | Amazon CodeGuru ⚠️ (CodeGuru Reviewer: no new repository associations since November 7, 2025) |
| Detect operational issues in applications | Amazon DevOps Guru ⚠️ (no new customers from October 29, 2026; end of support September 30, 2027) |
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

> ⚠️ **Availability:** Amazon Forecast is no longer available to new customers; existing customers can continue to use it ([What Is Amazon Forecast?](https://docs.aws.amazon.com/forecast/latest/dg/what-is-forecast.html)). It is not listed in exam guide 1.2. For forecasting with SageMaker, DeepAR and SageMaker Canvas are alternatives.
- Fully managed time-series forecasting with AutoML; no deep ML expertise needed.
- Can use related data such as holidays, promotions and weather.
- Metrics: MAPE and weighted quantile loss (wQL); explainability available.
- Use cases: retail demand, supply chain, financial planning, workforce planning.

> Exam tip: "forecasting" in a question often points to Amazon Forecast.

### Amazon Kendra

> ⚠️ **Availability:** Amazon Kendra entered maintenance mode on June 30, 2026 and has not been open to new customers since July 30, 2026. AWS recommends Amazon Bedrock Knowledge Bases for similar capabilities ([Amazon Kendra availability change](https://docs.aws.amazon.com/kendra/latest/dg/kendra-availability-change.html)). It is not listed in exam guide 1.2.
- ML-powered intelligent enterprise search; natural-language questions, FAQ matching, indexing documents across repositories, relevance tuning.
- Use cases: enterprise search, customer service, knowledge management, R&D.

| | Amazon Kendra | Amazon OpenSearch Service |
|---|---|---|
| Best for | Enterprise search, natural-language queries, knowledge management | Log and event analysis, full-text search, real-time analytics |
| Strength | ML relevance, NLP, FAQ matching | Large-scale indexing, dashboards |

> Exam tip: "document search service" often points to Kendra. The slides call the comparison service "Amazon Elasticsearch"; AWS renamed it Amazon OpenSearch Service.

## Human review and fraud

### Amazon Augmented AI (A2I)

> ⚠️ **Availability:** Amazon SageMaker A2I is no longer open to new customers; existing customers can continue to use it ([Using Amazon Augmented AI for Human Review](https://docs.aws.amazon.com/sagemaker/latest/dg/a2i-use-augmented-ai-a2i-human-review-loops.html)). It is not listed in exam guide 1.2.
- Adds human review to ML predictions, especially low-confidence ones.
- Integrates with AWS AI services and custom SageMaker models.
- Reviewers: your own team, Mechanical Turk, or third-party vendors.
- Reasons for human review: accuracy and quality assurance, edge cases, ethical or sensitive decisions, continuous improvement.

### Amazon Fraud Detector

> ⚠️ **Availability:** Amazon Fraud Detector is no longer open to new customers as of November 7, 2025. AWS suggests Amazon SageMaker AI, AutoGluon and AWS WAF for similar capabilities ([What is Amazon Fraud Detector?](https://docs.aws.amazon.com/frauddetector/latest/ug/what-is-frauddetector.html)). Learn the concepts (events, detectors, rules, outcomes) as background, but do not expect it to be the recommended choice for a new project. It is not listed in exam guide 1.2.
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

## Service details and distinguishing features

### Distinguishing features

| Service | Detail worth remembering |
|---|---|
| Comprehend | Sentiment can be positive, negative, neutral or **mixed**; custom classification and custom entity recognition for business-specific labels |
| Translate | Custom terminology for brand/industry terms; controls for brevity, formality and profanity masking; batch document translation; auto-detect source language |
| Transcribe | Streaming and batch; custom vocabularies and custom language models; speaker identification (diarization); PII redaction; Call Analytics for sentiment and call categories |
| Polly | Neural TTS; SSML tags for breaks, emphasis, prosody (rate, pitch); lexicons map a word (grapheme) to how it should be spoken (alias) |
| Lex | NLU + automatic speech recognition; multi-turn dialogs; integrates with Lambda, Amazon Connect and Polly |
| Rekognition | Objects and scenes, facial analysis (age range, emotions, landmarks), celebrity recognition |
| Textract | Extracts raw text, forms and tables; keeps table structure; demo shows paystub extraction |
| Personalize | Recipes: User-Personalization, Similar-Items, Trending-Now / Popularity-Count, Personalized-Ranking, Item-Affinity (user segments) |
| Forecast | Related data such as holidays, promotions, weather; MAPE and weighted quantile loss (wQL); explainability |
| Kendra | Natural-language questions, FAQ matching, indexes PDFs, Word, PowerPoint, Excel, HTML; relevance tuning by content attributes |
| A2I | Reviewer choices: own team, Mechanical Turk, third-party vendors; instructions for reviewers; built-in routing workflows |
| Fraud Detector | Components: event, event type, entity, labels, model, rules, detector, outcome; real-time `GetEventPrediction` and batch; EventBridge and Lambda integration; evaluated with AUC |

### Polly SSML example (structure only)

```xml
<speak>
  Welcome to <emphasis level="strong">Amazon</emphasis> Polly!
  <break time="500ms"/>
  <prosody rate="fast" pitch="high">Lifelike</prosody> speech.
</speak>
```

- `<break>` inserts a pause, `<emphasis>` stresses a word, `<prosody>` changes rate or pitch, `<phoneme>` sets pronunciation.
- A lexicon entry maps `<grapheme>AWS</grapheme>` to `<alias>Amazon Web Services</alias>`.

### Transcribe pipeline example

The slides show: MP3 in S3 → Lambda → Transcribe → Lambda → Translate → Lambda → Comprehend → DynamoDB. This chains speech-to-text, translation and insight extraction.

### Fraud Detector model types

| Model type | Best for |
|---|---|
| Online Fraud Insights (OFI) | New account fraud and online payments |
| Transaction Fraud Insights (TFI) | High-volume payment transaction fraud |
| Account Takeover Insights (ATI) | Login and account compromise |

Workflow: explore data → define event → upload historical events → create and train model → create detector with rules and outcomes → get predictions.

### Service status flags

- **Amazon Forecast:** no longer available to new customers; existing customers can continue to use it ([What is Amazon Forecast?](https://docs.aws.amazon.com/forecast/latest/dg/what-is-forecast.html)). Confirmed against AWS documentation.
- **Amazon Personalize:** still listed as an in-scope machine learning service in exam guide 1.2, and its documentation shows no new-customer restriction ([What is Amazon Personalize?](https://docs.aws.amazon.com/personalize/latest/dg/what-is-personalize.html)).
- **Amazon Elastic Inference** (overview slide) is discontinued. Checked against AWS pages: the AWS CLI changelog records a service shutdown notice for Elastic Inference (CLI 1.35.4) and later marks Elastic Inference accelerator parameters as deprecated ([AWS CLI changelog](https://github.com/aws/aws-cli/blob/develop/CHANGELOG.rst)); the old product page now redirects to SageMaker.
- **Amazon Fraud Detector:** no longer open to new customers as of November 7, 2025 ([What is Amazon Fraud Detector?](https://docs.aws.amazon.com/frauddetector/latest/ug/what-is-frauddetector.html)). Added against AWS documentation.
- **Amazon Kendra:** maintenance mode from June 30, 2026; no longer open to new customers from July 30, 2026 ([Amazon Kendra availability change](https://docs.aws.amazon.com/kendra/latest/dg/kendra-availability-change.html)). Added against AWS documentation.
- **Amazon SageMaker A2I:** no longer open to new customers ([Using Amazon Augmented AI for Human Review](https://docs.aws.amazon.com/sagemaker/latest/dg/a2i-use-augmented-ai-a2i-human-review-loops.html)). Added against AWS documentation.
- **Amazon CodeGuru Reviewer:** as of November 7, 2025, you cannot create new repository associations; AWS points to Amazon Q Developer code reviews and Amazon Inspector code scans ([Amazon CodeGuru Reviewer availability change](https://docs.aws.amazon.com/codeguru/latest/reviewer-ug/codeguru-reviewer-availability-change.html)). The CodeGuru Profiler documentation shows no similar notice (checked December 24, 2026). Added against AWS documentation.
- **Amazon DevOps Guru:** will not accept new customers beginning October 29, 2026, and support ends on September 30, 2027 ([Amazon DevOps Guru end of support](https://docs.aws.amazon.com/devops-guru/latest/userguide/devops-guru-end-of-support.html)). Added against AWS documentation.
- **Amazon Q Business:** no longer open to new customers; AWS points to Amazon Quick ([Amazon Q Business availability change](https://docs.aws.amazon.com/amazonq/latest/qbusiness-ug/qbusiness-availability-change.html)).

See the consolidated [service availability table](../../cheat-sheet.md#service-availability) in the cheat sheet.

## Why managed AI services, service details and hardware

### Why managed AI services

Pre-trained services solve specific tasks without building models. They are available across Regions, run across multiple Availability Zones, use optimised hardware, and are usually priced per request, character, minute or token (pay for what you use).

### Service details

| Service | Added detail |
|---|---|
| Amazon Comprehend | Also does part-of-speech tagging, topic modelling, event detection, PII detection and redaction, and **targeted sentiment** for specific entities; real-time (single document) and asynchronous (batch) analysis |
| Amazon Comprehend Medical | Extracts information from clinical text such as physician notes and discharge summaries; detects **protected health information (PHI)**; can analyse transcripts produced by Transcribe |
| Amazon Rekognition | **Custom Labels** trains on your own labelled images (for example logos or products); **content moderation** detects inappropriate content and can use a custom moderation adapter; uncertain cases can go to Amazon A2I; images from S3 or request bytes; video analysis can use Kinesis Video Streams; often triggered by Lambda on S3 upload |
| Amazon Transcribe | Audio formats such as FLAC, MP3, MP4, WAV; batch and streaming; **channel identification** transcribes separate audio channels; custom **vocabulary lists/tables** add words, while **custom language models** add domain context; **toxicity detection** uses speech cues (tone, pitch) and text cues; Call Analytics gives sentiment, talk speed and interruptions; Transcribe Medical handles medical terminology |
| Amazon Textract | Accepts formats such as JPEG, PNG, PDF, TIFF; extracts handwriting; synchronous for most documents, asynchronous for large ones; useful for receipts, ID documents, invoices |
| Amazon Kendra | Concepts: **index**, **data source**, **documents**; data sources sync on a schedule; **incremental learning** uses user feedback to promote preferred results; FAQ use cases |
| Amazon Polly | Voice engines include generative, long-form, neural and standard; **speech marks** give timing of words or sentences for lip-sync or highlighting |
| Amazon Personalize | Data (purchases, ratings, impressions) provided via S3 or API with an Avro schema; APIs such as `GetRecommendations` and `GetPersonalizedRanking` |
| Amazon Lex | Integrates with Lambda, Amazon Connect, Comprehend and Kendra |
| Amazon Augmented AI | High-confidence predictions returned directly; low-confidence ones sent for review; reviewed results can improve the model; integrated with Textract and Rekognition |
| Amazon Mechanical Turk ⚠️ (end of support September 29, 2026) | Crowdsourcing marketplace for **human intelligence tasks (HITs)**; requesters set rewards; worker qualifications can be required; used for labelling, data collection and manual processing; workforce option for Ground Truth and A2I |

### AI hardware

| Hardware | Purpose | Notes from the reference |
|---|---|---|
| GPU EC2 instances (P and G families) | Training and inference | General-purpose accelerated compute |
| AWS Trainium | Training | Designed for large deep learning models; the reference cites cost savings vs comparable GPU instances |
| AWS Inferentia | Inference | Designed for high-throughput, low-cost inference |

From AWS pages: Inf1 instances (first-generation Inferentia) deliver up to 2.3x higher throughput and up to 70% lower cost per inference than comparable EC2 instances, and Inf2 instances offer up to 50% better performance per watt than comparable EC2 instances ([AWS Inferentia](https://aws.amazon.com/machine-learning/inferentia/)). AWS describes Trainium as purpose-built for high-performance training and inference at lower cost ([AWS Trainium](https://aws.amazon.com/machine-learning/trainium/)). Actual savings depend on the workload.

Next: [Applications of foundation models](../gen-ai/foundation-model-applications-and-prompt-engineering.md)

## Services added by exam guide 1.2

- **Amazon Nova:** Amazon's foundation models (understanding, image and video generation, speech), accessed through Amazon Bedrock.
- **AWS Transform:** agentic AI service for modernising and migrating infrastructure, applications and code.
- See [Agentic AI and new AWS generative AI services](../gen-ai/agentic-ai-and-new-aws-genai-services.md).

## Exam-style points from practice sets

- **Multilingual call analytics pipeline:** Amazon Transcribe turns call recordings into text, Amazon Translate converts other languages to one language, and Amazon Comprehend can then extract entities, key phrases or sentiment. Lex builds chatbots and does not analyse existing recordings.
- **Amazon Transcribe custom language model:** trained on domain text to improve accuracy for specialised vocabulary; a custom vocabulary only boosts specific words.
- **Amazon Textract** extracts text, forms and tables from scanned documents such as invoices.
- **Amazon Personalize** gives personalised recommendations, including personalised search ranking.

```mermaid
flowchart LR
    A[Multilingual call recordings] --> B[Amazon Transcribe: speech to text]
    B --> C[Amazon Translate: translate to one language]
    C --> D[Amazon Comprehend: entities, key phrases, sentiment]
    D --> E[Insights for the contact centre]
```

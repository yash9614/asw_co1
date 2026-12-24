# 11 · Cheat Sheet and Flashcards

One page for last-minute revision.

## Service ↔ use case

| Service | Use case |
|---|---|
| Amazon Bedrock | Build GenAI apps with foundation models via API |
| Amazon Q Business | Employee assistant over company data, permission-aware |
| Amazon Q Developer | Coding assistant |
| Amazon SageMaker | Build, train, deploy custom ML models |
| SageMaker JumpStart | Pre-trained and foundation models hub |
| SageMaker Canvas | No-code ML |
| SageMaker Data Wrangler | Visual data preparation |
| SageMaker Feature Store | Store and share features |
| SageMaker Ground Truth | Data labelling, human feedback |
| SageMaker Clarify | Bias detection and explainability |
| SageMaker Model Monitor | Drift monitoring |
| SageMaker Model Cards | Model documentation |
| Amazon Rekognition | Image and video analysis |
| Amazon Textract | Text, forms, tables from documents |
| Amazon Comprehend | NLP: sentiment, entities, key phrases |
| Amazon Transcribe | Speech to text |
| Amazon Polly | Text to speech |
| Amazon Translate | Translation |
| Amazon Lex | Conversational bots |
| Amazon Personalize | Recommendations |
| Amazon Forecast | Time-series forecasting |
| Amazon Kendra | Enterprise search |
| Amazon A2I | Human review |
| Amazon Fraud Detector | Online fraud detection |
| Amazon Macie | Sensitive data discovery in S3 |
| AWS KMS | Encryption keys |
| AWS CloudTrail | API audit logs |
| AWS Artifact | Compliance reports |
| AWS Config | Configuration compliance |
| AWS Audit Manager | Audit evidence |
| PartyRock | No-code GenAI playground |

## Key definitions

| Term | Definition |
|---|---|
| Foundation model | Large pre-trained model adaptable to many tasks |
| Token | Unit of text processed by a model |
| Embedding | Vector representing meaning |
| Context window | Max tokens considered in one request |
| Hallucination | Plausible but false output |
| RAG | Retrieve relevant data and add it to the prompt |
| Fine-tuning | Train further on labelled task data |
| Continued pre-training | Train further on unlabelled domain data |
| RLHF | Align model with human preferences |
| Temperature | Controls randomness |
| Overfitting | Great on training, poor on new data |
| Underfitting | Poor on training and new data |
| Data drift | Input distribution changes over time |
| Prompt injection | Crafted input that overrides instructions |
| Least privilege | Only the permissions needed |

## Metric ↔ task

| Task | Metrics |
|---|---|
| Classification | Accuracy, precision, recall, F1, AUC-ROC |
| Regression | MAE, MAPE, RMSE, R² |
| Forecasting | MAPE, weighted quantile loss |
| Fraud detection (Fraud Detector) | AUC |
| Summarisation | ROUGE |
| Translation | BLEU |
| Semantic similarity | BERTScore |
| Language modelling | Perplexity (lower is better) |
| Business value | Satisfaction, ARPU, conversion, ROI |

## Flashcards

| Question | Answer |
|---|---|
| Validation set is for? | Tuning hyperparameters |
| Test set is for? | Final unbiased evaluation |
| High variance means? | Overfitting |
| High bias (statistical) means? | Underfitting |
| Phone vs online survey difference? | Measurement bias |
| Pixel-level image labelling? | Semantic segmentation |
| Anomaly detection in SageMaker? | Random Cut Forest |
| Forecasting in SageMaker? | DeepAR |
| Large payload, long processing, near real-time? | Asynchronous inference |
| Intermittent traffic, no servers? | Serverless inference |
| Share features? | Feature Store |
| Step-by-step reasoning prompt? | Chain-of-thought |
| What not to include? | Negative prompt |
| Company documents, no retraining? | RAG / Knowledge Bases |
| Employees asking about internal policies? | Amazon Q Business |
| Custom pronunciation? | Polly lexicons |
| Who spoke when? | Transcribe speaker diarization |
| Low-confidence predictions to people? | Amazon A2I |
| Private connectivity? | AWS PrivateLink |
| Data residency means? | Geographic location of data storage/processing |

Practice: [round 1](../practice/practice-questions.md) · [round 2](../practice/practice-questions-round2.md) · [mock exam](../practice/mock-exam.md)

## Iteration 3 additions

| Service / term | Remember |
|---|---|
| Rekognition Custom Labels | Detect your own logos or products |
| Comprehend Medical | Clinical text and PHI detection |
| Transcribe toxicity detection | Speech and text cues |
| Transcribe custom vocabulary vs language model | Words vs domain context |
| Polly speech marks | Timing for lip-sync |
| Kendra incremental learning | Learns from user feedback |
| Mechanical Turk | Crowdsourced human tasks (HITs) |
| Trainium / Inferentia | Training / inference chips |
| Association rule learning (Apriori) | Items bought together |
| RLHF | Human feedback in the reward |
| Continued pre-training | Unlabelled domain data |
| Instruction fine-tuning | Labelled prompt–completion pairs |
| Bedrock invocation logging | Records inputs and outputs |
| Prompt leaking | System prompt or inputs disclosed |
| AWS Artifact Reports / Agreements | Download reports / accept agreements (e.g. BAA) |
| Interpretability vs explainability | Understand directly vs explain with methods |
| Exam scoring | 50 scored + 15 unscored; scaled 100–1,000; pass 700 |

## Iteration 4 additions (exam guide 1.2)

| Service / term | Remember |
|---|---|
| Agentic AI | Plans and acts over multiple steps with tools and memory |
| Model Context Protocol (MCP) | Open standard connecting agents to tools and data |
| Amazon Bedrock AgentCore | Deploy and operate agents securely at scale |
| AgentCore Identity / Policy in AgentCore | Agent identity and access / rules limiting agent actions |
| Strands Agents | Open-source SDK for building agents |
| Kiro | AI-powered development environment |
| Amazon Quick | AI assistant for work: analysis, automation, research (evolved from QuickSight) |
| Amazon Nova | Amazon's foundation models in Bedrock |
| AWS Transform | Agentic modernisation and migration |
| Context engineering | Managing everything in the model's context |
| Prompt caching | Reuse repeated long context: lower latency and input token cost |
| In-context learning | Learn from examples in the prompt, no weight change |
| Model distillation | Smaller student model imitates larger teacher |
| Bedrock Prompt Management | Reusable prompts, variants and versions |
| LLM-as-a-judge | A model scores another model's outputs |
| Task completion rate / cost per interaction | Business alignment metrics for AI apps |
| Generative AI Security Scoping Matrix | Scopes 1–5, from consumer app to self-trained model |
| Confidence scoring / output validation | Hallucination detection |
| Subgroup analysis | Compare performance across demographic groups |
| Serverless inference payload | Up to 4 MB per current AWS docs (slides: 6 MB) |
| Exam question types (guide 1.2) | Multiple choice and multiple response only |

## Iteration 6 additions (from the practice sets)

| Cue | Answer |
|---|---|
| Adapt a pre-trained model to a related task | Transfer learning |
| Document how the model reaches each decision | Interpretable model, e.g. decision tree |
| Locate and label objects in an image | Object detection |
| Search with text or image queries | Multimodal embedding model |
| AWS-managed labelling with an expert workforce | SageMaker Ground Truth Plus |
| Optimise a trained model for target hardware | SageMaker Neo |
| Large payload (1 GB), up to 1 hour, near real time | Asynchronous inference |
| Code suggestions with open-source reference and licence tracking | Amazon Q Developer |
| How much fits in one prompt | Context window |
| Runtime speed of a deployed model | Average response time (latency) |
| Show feature effect for non-technical readers | Partial dependence plot |
| Email when new compliance reports appear | AWS Artifact notifications |
| Bedrock cannot read SSE-KMS encrypted S3 data | Grant the Bedrock role permission to use the KMS key |
| Private VPC to Bedrock without internet | AWS PrivateLink (VPC endpoint) |

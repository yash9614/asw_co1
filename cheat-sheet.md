# Cheat Sheet and Flashcards

One page for last-minute revision.

## Service ↔ use case

| Service | Use case |
|---|---|
| Amazon Bedrock | Build GenAI apps with foundation models via API |
| Amazon Q Business ⚠️ | Employee assistant over company data, permission-aware |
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
| Amazon Forecast ⚠️ | Time-series forecasting (closed to new customers) |
| Amazon Kendra ⚠️ | Enterprise search (closed to new customers) |
| Amazon A2I ⚠️ | Human review (closed to new customers) |
| Amazon Fraud Detector ⚠️ | Online fraud detection (closed to new customers since November 7, 2025) |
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
| Model drift | Deployed model performance declines over time |
| Multiclass vs multi-label | Exactly one of several classes vs several labels on one item |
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
| Employees asking about internal policies? | Amazon Q Business ⚠️ |
| Custom pronunciation? | Polly lexicons |
| Who spoke when? | Transcribe speaker diarization |
| Low-confidence predictions to people? | Amazon A2I |
| Private connectivity? | AWS PrivateLink |
| Data residency means? | Geographic location of data storage/processing |

Practice: [practice tests](practice-exam/tests.md) · [mock exam 1](practice-exam/mock-exam-1.md)

## More services and terms to remember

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

## Exam guide 1.2 terms to remember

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

## Exam-style cues from practice sets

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

## Service availability

Some services taught in these notes are no longer open to new AWS customers. They can still appear as background or in older material, so learn what they do, but know their status. None of the services below is in the in-scope list of exam guide 1.2, except AWS Data Exchange, which is still listed, and Amazon Q, which appears in this repository as background. Status checked against AWS documentation on December 25, 2026.

| Service | Status | Suggested alternative named by AWS | Source | In exam guide 1.2? |
|---|---|---|---|---|
| Amazon Fraud Detector | No longer open to new customers as of November 7, 2025 | Amazon SageMaker AI, AutoGluon, AWS WAF | [What is Amazon Fraud Detector?](https://docs.aws.amazon.com/frauddetector/latest/ug/what-is-frauddetector.html) | No |
| Amazon Forecast | No longer available to new customers; existing customers can continue | (not stated on the page) | [What Is Amazon Forecast?](https://docs.aws.amazon.com/forecast/latest/dg/what-is-forecast.html) | No |
| Amazon Kendra | Maintenance mode from June 30, 2026; no longer open to new customers from July 30, 2026 | Amazon Bedrock Knowledge Bases | [Amazon Kendra availability change](https://docs.aws.amazon.com/kendra/latest/dg/kendra-availability-change.html) | No |
| Amazon SageMaker A2I | No longer open to new customers; existing customers can continue | (not stated on the page) | [Using Amazon Augmented AI for Human Review](https://docs.aws.amazon.com/sagemaker/latest/dg/a2i-use-augmented-ai-a2i-human-review-loops.html) | No |
| Amazon Q Business | No longer open to new customers | Amazon Quick | [Amazon Q Business availability change](https://docs.aws.amazon.com/amazonq/latest/qbusiness-ug/qbusiness-availability-change.html) | No (Amazon Quick is listed) |
| Amazon CodeGuru Reviewer | No new repository associations since November 7, 2025 | Amazon Q Developer code reviews, Amazon Inspector code scans | [Amazon CodeGuru Reviewer availability change](https://docs.aws.amazon.com/codeguru/latest/reviewer-ug/codeguru-reviewer-availability-change.html) | No |
| Amazon CodeGuru Profiler | No availability notice found in its documentation | – | [What is Amazon CodeGuru Profiler?](https://docs.aws.amazon.com/codeguru/latest/profiler-ug/what-is-codeguru-profiler.html) | No |
| Amazon DevOps Guru | No new customers beginning October 29, 2026; end of support September 30, 2027 | Amazon CloudWatch, Amazon DevOps Agent | [Amazon DevOps Guru end of support](https://docs.aws.amazon.com/devops-guru/latest/userguide/devops-guru-end-of-support.html) | No |
| Amazon SageMaker Ground Truth | No longer open to new customers; existing customers can continue | – | [Amazon SageMaker Ground Truth](https://docs.aws.amazon.com/sagemaker/latest/dg/sms.html) | No |
| Amazon SageMaker Ground Truth Plus | Reached end of support on June 30, 2026 | – | [AWS service availability updates, June 30, 2026](https://aws.amazon.com/about-aws/whats-new/2026/06/aws-service-availability/) | No |
| Amazon SageMaker Clarify | No longer open to new customers; existing customers can continue | AWS-published monitoring solutions, SHAP, Amazon Bedrock Evaluations | [Clarify availability change](https://docs.aws.amazon.com/sagemaker/latest/dg/clarify-availability-change.html) | No |
| Amazon SageMaker Model Monitor | No longer open to new customers; existing customers can continue | – | [Amazon SageMaker Model Monitor](https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor.html) | No |
| Amazon Mechanical Turk | Reached end of support on September 29, 2026 | – | [AWS service availability updates, September 29, 2026](https://aws.amazon.com/about-aws/whats-new/2026/09/aws-service-availability/) | No |
| Amazon Bedrock Agents | Now Amazon Bedrock Agents Classic; no longer open to new customers from July 30, 2026 | Amazon Bedrock AgentCore | [Amazon Bedrock Agents Classic maintenance mode](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-classic-maintenance-mode.html) | No (AgentCore is listed) |
| AWS Data Exchange | Entering sunset; all customer access closes February 28, 2028 | – | [AWS service availability updates, December 15, 2026](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-service-availability-updates/) | Yes (still listed in guide 1.2) |
| Amazon Elastic Inference | Discontinued | SageMaker | See [Service status flags](section/aws-managed-ai-services/aws-managed-ai-services.md#service-status-flags) | No |

Amazon Personalize is still in scope and its documentation shows no new-customer restriction.

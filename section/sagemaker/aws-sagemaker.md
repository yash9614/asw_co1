# Amazon SageMaker

SageMaker appears across Domain 1 (ML lifecycle, task 1.3) and Domain 4/5 (bias, explainability, governance). Source: PDF 2 (SageMaker deep dive, parts 1–4).

## Overview

Amazon SageMaker is a fully managed service for building, training and deploying ML models, covering data preparation, training, tuning, deployment and monitoring.

## Tools suite

| Tool | Purpose | Exam keyword |
|---|---|---|
| SageMaker Studio | Unified IDE (JupyterLab, RStudio) for end-to-end ML; requires a SageMaker domain | IDE |
| SageMaker Data Wrangler | Visual data preparation and feature engineering; 300+ transforms; import from S3, Redshift, Athena; quick model; export to S3 or generate code | Data preparation, ETL |
| SageMaker Feature Store | Managed repository to store, share and reuse features; online (low-latency inference) and offline (training) stores; historical values | Share and manage features |
| SageMaker Ground Truth | Build labelled datasets with human labelling; human feedback (RLHF); workforce options: Mechanical Turk, vendors, own team | Human review, labelling, RLHF |
| SageMaker Automatic Model Tuning | Runs many training jobs to find the best hyperparameters for an objective metric | Hyperparameter optimisation |
| SageMaker Clarify | Detect bias and explain predictions (SHAP values, global and local explanations, partial dependence plots); foundation model evaluation | Bias, explainability |
| SageMaker Model Cards | Document intended use, risk rating, training details and metrics; immutable record for audits | Documentation, compliance |
| SageMaker Model Dashboard | Central view of models integrating Model Monitor, lineage tracking and CloudWatch | Governance overview |
| SageMaker Role Manager | Manage permissions for ML personas (data scientist, MLOps, compute role); integrates with IAM; least privilege | Permissions |
| SageMaker Model Monitor | Monitor data quality, model quality, bias drift and feature attribution drift; alerts | Drift, monitoring |
| SageMaker Model Registry | Catalog and version models, attach metadata, group in collections | Versioning |
| SageMaker Pipelines | Orchestrate ML workflows with steps; reproducibility | CI/CD, MLOps |
| SageMaker JumpStart | Foundation models, built-in algorithms and prebuilt solutions | Pre-trained models |
| SageMaker Canvas | No-code ML with a visual interface; generative AI assistance | No code |
| MLflow on SageMaker | Open-source experiment tracking (tracking, projects, models, registry) | Experiment tracking |

## Built-in algorithms

| Problem type | Algorithm |
|---|---|
| Tabular classification / regression | k-NN, Linear Learner, XGBoost |
| Time-series forecasting | DeepAR |
| Dimensionality reduction | PCA |
| Anomaly detection | Random Cut Forest |
| Clustering | K-means |
| Text summarisation | Sequence-to-sequence |
| Image classification | Image classification |
| Object detection | Object detection |
| Semantic segmentation | Semantic segmentation |

## Deployment and inference options

| Option | Latency | Payload | Processing time | Use case |
|---|---|---|---|---|
| Real-time | Milliseconds to seconds | Up to 6 MB | Up to 60 s | Web/mobile apps, chatbots; always-on instances |
| Serverless | Low, but cold starts possible | Up to 6 MB (slides); up to 4 MB per current AWS docs | Up to 60 s | Intermittent or unpredictable traffic; scales to zero |
| Asynchronous | Near real-time | Up to 1 GB | Up to 1 hour | Large payloads or long processing; queued requests, results in S3; can scale to zero |
| Batch transform | Minutes to hours | Large datasets | Up to hours | Bulk scoring; no persistent endpoint |

Limits checked against the AWS documentation against AWS documentation ([Supported features](https://docs.aws.amazon.com/sagemaker/latest/dg/model-deploy-feature-matrix.html)): real-time payload under 6 MB with a request timeout under 60 seconds; serverless payload up to 4 MB (see the correction below); asynchronous payload up to 1 GB with processing up to one hour; batch transform up to 100 MB per invocation.

**Correction:** the slides give a 6 MB serverless payload. Current AWS documentation lists the serverless payload as **up to 4 MB** (under 60 seconds timeout) ([Invoke a serverless endpoint](https://docs.aws.amazon.com/sagemaker/latest/dg/serverless-endpoints-invoke.html)). The table above keeps the slide value; use 4 MB.

## Pipelines steps

Processing (data prep, feature engineering), Training, AutoML, Tuning, Model (create/register), ClarifyCheck (bias and explainability drift vs baseline), QualityCheck (data and model quality vs baseline), Condition (branch on a score), and others.

```mermaid
flowchart LR
    S3[(Amazon S3 data)] --> P[Processing]
    P --> T[Training]
    T --> E[Evaluation]
    E --> C{Condition: score OK?}
    C -->|Yes| R[Register in Model Registry]
    C -->|No| P
    R --> D[Deploy endpoint]
    D --> M[Model Monitor]
```

## Model Monitor types

- **Data quality:** drift in input data.
- **Model quality:** drift in accuracy (needs ground-truth labels).
- **Bias drift:** bias in predictions, using Clarify.
- **Feature attribution drift:** changes in feature contributions to predictions.

Proactive actions: retrain the model, audit upstream systems, fix data quality issues.

## Clarify explainability

- Supports tabular, NLP and computer vision models.
- **Global explanations** show feature importance across the dataset; **local explanations** explain a single prediction.
- Uses SHAP values; partial dependence plots show how changing a feature affects predictions.
- Use cases: building trust, debugging, regulatory compliance, fairness checks before deployment.

## Exam keyword mapping (from the slides)

| Phrase in question | Likely answer |
|---|---|
| Data preparation, ML data ETL | SageMaker Data Wrangler |
| Human review, RLHF, data labelling | SageMaker Ground Truth |
| Share and manage features | SageMaker Feature Store |
| Bias detection, explainability | SageMaker Clarify |
| Document model details for audit | SageMaker Model Cards |
| Drift detection in production | SageMaker Model Monitor |
| Orchestrate ML workflow | SageMaker Pipelines |
| No-code ML | SageMaker Canvas |
| Pre-trained / foundation models hub | SageMaker JumpStart |

## SageMaker features in more detail

### Built-in algorithms: when each fits

| Algorithm | Typical problem | Clue in a question |
|---|---|---|
| Linear Learner | Linear/logistic regression for regression or binary/multi-class classification on tabular data | "linear", simple baseline on tabular data |
| k-nearest neighbours (k-NN) | Classification or regression using nearby points | "nearest", similarity-based |
| XGBoost | High-accuracy gradient boosting on tabular classification/regression | "tabular", "boosting" |
| DeepAR | Probabilistic forecasting of many related time series | "forecast" with SageMaker |
| PCA | Reduce the number of features | "dimensionality reduction" |
| Random Cut Forest (RCF) | Find anomalous points in tabular data | "anomaly" |
| K-means | Group similar records | "cluster", "segment" |
| Sequence-to-sequence | Text summarisation and speech-to-text | "summarise" |
| Image classification | Assign a label to a whole image | "classify images" |
| Object detection | Locate and label objects with bounding boxes | "locate objects" |
| Semantic segmentation | Label every pixel | "pixel-level" |

### Automatic Model Tuning (AMT)

- Hyperparameters control the training process and affect performance.
- You define the hyperparameters to tune and their ranges, and the **objective metric** to optimise (for example accuracy or loss).
- SageMaker runs multiple training jobs with different values and finds the best combination. The console lists each job with its objective metric value.

### Inference option details

- **Real-time:** one prediction per request, choose an instance type balancing cost per hour and performance; suited to chatbots and recommendations.
- **Serverless:** configure memory size and maximum concurrent invocations; scales down to zero when idle; tolerates cold starts.
- **Asynchronous:** the request is queued; the response returns an identifier and output location; input and output in S3; can send a notification when done; scales to zero.
- **Batch transform:** input in S3 (CSV or JSON), output written to S3, no persistent endpoint.
- The comparison table in the slides lists batch transform at up to 100 MB per invocation. Confirmed against AWS documentation: batch transform payload size is up to 100 MB ([Supported features](https://docs.aws.amazon.com/sagemaker/latest/dg/model-deploy-feature-matrix.html)).

### Data Wrangler details

- Imports from S3, Redshift, Athena, on-premises databases and third-party sources.
- Data preview shows structure, missing values and outliers.
- 300+ built-in transforms: missing data handling, normalisation, encoding, datetime featurisation, balancing data, dimensionality reduction, custom formulas, Pandas/PySpark/SQL.
- **Quick Model** estimates the predictive power of the data using a train/validation split and shows accuracy, feature importance and a confusion matrix.
- Export to S3 or a SageMaker pipeline, and generate code to reproduce the transforms.

### Feature Store details

Stores features from streaming and batch sources, gives access to historical feature values (point-in-time), and offers an **online store** for low-latency inference and an **offline store** for training.

### Clarify details

- Detects bias in data before training and in models after training.
- Explainability supports tabular, NLP and computer vision models; **global** explanations show feature importance across the dataset, **local** explanations explain one prediction.
- Uses SHAP values; partial dependence plots show how changing a feature value affects predictions.
- Foundation model evaluation can use automatic evaluation or human work teams (AWS-managed or your own workforce).
- Bias example question in the slides: phone survey responses show higher satisfaction than online forms → **measurement bias** (the collection method differs).

### Governance tools

- **Model Cards:** intended use, risk rating, training details, performance; immutable record for audits.
- **Model Dashboard:** unified view for administrators, model risk managers and business leaders; integrates Model Monitor, ML lineage tracking and CloudWatch; alerts on deviations.
- **Role Manager:** three preconfigured personas (data scientist, MLOps, SageMaker compute role), custom roles, IAM integration, least privilege.
- **Ground Truth:** built-in labelling workflows; workforce options are Amazon Mechanical Turk, third-party vendors or your own workforce; supports human feedback (RLHF).
- **Canvas:** no-code predictions; integrates with Model Registry; generative AI assistance.
- **JumpStart:** foundation models, built-in algorithms with pre-trained models, solutions, and ML artifact sharing.
- **MLflow on SageMaker:** components are Tracking, Projects, Models and Registry; integrates with the SageMaker Model Registry.

### Pipeline steps (slides)

Processing, Training, AutoML, Tuning, Model (create or register), ClarifyCheck (data bias, model bias, explainability vs baseline), QualityCheck (data and model quality vs baseline), plus condition steps that branch on a score.

Next: [AWS AI services](../aws-managed-ai-services/aws-managed-ai-services.md)

## SageMaker across the ML lifecycle

- SageMaker covers data collection and preparation, building, training and tuning, deployment, and monitoring in one managed service.
- JumpStart supports fine-tuning pre-trained and foundation models with your data.
- Data Wrangler can balance datasets, which can help reduce bias before training.
- Ground Truth and A2I can use the Mechanical Turk workforce for labelling and review.

## Naming and pipeline services

- **Amazon SageMaker AI:** Amazon SageMaker was renamed Amazon SageMaker AI on December 3, 2024 ([What is Amazon SageMaker AI?](https://docs.aws.amazon.com/sagemaker/latest/dg/whatis.html)). Exam guide 1.2 uses "Amazon SageMaker AI". The content of this note still applies.
- **Services for each stage of an AI/ML pipeline (task 1.3):** the guide names Amazon Bedrock, Amazon Quick, Kiro and SageMaker AI as examples. SageMaker AI covers data preparation, training, deployment and monitoring; Bedrock gives API access to foundation models; Kiro is an AI development environment for building software; Amazon Quick helps business users analyse data and automate work. See [Agentic AI and new AWS generative AI services](../gen-ai/agentic-ai-and-new-aws-genai-services.md).
- **Inference options:** the guide lists batch, real-time, asynchronous and serverless inferencing in task 1.1. See the table at the top of this note.

## Exam-style points from practice sets

- **Availability (checked December 25, 2026):** SageMaker Ground Truth, Clarify and Model Monitor are no longer open to new customers; Ground Truth Plus reached end of support on June 30, 2026; Amazon Mechanical Turk reached end of support on September 29, 2026. Learn what these features do, but do not treat them as choices for a new project. See the [service availability table](../../cheat-sheet.md#service-availability).
- **SageMaker Ground Truth Plus:** a turnkey data labelling service. You upload data and labelling requirements to Amazon S3, and AWS sets up the workflow and uses an expert workforce (Amazon-employed or vetted vendors) to label it, so you do not build labelling apps or manage labellers. Ground Truth, by contrast, lets you choose your own workforce, vendors or Mechanical Turk ([Ground Truth Plus](https://docs.aws.amazon.com/sagemaker/latest/dg/gtp.html)). Human review in labelling helps reduce incorrect annotations.
- **SageMaker Neo:** compiles and optimises trained models to run faster and use less memory on cloud instances and edge devices ("train once, run anywhere") ([SageMaker Neo](https://docs.aws.amazon.com/sagemaker/latest/dg/neo.html)). Exam cue: "optimise a trained model for performance on target hardware".
- **SageMaker Model Governance:** the umbrella name for governance features such as Model Cards, the Model Registry, Role Manager and the Model Dashboard, used to document, track and control models.
- **Serverless deployment:** SageMaker Serverless Inference hosts a model without managing servers and scales with demand, which suits teams with little infrastructure experience. A standard SageMaker endpoint is managed but still uses instances you choose.
- **Monitoring:** use Model Monitor for model quality and drift; Amazon CloudWatch is the general, scalable service for metrics and logs of ML systems and endpoints.
- **Choosing an inference option:**

```mermaid
flowchart TD
    A[Deploy a model for inference] --> B{Are results needed right away?}
    B -->|No, score large datasets offline| C[Batch transform]
    B -->|Yes| D{Payload up to 1 GB or processing up to 1 hour?}
    D -->|Yes| E[Asynchronous inference]
    D -->|No| F{Traffic intermittent, cold starts acceptable, no servers to manage?}
    F -->|Yes| G[Serverless inference]
    F -->|No, steady low-latency traffic| H[Real-time inference]
```

**Go deeper**: [SageMaker inference deep dive](../../deep-dives/sagemaker-inference.md)

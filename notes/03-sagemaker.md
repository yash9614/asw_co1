# 03 · Amazon SageMaker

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
| Serverless | Low, but cold starts possible | Up to 6 MB | Up to 60 s | Intermittent or unpredictable traffic; scales to zero |
| Asynchronous | Near real-time | Up to 1 GB | Up to 1 hour | Large payloads or long processing; queued requests, results in S3; can scale to zero |
| Batch transform | Minutes to hours | Large datasets | Up to hours | Bulk scoring; no persistent endpoint |

Limits are those given in the slides; AWS can change them, so check current documentation.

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

Next: [04 · AWS AI services](04-aws-ai-services.md)

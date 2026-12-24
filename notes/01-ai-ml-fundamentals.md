# 01 · Fundamentals of AI and ML (Domain 1, 20%)

Covers exam task statements 1.1 (basic concepts and terminology), 1.2 (practical use cases) and 1.3 (ML development lifecycle). Sources: PDF 1 (course outline, algorithms, feature engineering, metrics) and PDF 2 (ML lifecycle, SageMaker).

## Key terms

| Term | Meaning |
|---|---|
| Artificial intelligence (AI) | Systems that perform tasks that normally need human intelligence |
| Machine learning (ML) | A subset of AI where models learn patterns from data instead of being explicitly programmed |
| Deep learning | A subset of ML using multi-layer neural networks; strong on images, audio and text |
| Neural network | Layers of connected nodes that transform inputs into outputs |
| Model | The learned function that maps inputs to predictions |
| Algorithm | The procedure used to learn a model from data |
| Training | Learning model parameters from data |
| Inferencing | Using a trained model to make predictions on new data |
| Bias (fairness sense) | Systematic error that leads to unfair outcomes for some groups |
| Fit | How well a model captures the patterns in the data |
| Large language model (LLM) | A large model trained on text that understands and generates language |

```mermaid
flowchart LR
    AI[Artificial intelligence] --> ML[Machine learning]
    ML --> DL[Deep learning]
    DL --> GEN[Generative AI and foundation models]
```

## Types of data

| Dimension | Types | Notes |
|---|---|---|
| Labels | Labeled, unlabeled | Labeled data has the correct output; needed for supervised learning |
| Structure | Structured (tables), unstructured (text, images, audio) | Unstructured data needs feature extraction such as tokenization or edge detection |
| Shape | Tabular, time-series, image, text | Choice of algorithm depends on the shape |

**Data splits**

| Split | Typical share | Purpose |
|---|---|---|
| Training | 60–80% | Learn relationships between inputs and outputs |
| Validation | 10–20% | Tune hyperparameters and check for overfitting |
| Test | 10–20% | Unbiased final evaluation on unseen data |

## Learning types

| Type | Data | Goal | Examples |
|---|---|---|---|
| Supervised – classification | Labeled | Predict a category | Spam detection, fraud detection, loan approval, crop disease detection |
| Supervised – regression | Labeled | Predict a number | House prices, stock prices, delivery times |
| Unsupervised – clustering | Unlabeled | Group similar records | Customer segmentation with K-means |
| Unsupervised – dimensionality reduction | Unlabeled | Reduce features while keeping information | PCA, e.g. compressing images |
| Unsupervised – anomaly detection | Unlabeled | Find unusual records | Fraud detection with Isolation Forest or Random Cut Forest |
| Semi-supervised | Few labeled + many unlabeled | Learn when labels are expensive | Medical image diagnosis with a small labeled set |
| Self-supervised | Unlabeled | Create labels from the data itself (pretext task), then adapt to a downstream task | BERT and GPT predicting missing words; Wav2Vec on audio; medical imaging, genomics |
| Reinforcement learning | Rewards from an environment | Learn actions that maximise cumulative reward | Robotics, games |

**Reinforcement learning components:** agent (learner), environment, state, action, reward. The agent explores, receives rewards or penalties, and learns a policy that maximises reward over time.

**Binary classification** predicts one of two outcomes (spam/not spam, churn/stay, fraud/legit). Common algorithms: logistic regression, decision trees, SVM, neural networks.

## Models and algorithms to recognise

| Name | Known for |
|---|---|
| GPT | Generating human-like text or code |
| BERT | Understanding context in both directions; classification and extraction |
| Transformer | Architecture behind modern LLMs; self-attention lets it weigh relationships across a whole sentence |
| Diffusion models | Text-to-image generation |
| GAN | Generator vs discriminator; synthetic data and data augmentation |
| RNN | Sequential data: speech recognition, time series |
| WaveNet | Generating raw audio waveforms; speech synthesis |
| ResNet | Image recognition, object detection, facial recognition |
| SVM | Classification and regression |
| XGBoost | Fast, high-performing gradient boosting on tabular data |
| K-means, PCA, Isolation Forest | Clustering, dimensionality reduction, anomaly detection |

## Transformers, diffusion models and GANs

- **Transformer:** input text is split into tokens, mapped to embeddings, passed through self-attention (which focuses on related words, such as "cat" and "mat") and feed-forward layers, then produces output tokens.
- **Diffusion:** in *forward diffusion* noise is gradually added to an image; the model learns to predict and remove that noise. In *reverse diffusion* it starts from random noise and denoises step by step, guided by a text prompt, to create an image.
- **GAN:** a generator creates synthetic samples and a discriminator judges real vs fake. They train against each other until generated data looks realistic.
- **Multimodal models** accept or produce more than one type of data, such as text-to-image or text-to-video.

## Feature engineering and EDA

- **Exploratory data analysis (EDA):** analyse and visualise data with histograms, scatter plots and box plots to understand structure, correlations and outliers before training.
- **Scaling:** min-max scaling maps values to $[0, 1]$:

$$x' = \frac{x - x_{min}}{x_{max} - x_{min}}$$

- **Encoding:** one-hot encoding turns categories (for example Detached, Semi-Detached, Terraced) into binary vectors such as $[1,0,0]$.
- **Unstructured data:** tokenization splits text into tokens; TF-IDF converts text into numerical features. For images, edge detection and colour histograms extract features.
- AWS tools: **SageMaker Data Wrangler** (visual preparation, 300+ transforms) and **SageMaker Feature Store** (store and share features). See [03 · SageMaker](03-sagemaker.md).

## Model fit, bias and variance

| Situation | Training performance | New data | Typical cause |
|---|---|---|---|
| Overfitting | Excellent | Poor | Model too complex; captures noise |
| Underfitting | Poor | Poor | Model too simple; weak features or data |
| Balanced | Good | Good | Right complexity |

- **High variance:** predictions change a lot with small changes in training data → overfitting. Reduce with more data, cross-validation, feature selection or a simpler model.
- **High bias (statistical sense):** model is too simple to capture the trend → underfitting.
- **Low bias and low variance:** balanced model that generalises.

> Trap: "bias" can mean statistical bias (underfitting) or fairness bias (unfair outcomes). Read the question context.

## Bias types (fairness)

| Bias | Meaning | Example |
|---|---|---|
| Selection bias | Training data is not representative of the population | Training a loan model only on approved loans |
| Sampling bias | Some groups over- or under-represented | Facial recognition trained mostly on one ethnic group |
| Measurement bias | Errors or inconsistency in data collection | Faulty sensor; phone surveys scoring higher than online forms |
| Confirmation bias | Reinforcing existing beliefs or patterns | Historical hiring data favouring certain demographics |
| Algorithmic bias | Bias from model design | Model choices that disadvantage a group |

Reduce bias with diverse, representative data, consistent collection, bias detection tools such as **SageMaker Clarify**, and regular audits.

## Inferencing types

| | Real-time | Batch |
|---|---|---|
| Latency | Milliseconds to seconds | Minutes to hours |
| Data volume | Small, one or few records | Large (GB/TB) |
| Resources | Continuous | Scheduled |
| Use cases | Fraud detection, chatbots, recommendations, autonomous vehicles | Monthly churn prediction, sales forecasting |

**Edge inferencing** runs the trained model close to the data source (autonomous vehicles, wearables, smart factories). Advantages: low latency, better privacy, bandwidth efficiency. Disadvantages: limited resources, maintenance, complexity. **Small language models** (TinyBERT, DistilBERT) suit mobile and edge devices.

SageMaker inference options (real-time, serverless, asynchronous, batch) are compared in [03 · SageMaker](03-sagemaker.md).

## ML development lifecycle

```mermaid
flowchart LR
    A[Business problem] --> B[Data collection]
    B --> C[EDA]
    C --> D[Data preparation and feature engineering]
    D --> E[Model training]
    E --> F[Hyperparameter tuning]
    F --> G[Evaluation]
    G -->|not good enough| D
    G --> H[Deployment]
    H --> I[Monitoring]
    I -->|drift or decay| E
```

- **Data sources:** streaming (Kinesis Data Streams, Amazon MSK) and batch (Amazon S3 data lake, databases, warehouses), processed with Glue, Kinesis Data Firehose or Data Pipeline.
- **Model sources:** open-source pre-trained models (for example from SageMaker JumpStart or Hugging Face) or custom-trained models.
- **Using a model in production:** a managed API service (SageMaker endpoints, Bedrock, AI services) or a self-hosted API.
- **MLOps:** experimentation, repeatable processes, scalable systems, managing technical debt, production readiness, monitoring and retraining. SageMaker Pipelines, Model Registry and Model Monitor support this.

## Evaluation metrics

**Confusion matrix terms:** TP (correctly predicted positive), TN (correctly predicted negative), FP (predicted positive but actually negative), FN (predicted negative but actually positive).

$$\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN}$$

$$\text{Precision} = \frac{TP}{TP + FP}, \qquad \text{Recall} = \frac{TP}{TP + FN}$$

$$F1 = \frac{2 \cdot \text{Precision} \cdot \text{Recall}}{\text{Precision} + \text{Recall}}$$

Worked example from the slides: out of 100 emails, TP = 50, TN = 35, FP = 5, FN = 10 → accuracy 0.85, precision $50/55 \approx 0.91$, recall $50/60 \approx 0.83$, F1 $\approx 0.87$.

- **AUC-ROC:** area under the curve of true positive rate vs false positive rate; 0.5 is random guessing, 1.0 is perfect.
- **Sensitivity** is recall; **specificity** is the ability to avoid false positives among negatives.

**Regression metrics**

| Metric | Meaning |
|---|---|
| MAE | Average absolute error |
| MAPE | Average error as a percentage; comparable across scales |
| RMSE | Square root of average squared error; penalises large errors |
| $R^2$ | Share of variance explained; 1 is perfect, 0 means no predictive power |

MAE example: actual 15, 20, 25 °C and predicted 16, 18, 23 °C → absolute errors 1, 2, 2 → MAE $= 5/3 \approx 1.67$.

> Exam tip: MAE, MAPE and RMSE measure error; $R^2$ measures explained variance.

**Business metrics:** user satisfaction, average revenue per user (ARPU), conversion rate, cross-domain performance, efficiency, cost per user, development cost, customer feedback, ROI. A model can have good technical metrics but fail on business value, or vice versa.

## When not to use ML (anti-patterns)

- Not enough data: no data means nothing to learn.
- The problem has fixed rules, such as calculating sales tax.
- A simple program or if-else logic solves it.
- It is a straightforward probability calculation.

> Exam tip: for rule-based workflows, services such as AWS Lambda may be the answer; use ML only when prediction or pattern discovery is needed.

Next: [02 · Generative AI fundamentals](02-generative-ai-fundamentals.md)

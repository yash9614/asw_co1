# AI and Machine Learning Introduction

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

### Core capabilities of AI

AI systems combine several abilities that normally need human intelligence:

- **Perception:** make sense of images, sound or sensor input, for example recognising objects in a camera feed.
- **Reasoning:** draw conclusions from facts and rules.
- **Learning:** improve from data and experience.
- **Problem solving:** find a way to reach a goal.
- **Decision making:** choose an action, for example approving or declining a loan.

Common uses include computer vision for driver assistance, facial recognition, fraud detection and intelligent document processing.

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
| Semi-supervised | Few labeled + many unlabeled | Learn when labels are expensive | Medical image diagnosis with a small labeled set; **pseudo-labeling** |
| Self-supervised | Unlabeled | Create labels from the data itself (pretext task), then adapt to a downstream task | BERT and GPT predicting missing words; Wav2Vec on audio; medical imaging, genomics |
| Reinforcement learning | Rewards from an environment | Learn actions that maximise cumulative reward | Robotics, games |

**Reinforcement learning components:** agent (learner), environment, state, action, reward. The agent explores, receives rewards or penalties, and learns a policy that maximises reward over time.

**Binary classification** predicts one of two outcomes (spam/not spam, churn/stay, fraud/legit). Common algorithms: logistic regression, decision trees, SVM, neural networks.

### Classification types

| Type | Output | Example |
|---|---|---|
| **Binary classification** | One of two classes | Spam or not spam; fraud or legitimate |
| **Multiclass classification** | Exactly one of three or more classes | Sorting a photo as a cat, a dog or a bird; recognising a handwritten digit from 0 to 9 |
| **Multi-label classification** | One or more labels for the same item | A film tagged as both action and comedy; a document tagged as both urgent and financial |

The clue for multi-label is that the labels are not mutually exclusive.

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

### Neural networks: layers and neurons

A **neural network** is built from connected units called **neurons** (nodes), arranged in layers. Each neuron receives values, combines them with learned weights and passes a result to the next layer. Training adjusts those connections so the network captures patterns in the data.

| Layer | Role |
|---|---|
| **Input layer** | Receives the raw features; each input neuron corresponds to one feature. It does not transform the data |
| **Hidden layers** | Compute intermediate representations and extract features. Several hidden layers make a network **deep**, which is why the field is called deep learning |
| **Output layer** | Produces the prediction: typically one value for regression, or one score per class for classification |

Deep learning usually needs **large datasets**, **accelerated hardware such as GPUs** and **significant training time**. Unlike many traditional ML methods, it can learn useful features from raw data instead of relying only on manually engineered features.

## Feature engineering and EDA

- **Exploratory data analysis (EDA):** analyse and visualise data with histograms, scatter plots and box plots to understand structure, correlations and outliers before training.
- **Scaling:** min-max scaling maps values to $[0, 1]$:

$$x' = \frac{x - x_{min}}{x_{max} - x_{min}}$$

- **Encoding:** one-hot encoding turns categories (for example Detached, Semi-Detached, Terraced) into binary vectors such as $[1,0,0]$.
- **Unstructured data:** tokenization splits text into tokens; TF-IDF converts text into numerical features. For images, edge detection and colour histograms extract features.
- Feature engineering is often grouped into three kinds of work:
  - **Feature extraction (creation):** derive new features from raw data, for example age from a birth date, the hour from a timestamp, or price per square foot from price and area.
  - **Feature selection:** keep the features that matter and drop redundant or irrelevant ones, which can make a model simpler and easier to interpret.
  - **Feature transformation:** change how features are represented, for example scaling numbers to a common range or encoding categories, so that algorithms train more effectively.

- AWS tools: **SageMaker Data Wrangler** (visual preparation, 300+ transforms) and **SageMaker Feature Store** (store and share features). See [SageMaker](../sagemaker/aws-sagemaker.md).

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

SageMaker inference options (real-time, serverless, asynchronous, batch) are compared in [SageMaker](../sagemaker/aws-sagemaker.md).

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

## More detail on models, workflow and metrics

### Small vs large language models (slide: edge inferencing)

| | Small language models (SLMs) | Large language models (LLMs) |
|---|---|---|
| Strengths | Lightweight, fast, low compute and memory | High accuracy, handle complex tasks, wide range of tasks |
| Limits | Good for simpler tasks | Higher compute and memory needs |
| Use cases | Mobile apps, edge devices | Content creation, customer support |
| Examples | TinyBERT, DistilBERT | GPT-4, Amazon Titan |

### ML workflow details (slide: machine learning workflow)

- **Streaming sources:** IoT sensors, social APIs, clickstreams, logs and alerts → Kinesis Data Streams or Amazon MSK → data lake (Amazon S3).
- **Batch sources:** databases, data warehouses, periodic batches → AWS Data Pipeline, Kinesis Data Firehose, AWS Glue → data lake.
- **Data ETL:** cleaning, validation, formatting, profiling, versioning → split into training, validation and test sets.
- **Model engineering:** model evaluation (model selection) and model training (hyperparameter tuning), then model packaging: deploy format, packaging, versioning.
- **Model deployment:** build and integration testing, deployment, then monitoring and logging, which feeds back into retraining.

### Data preparation details

- The slides show one-hot encoding house types (Detached, Semi-Detached, Terraced, Apartment) into binary vectors, and min-max scaling numeric columns to $[0, 1]$.
- EDA uses scatter plots to see correlation (strong/weak positive, strong/weak negative, none) and to spot outliers before training.
- Text example: a product review is tokenized and converted with TF-IDF into numeric features for sentiment analysis. Image features include edge detection and colour histograms.

### Semi-supervised learning and pseudo-labeling

- Start with a small labelled set and a large unlabelled set.
- Train a model on the labelled examples, then use it to assign labels to the unlabelled examples. These generated labels are called **pseudo-labels**.
- Retrain on the combined data. This is useful when labelling is costly but unlabelled data is plentiful.
- Difference from self-supervised learning: semi-supervised learning starts from some human-provided labels, while self-supervised learning creates its training signal from the data itself.

### Self-supervised learning: two steps

1. **Pretext task:** the model learns useful representations from unlabeled data using pseudo-labels generated from the data itself (for example, predicting masked words).
2. **Downstream task:** the learned representation is reused for a specific task, such as classifying medical images.

Use cases from the slides: NLP (BERT, GPT), speech (Wav2Vec), medical imaging, genomics, electronic health records, drug discovery.

### Metrics: more exam points

- **AUC interpretation** in the slides: roughly 0.9–1 excellent, 0.8–0.9 good, 0.7–0.8 fair, 0.6–0.7 poor, 0.5–0.6 unsatisfactory (a rough guide only).
- **MAPE** expresses error as a percentage, which makes it easier to compare models across different scales.
- **Business metrics** named in the slides: user satisfaction, ARPU, conversion rate, cross-domain performance, efficiency.
- Binary classification algorithms to remember: logistic regression, decision trees, SVM, neural networks.

### Reinforcement learning example

Maze robot: agent = robot, environment = game board, state = current position, actions = left/right/up/down, reward = points collected, penalty for hitting walls. Through exploration and feedback the robot learns to maximise its score.

## AI components, project phases and tuning

Source: [kananinirav/aws-certified-ai-practitioner-study-notes](https://github.com/kananinirav/aws-certified-ai-practitioner-study-notes) (MIT license), summarised in our own words.

### AI components (layers)

| Layer | Role |
|---|---|
| Data layer | Collect and prepare high-quality data; data quality drives model quality |
| ML framework and algorithm layer | Choose frameworks and algorithms for the use case |
| Model layer | Implement, train, tune and validate the model |
| Application layer | Deploy, serve, monitor and update the model |

### Association rule learning

An unsupervised technique that finds items that frequently occur together, for example products bought together in **market basket analysis**. The **Apriori** algorithm is a classic example. Retailers use the results for product placement and joint promotions.

### Reinforcement learning from human feedback (RLHF)

RLHF uses human judgements to shape a model's behaviour. Humans compare or rate model outputs, and that feedback is built into the reward signal so the model learns to produce outputs people prefer. It is widely used to align LLMs. SageMaker Ground Truth supports human feedback workflows.

### Phases of an ML project

1. **Define business goals:** problem, expected value, KPIs.
2. **Frame the ML problem:** map the business problem to a task (classification, regression, …) and check ML is appropriate.
3. **Data processing:** collect, clean, integrate, preprocess, visualise; feature engineering.
4. **Exploratory data analysis:** patterns, correlation matrix, feature relevance.
5. **Model development:** train several models, tune, compare with metrics.
6. **Retraining / improvement:** revisit data, features and hyperparameters when performance drops.
7. **Deployment:** real-time, batch, serverless, asynchronous, or on-premises.
8. **Monitoring:** performance, data quality, latency, drift.
9. **Continuous iteration:** update as data and business goals change.

### Hyperparameters

Hyperparameters are settings chosen **before** training, unlike parameters (weights) learned during training.

| Hyperparameter | Meaning | Too high / too many | Too low / too few |
|---|---|---|---|
| Learning rate | Step size when updating weights | May overshoot the optimum | Slow but stable |
| Batch size | Samples processed before a weight update | Faster, can be less stable | More stable, slower (reference note; behaviour depends on the setup) |
| Epochs | Passes over the whole dataset | Overfitting | Underfitting |
| Regularisation strength | Penalty on complexity | May underfit | May overfit |

**Tuning methods:** grid search (all combinations), random search (sampled combinations), automated tuning such as SageMaker Automatic Model Tuning.

### Reducing overfitting

Causes: too little or unrepresentative data, training too long, a model complex enough to learn noise. Remedies: more or more diverse data, early stopping, data augmentation, regularisation, simpler models, tuning hyperparameters.

### LLM evaluation variants

- **ROUGE-N:** overlap of n-grams (ROUGE-1, ROUGE-2).
- **ROUGE-L:** longest common subsequence between generated and reference text.
- **ROUGE-L-Sum:** used mainly for summarisation.
- **Perplexity:** how well the model predicts the next token; lower is better.

Next: [Generative AI fundamentals](../gen-ai/genai-introduction.md)

## Exam guide 1.2 additions

- **Agentic AI** is now a basic term in task 1.1, and agentic AI is listed among real-world AI applications in task 1.2. See [Agentic AI](../gen-ai/agentic-ai-and-new-aws-genai-services.md#agentic-ai).
- **Generative AI** is also named among the basic terms; it creates new content using foundation models.
- **Inferencing types** named in the guide: batch, real-time, asynchronous and serverless. See [SageMaker](../sagemaker/aws-sagemaker.md#deployment-and-inference-options).
- **When AI/ML is not appropriate:** also consider a cost-benefit analysis, and situations where a specific, deterministic outcome is needed instead of a prediction.
- **Traditional ML model or foundation model?** Choose a traditional ML model when the task is well defined with structured data, when explainability or regulatory requirements favour simpler models, or when operational constraints (cost, latency, limited infrastructure) matter. Choose a foundation model for open-ended language, content generation or tasks that benefit from broad pre-trained knowledge.
- **Services for each stage of an AI/ML pipeline:** the guide names Amazon Bedrock, Amazon Quick, Kiro and SageMaker AI. See [Amazon SageMaker](../sagemaker/aws-sagemaker.md#naming-and-pipeline-services).

## Exam-style points from practice sets

Source: three practice-question PDFs ("set 2", "set 2" and "Set III"). Only topics are taken from them; the text below is written for this repo.

- **Transfer learning:** reuse a model trained on a large dataset for a new but related task, instead of training from scratch. It needs less labelled data, time and compute. Fine-tuning a pre-trained model is a form of transfer learning. Exam cue: "adapt a pre-trained model", "avoid building a model from the beginning".
- **Interpretability as a model choice:** when a question asks for a model whose inner workings can be documented or followed, pick an interpretable model such as a **decision tree** (or logistic/linear regression) rather than a neural network. See [Interpretability vs explainability](../ai-challenges-and-responsibilities/responsible-ai.md#interpretability-vs-explainability).
- **Computer vision tasks:**
  - *Image classification* gives one label to the whole image.
  - *Object detection* finds and locates objects (bounding boxes) and can label each one, for example locating and categorising regions in a medical scan.
  - *Semantic segmentation* labels every pixel.
  - *Inpainting* fills in missing parts of an image.
- **Classification vs generation models:** summarisation, translation and content generation are generative tasks; extracting key points from documents is summarisation.
- **Rules before ML:** if a task has an exact formula or fixed rules (for example computing a probability from known counts), plain code is cheaper and has less operational overhead than any ML model.
- **GPT (Generative Pre-trained Transformer):** a transformer model pre-trained on large text corpora and adaptable to tasks such as generating text or writing SQL from a natural-language request.
- **Unlabelled data:** with no labels, unsupervised methods such as clustering can group similar items. Note that clustering alone does not assign known class names such as disease stages; that needs labels or expert review.

```mermaid
flowchart TD
    A[Vision task] --> B{What output is needed?}
    B -->|One label for the image| C[Image classification]
    B -->|Locate and label objects| D[Object detection with bounding boxes]
    B -->|Label every pixel| E[Semantic segmentation]
    B -->|Create or repair an image| F[Image generation or inpainting]
```

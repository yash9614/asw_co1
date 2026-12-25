# Glossary of AWS AI Practitioner (AIF-C01) Terms

Short definitions written for this repository, in alphabetical order within each group. Follow the links for the full explanation in the notes.

- [Core AI and ML concepts](#core-ai-and-ml-concepts)
- [Learning types](#learning-types)
- [Model training and optimisation](#model-training-and-optimisation)
- [Model evaluation metrics](#model-evaluation-metrics)
- [Generative AI and foundation models](#generative-ai-and-foundation-models)
- [Prompting techniques](#prompting-techniques)
- [Retrieval and vector search](#retrieval-and-vector-search)
- [Agentic AI](#agentic-ai)
- [Responsible AI](#responsible-ai)
- [Security, governance and compliance](#security-governance-and-compliance)
- [AWS services](#aws-services)

## Core AI and ML concepts

- **Algorithm:** the procedure a machine learning model follows to find patterns in data and produce predictions. See [AI and ML introduction](section/ai-and-ml/ai-and-ml-introduction.md#models-and-algorithms-to-recognise).
- **Artificial intelligence (AI):** the broad field of building systems that perform tasks that usually need human intelligence.
- **Batch size:** how many training examples the model processes in one step before it updates its weights.
- **Batch inference:** running predictions on a large set of data at once, offline, where waiting minutes or hours is acceptable.
- **Deep learning:** a branch of machine learning that uses neural networks with many layers.
- **Feature engineering:** creating, selecting or transforming input variables to improve model performance.
- **Inferencing:** using a trained model to make predictions on new data.
- **Labelled data:** data that includes the correct answer for each example.
- **Machine learning (ML):** a subset of AI in which systems learn patterns from data instead of following only hand-written rules.
- **Multiclass classification:** a classification task that assigns each item to exactly one of three or more classes.
- **Multi-label classification:** a classification task in which one item can have several labels at the same time.
- **Neural network:** layers of connected units that transform inputs into outputs.
- **Real-time inference:** returning predictions for individual requests with low latency.
- **Structured data:** data organised in rows and columns with a fixed schema, such as tables.
- **Unstructured data:** data without a fixed schema, such as text, images and audio.

## Learning types

See [Learning types](section/ai-and-ml/ai-and-ml-introduction.md#learning-types).

- **Reinforcement learning:** an agent learns by taking actions and receiving rewards or penalties.
- **Self-supervised learning:** the model creates its own labels from the data, for example by predicting masked words.
- **Semi-supervised learning:** training uses a small amount of labelled data together with a large amount of unlabelled data.
- **Supervised learning:** training uses labelled examples to predict a category (classification) or a number (regression).
- **Unsupervised learning:** finding patterns, such as clusters, in data without labels.

## Model training and optimisation

- **Bias (model fit):** error from overly simple assumptions, which leads to underfitting.
- **Epoch:** one full pass through the training data.
- **Hyperparameter:** a setting chosen before training, such as learning rate or number of epochs.
- **Overfitting:** the model has learned the training data too closely, so its accuracy drops on unseen data.
- **Regularisation:** a technique that penalises model complexity to reduce overfitting.
- **Transfer learning:** starting from a model trained on one task and adapting it to a related task.
- **Underfitting:** a model performs poorly on both training data and new data.
- **Variance (model fit):** sensitivity to small changes in the training data, which leads to overfitting.

## Model evaluation metrics

See [Evaluation metrics](section/ai-and-ml/ai-and-ml-introduction.md#evaluation-metrics).

- **Accuracy:** the share of predictions that are correct.
- **AUC-ROC:** a measure of how well a classifier separates classes across thresholds.
- **Confusion matrix:** a table of true positives, false positives, true negatives and false negatives.
- **F1 score:** the harmonic mean of precision and recall.
- **Precision:** of the items predicted positive, the share that are actually positive.
- **Recall:** of the items that are actually positive, the share that the model found.
- **RMSE (root mean squared error):** a regression metric that penalises large errors more heavily.

## Generative AI and foundation models

See [GenAI introduction](section/gen-ai/genai-introduction.md#core-concepts).

- **Context window:** the maximum number of tokens a model can consider in one request.
- **Diffusion model:** a generative model that starts from noise and removes it step by step to create content such as images.
- **Distillation:** training a smaller model to reproduce the behaviour of a larger model.
- **Embedding:** a numeric vector that represents the meaning of text, images or other data.
- **Fine-tuning:** adapting a pre-trained model by training it some more on labelled examples for a specific task or domain.
- **Foundation model (FM):** a large model trained on broad data that can be adapted to many tasks.
- **Generative AI:** AI that creates new content such as text, images, audio, video or code.
- **Hallucination:** output that sounds plausible but is false.
- **Large language model (LLM):** a foundation model trained on large amounts of text to understand and generate language.
- **RLHF (reinforcement learning from human feedback):** aligning a model with human preferences using feedback on its outputs.
- **Small language model (SLM):** a smaller language model built for efficiency, with lower compute and memory needs, which suits mobile and edge devices.
- **Temperature:** an inference parameter that controls how random or varied the output is.
- **Token:** a unit of text, such as a word or part of a word, that a model processes.
- **Transformer:** a neural network architecture based on attention that underlies modern LLMs.

## Prompting techniques

See [Prompt engineering](section/gen-ai/foundation-model-applications-and-prompt-engineering.md#prompt-engineering-32).

- **Chain-of-thought prompting:** asking the model to reason step by step.
- **Few-shot prompting:** giving a few examples in the prompt.
- **Negative prompt:** telling the model what to avoid in its output.
- **One-shot prompting:** giving one example in the prompt.
- **Prompt template:** a reusable prompt with placeholders for inputs.
- **Zero-shot prompting:** giving an instruction without examples.

## Retrieval and vector search

See [Vector stores on AWS](section/gen-ai/vector-stores-and-genai-building-blocks.md#vector-stores-on-aws).

- **Chunking:** splitting documents into smaller passages before embedding them.
- **Retrieval-augmented generation (RAG):** retrieving relevant information and adding it to the prompt so the answer is grounded in that information.
- **Vector database (vector store):** a store that keeps embeddings and finds the ones most similar to a query.

## Agentic AI

See [Agentic AI](section/gen-ai/agentic-ai-and-new-aws-genai-services.md#agentic-ai).

- **Agent:** an AI system that plans and carries out multi-step tasks, often using tools and memory.
- **Model Context Protocol (MCP):** an open protocol for connecting AI models and agents to tools and data sources.
- **Tool:** a function or API that an agent can call to get information or take an action.

## Responsible AI

See [Responsible AI](section/ai-challenges-and-responsibilities/responsible-ai.md).

- **Bias (fairness):** systematic differences in outcomes that disadvantage certain groups.
- **Data card:** documentation of a dataset, including its sources, collection, intended use and limitations. See [Data cards vs model cards](section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#data-cards-vs-model-cards).
- **Explainability:** methods that help people understand why a model produced a particular output.
- **Interpretability:** how easily a person can understand how a model works by inspecting it directly.
- **Model card:** documentation of a trained model, including intended use, evaluation results and limitations.
- **Toxicity:** harmful, offensive or abusive generated content.
- **Transparency:** sharing information about how an AI system works, what data it uses and its limitations.

## Security, governance and compliance

See [Security, compliance and governance](section/aws-security-services/security-compliance-and-governance.md).

- **Data lineage:** a record of where data came from and how it changed over time.
- **Data drift:** a change over time in the distribution of the input data a model receives.
- **Data residency:** requirements about where data is stored and processed geographically.
- **Jailbreak:** a prompt designed to bypass a model's safety restrictions.
- **Least privilege:** granting only the permissions needed to perform a task.
- **Model drift:** a decline in a deployed model's performance, often because the data or the relationship it learned has changed.
- **Prompt injection:** crafted input that tries to override a model's instructions.
- **Shared responsibility model:** AWS is responsible for security *of* the cloud, and customers are responsible for security *in* the cloud.

## AWS services

See the [cheat sheet](cheat-sheet.md#service--use-case) for service to use case mappings and [service availability](cheat-sheet.md#service-availability) for services closed to new customers.

- **Amazon Bedrock:** a fully managed service for building generative AI applications with foundation models from Amazon and other providers through an API.
- **Amazon Bedrock Guardrails:** configurable filters for harmful content, denied topics, sensitive information and prompt attacks.
- **Amazon Bedrock Knowledge Bases:** managed retrieval-augmented generation over your data.
- **Amazon Comprehend:** natural language processing for tasks such as entity recognition, key phrases, language detection and sentiment.
- **Amazon Q Developer:** a generative AI assistant for developers that helps write, explain and upgrade code.
- **Amazon Rekognition:** image and video analysis, such as object, face and text detection.
- **Amazon SageMaker AI:** a managed service to build, train, tune, deploy and monitor machine learning models.
- **Amazon Textract:** extraction of text, forms and tables from documents.
- **Amazon Transcribe:** speech-to-text conversion.
- **AWS Artifact:** on-demand access to AWS compliance reports and agreements.
- **AWS Audit Manager:** automated collection of evidence for audits against frameworks.

Back to the [README](README.md)

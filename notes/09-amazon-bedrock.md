# 09 · Amazon Bedrock in Depth

**Beyond the slides.** The bootcamp slides show the Bedrock console (model catalog, playgrounds, prompt management, guardrails, watermark detection) but do not explain its features in depth. This note uses well-established AWS knowledge. Bedrock changes quickly, so verify feature names, model availability and pricing in the AWS docs.

## What Bedrock is

A fully managed, serverless service that gives access to foundation models from Amazon and other providers through a single API. You do not manage infrastructure, and you can customise models and build applications with knowledge bases, agents and guardrails.

## Choosing a model

| Factor | Why it matters |
|---|---|
| Modality | Text, image, embeddings, multimodal |
| Task quality | Accuracy on your use case; compare in the playground or with model evaluation |
| Context window | How much input and conversation fits |
| Latency | Interactive apps need faster, often smaller, models |
| Cost | Price per input/output token or per image varies by model |
| Language and domain support | Multilingual needs, specialised domains |
| Customisation support | Whether the model supports fine-tuning or continued pre-training |

## Knowledge Bases (RAG)

Bedrock Knowledge Bases provide managed Retrieval Augmented Generation: they connect foundation models to your data so answers can use current, private information and cite sources.

```mermaid
flowchart LR
    subgraph Ingestion
        D[(Data source e.g. S3)] --> C[Chunk documents]
        C --> E[Embedding model]
        E --> V[(Vector store)]
    end
    subgraph Query
        U[User question] --> QE[Embed question]
        QE --> R[Retrieve similar chunks]
        V --> R
        R --> P[Prompt = question + retrieved context]
        P --> FM[Foundation model]
        FM --> A[Answer with citations]
    end
```

Why RAG: keeps answers grounded in your data, updates knowledge by updating documents rather than retraining, and can reduce hallucinations.

## Agents

Bedrock Agents let a foundation model plan steps and call APIs or Lambda functions to complete multi-step tasks, optionally using knowledge bases.

```mermaid
flowchart TD
    U[User request] --> A[Agent]
    A --> R[Reason: decide next step]
    R --> K{Needs data or action?}
    K -->|Knowledge| KB[Query Knowledge Base]
    K -->|Action| AG[Call action group / Lambda / API]
    KB --> R
    AG --> R
    R --> F{Task complete?}
    F -->|No| R
    F -->|Yes| O[Final response]
```

## Guardrails

Guardrails apply configurable safety controls to inputs and outputs:

- Content filters for harmful categories.
- Denied topics.
- Word filters.
- Sensitive information filters (PII) that block or mask data.
- Contextual grounding checks to detect hallucinations or irrelevant responses.

Guardrails can be applied across supported models. Check the current list of policies in the docs.

## Model evaluation

- **Automatic evaluation:** metrics on built-in or custom prompt datasets for tasks such as accuracy, robustness and toxicity.
- **Human evaluation:** your own work team or an AWS-managed team rates responses.
- Use evaluation to compare models before choosing one for production.

## Customisation: fine-tuning vs continued pre-training

| | Fine-tuning | Continued pre-training |
|---|---|---|
| Data | Labelled prompt–completion pairs | Unlabelled domain text |
| Goal | Teach a task, format or style | Adapt to domain vocabulary and knowledge |
| Example | Support replies in company tone | Medical or legal text |

Custom models are typically accessed with **provisioned throughput**. Availability depends on the model; verify in the docs.

## Throughput and pricing

| Option | How you pay | Best for |
|---|---|---|
| On-demand | Per input and output token (or per image) | Variable or unpredictable workloads |
| Batch | Discounted per-token price for asynchronous batch jobs | Large offline jobs |
| Provisioned throughput | Hourly commitment for model units, with term options | Steady high-volume traffic, guaranteed throughput, custom models |

**Cost drivers:** chosen model, number of input and output tokens, number of requests, customisation jobs, provisioned capacity, and features such as knowledge bases (which add storage and retrieval costs).

## PartyRock

A no-code playground from AWS for building and sharing small generative AI apps, useful for learning prompt engineering.

## Bedrock vs SageMaker vs Amazon Q

| Need | Choose |
|---|---|
| Use foundation models via API with managed features | Bedrock |
| Full control over training, hosting and ML pipelines | SageMaker |
| Ready-made assistant for employees or developers | Amazon Q Business / Q Developer |
| Quick no-code experiment | PartyRock |

Related: [02 · Generative AI fundamentals](02-generative-ai-fundamentals.md) · [05 · Foundation model applications](05-foundation-model-applications.md) · [10 · Vector stores and GenAI building blocks](10-vector-stores-and-genai-building-blocks.md)

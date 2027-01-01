# Deep Dive: Amazon Bedrock

Existing notes: [Amazon Bedrock](../section/gen-ai/amazon-bedrock.md) · [Vector stores](../section/gen-ai/vector-stores-and-genai-building-blocks.md) · [Agents and new services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md).

## What Bedrock provides

Amazon Bedrock is a fully managed service for building generative AI applications with foundation models from Amazon and other providers through APIs. You do not manage model-serving infrastructure. Data you send is not used to train the base models, and customization creates a private copy of a model for your account.

## Choosing a foundation model

| Criterion | What to compare |
|-----------|-----------------|
| Modality | Text, image, audio, video, or multimodal input and output |
| Task fit | Summarization, chat, code, embeddings, image generation |
| Quality | Benchmark results and your own evaluation on representative prompts |
| Context window and output length | Whether long documents fit, and how long responses can be |
| Latency | Response time for interactive use |
| Cost | Price per input and output token, or per image |
| Language support | Languages your users need |
| Customization | Whether the model supports fine-tuning or continued pre-training |
| Region availability | Whether the model is offered where you must run |
| Licensing and responsible AI information | Usage terms and model documentation |

Smaller models are often cheaper and faster; larger models may handle complex reasoning better. Test candidates with Bedrock model evaluation.

## Knowledge Bases and RAG

Retrieval Augmented Generation (RAG) retrieves relevant information from your data and adds it to the prompt so the model can answer using that context.

Bedrock Knowledge Bases manage this workflow:

1. Documents are stored in a data source such as Amazon S3. Other supported sources include enterprise content systems.
2. Documents are split into chunks.
3. An embedding model converts chunks into vectors.
4. Vectors are stored in a vector store.
5. At query time, the question is embedded, similar chunks are retrieved, and the model generates an answer, optionally with citations.

```mermaid
flowchart LR
    D[Documents in Amazon S3] --> C[Chunking]
    C --> E[Embedding model]
    E --> V[(Vector store)]
    Q[User question] --> QE[Embed question]
    QE --> V
    V -->|Relevant chunks| P[Prompt with context]
    P --> FM[Foundation model]
    FM --> A[Grounded answer with citations]
```

Vector store options include Amazon OpenSearch Serverless, Amazon Aurora PostgreSQL, Amazon Neptune Analytics, and Amazon S3 Vectors. Other AWS vector options include Amazon OpenSearch Service and RDS for PostgreSQL with pgvector.

RAG tips:
- Chunk size and overlap affect retrieval quality.
- The number of retrieved chunks (top-k) trades context against noise and cost.
- Hybrid search combines keyword and semantic search.
- Metadata filters restrict retrieval, for example to one product line.
- Update documents and re-sync the knowledge base to refresh knowledge without retraining.

S3 is commonly used as the document store for RAG data lakes. See [S3 in asw_co2](https://github.com/yash9614/asw_co2/blob/main/deep-dives/storage.md).

## Agents

An agent uses a foundation model to plan steps, call tools or APIs, and use knowledge bases to complete a task.

- **Amazon Bedrock Agents** is now called **Amazon Bedrock Agents Classic** and is no longer open to new customers from July 30, 2026. AWS recommends **Amazon Bedrock AgentCore** for building agents.
- AgentCore provides building blocks such as runtime, memory, gateway to tools, identity, and observability.
- Agents can use **Model Context Protocol (MCP)** to connect to external tools and data sources in a standard way.
- Knowledge Bases retrieve information; agents can also take actions.

## Guardrails

| Policy | Purpose |
|--------|---------|
| Content filters | Filter harmful categories such as hate, insults, sexual content, violence, misconduct, and prompt attacks, with adjustable strength |
| Denied topics | Block subjects you define, described in natural language |
| Word filters | Block specific words or phrases, including a managed profanity list |
| Sensitive information filters | Detect and block or mask PII and custom patterns defined with regular expressions |
| Contextual grounding checks | Detect responses that are not grounded in the source or are irrelevant to the query |
| Automated Reasoning checks | Check responses against logical rules for accuracy |

Guardrails can be applied to model invocations and to Knowledge Bases and agents. They evaluate both inputs and outputs.

## Model evaluation

- **Automatic evaluation**: uses built-in datasets or your own prompt dataset to compute metrics such as accuracy, robustness, and toxicity.
- **Human evaluation**: uses a work team of people, your own employees or an external team, to rate responses, for example for helpfulness.
- **LLM-as-a-judge**: uses a model to evaluate another model's responses.
- Metrics for generated text include ROUGE (summarization), BLEU (translation), and BERTScore (semantic similarity).
- RAG evaluation can assess retrieval quality and how well answers are grounded in retrieved context.

## Pricing and throughput

| Option | How you pay | Best for |
|--------|-------------|----------|
| On-demand | Per input and output token, or per image; no commitment | Variable, unpredictable, or low-volume usage |
| Batch inference | Discounted per-token price; input and output files in S3; asynchronous | Large offline jobs that do not need immediate responses |
| Provisioned Throughput | Hourly rate for model units, with commitment term options | Steady high-volume traffic, predictable performance, and some custom models |

Other cost factors: model choice, prompt and response length, customization jobs, Knowledge Base storage and retrieval, and Guardrails usage. **Prompt caching** can reduce cost and latency when the same long prompt prefix is reused.

## Customization

| Method | Data | Changes weights? | Goal |
|--------|------|------------------|------|
| Fine-tuning | Labeled prompt-completion pairs | Yes, in a private copy | Teach a task, format, or style |
| Continued pre-training | Large amounts of unlabeled domain text | Yes, in a private copy | Adapt the model to a domain or language |
| Distillation | Prompts, with a larger teacher model generating responses | Produces a smaller student model | Lower cost and latency with similar quality |

Fine-tuning data is commonly stored as JSON Lines in Amazon S3. Custom models are private to your account. Avoid including confidential data in training data, because a model can reproduce parts of it.

## Decision table: prompt engineering vs RAG vs fine-tuning vs continued pre-training

| Approach | Cost and effort | Data needed | Knowledge freshness | Changes weights? | Best when |
|----------|-----------------|-------------|---------------------|------------------|-----------|
| Prompt engineering | Lowest | Instructions and examples in the prompt | Only what is in the prompt or model | No | The task can be described or shown with a few examples |
| RAG | Low to medium | Documents in a searchable store | High: update documents | No | Answers must use current or private information and cite sources |
| Fine-tuning | Medium to high | Labeled examples | Fixed at training time | Yes | You need a consistent style, format, or task behavior |
| Continued pre-training | High | Large unlabeled domain corpus | Fixed at training time | Yes | The model must learn domain vocabulary and knowledge |
| Distillation | Medium | Prompts; teacher model outputs | Fixed at training time | Creates a new smaller model | You want a cheaper, faster model for a specific use case |

These approaches can be combined, for example RAG with a fine-tuned model.

**Official sources**: [Amazon Bedrock user guide](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html) · [Bedrock pricing](https://aws.amazon.com/bedrock/pricing/) · [Agents Classic maintenance mode](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-classic-maintenance-mode.html)

# Amazon Bedrock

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

Bedrock Agents (now called Amazon Bedrock Agents Classic, and no longer open to new customers from July 30, 2026; AWS points to Amazon Bedrock AgentCore) let a foundation model plan steps and call APIs or Lambda functions to complete multi-step tasks, optionally using knowledge bases.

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

Custom models can be used with **provisioned throughput** or deployed for **on-demand inference** with a custom model deployment, where you pay only for what you use; on-demand deployment of custom models is limited to certain Regions and models ([Set up inference for a custom model](https://docs.aws.amazon.com/bedrock/latest/userguide/model-customization-use.html)). Checked against AWS documentation; earlier notes said custom models typically need provisioned throughput.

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

Related: [Generative AI fundamentals](genai-introduction.md) · [Foundation model applications](foundation-model-applications-and-prompt-engineering.md) · [Vector stores and GenAI building blocks](vector-stores-and-genai-building-blocks.md)

## Bedrock details: privacy, model choice, fine-tuning, evaluation and pricing

### Privacy and model copies

- Bedrock creates a copy of a selected foundation model that is accessible within your account; customisation changes your copy, not the provider's base model.
- Your prompts, completions and customisation data are not shared with model providers: AWS states that content in Bedrock "is not used to improve the base models and is not shared with any model providers" ([Amazon Bedrock FAQs](https://aws.amazon.com/bedrock/faqs/)). Checked against AWS documentation.

### Model choice factors

Model type and task performance, capabilities, compliance constraints, customisation support, model size, licensing, context window, latency, multimodal support, language support and cost. There is no single best model: test candidates on your own inputs.

The reference compares example models (Amazon Titan, Llama, Claude, Stable Diffusion) by context window and cost. Model line-ups and limits change often, so treat those comparisons as illustrative and check the current Bedrock model list.

### Fine-tuning data formats

| Type | Data | Format |
|---|---|---|
| Instruction-based fine-tuning | Labelled | Prompt–completion pairs |
| Continued pre-training | Unlabelled | Domain text only |
| Single-turn / multi-turn messaging | Labelled conversations | Messages with roles (system, user, assistant) and content |

Training data is stored in Amazon S3. **Transfer learning** reuses a pre-trained model's knowledge for a related task; fine-tuning is a form of transfer learning. Continued pre-training is generally more expensive than instruction fine-tuning because it processes more data.

### Evaluation details

- **Automatic evaluation:** the model answers benchmark prompts; metrics or a judge model score the answers against reference answers. Built-in task types include summarisation, question answering, text classification and open-ended generation. Use AWS curated or custom prompt datasets. Scores can use methods such as BERTScore or F1.
- **Human evaluation:** a work team (employees or subject-matter experts) rates answers, for example thumbs up/down or ranking.
- Business metrics for GenAI apps: user satisfaction, ARPU, cross-domain performance, conversion rate, efficiency.

### RAG details

- Knowledge base data sources can include Amazon S3, Confluence, SharePoint, Salesforce, web pages and a custom data source. Checked against AWS documentation ([Connect a data source](https://docs.aws.amazon.com/bedrock/latest/userguide/data-source-connectors.html)). The same page notes that from September 30, 2026, new connectors for Confluence, SharePoint, Salesforce and Web Crawler are no longer supported on customer-managed knowledge bases (existing ones keep working), and recommends Amazon Bedrock Managed Knowledge Base for those connectors.
- Documents are **chunked**, converted to embeddings by an embedding model (which can differ from the generation model), and stored in a vector store for similarity (nearest-neighbour) search.
- RAG vs fine-tuning: RAG updates knowledge by updating documents, does not change model weights, and suits frequently changing or proprietary data. Fine-tuning changes weights and suits style, tone or domain behaviour.

### Other features and monitoring

- **Watermark detection:** checks whether an image was generated by Amazon Titan Image Generator.
- **Model invocation logging:** records inputs and outputs of model calls to CloudWatch Logs or S3.
- **CloudWatch metrics and alarms:** for example, counts of content filtered by guardrails, with alarms for notifications.
- CloudTrail records Bedrock API calls; PrivateLink keeps Bedrock traffic private.

### Pricing details

- On-demand: charged per input/output token for text, per input token for embedding models, per image for image models.
- Batch: discounted asynchronous processing with output in S3.
- Provisioned throughput: committed model units for a term; one option for custom models, which can also be deployed for on-demand inference (checked against AWS documentation).
- Temperature, top-p and top-k change behaviour, not price. Reducing tokens and choosing smaller models reduce cost.

## Exam guide 1.2 additions

- **Prompt caching** reduces latency and input token cost for repeated long context: [Agentic AI and new AWS services](agentic-ai-and-new-aws-genai-services.md#prompt-caching).
- **Prompt Management** supports versions and comparing variants: [Agentic AI and new AWS services](agentic-ai-and-new-aws-genai-services.md#prompt-versioning-and-management).
- **Amazon Bedrock AgentCore** runs agents in production: [Agentic AI and new AWS services](agentic-ai-and-new-aws-genai-services.md#amazon-bedrock-agentcore).
- **Amazon Nova** models are available through Bedrock: [Agentic AI and new AWS services](agentic-ai-and-new-aws-genai-services.md#amazon-nova).

## Exam-style points from practice sets

- **Agents for Amazon Bedrock** automate repetitive tasks and orchestrate multi-step workflows by calling APIs, which helps handle large volumes of support requests.
- **Bedrock pricing:** on-demand charges per token with no commitment, which suits small budgets and flexibility; Provisioned Throughput reserves capacity.
- **Trade-offs of customising a model:** training or heavily customising a model usually brings higher cost and higher implementation complexity than using a pre-trained model through an API.
- **Fine-tuning data format:** labelled prompt and completion pairs.

## Fine-tuning data and evaluation points

- **Confidential data in fine-tuning data:** a fine-tuned model can repeat parts of its fine-tuning data in responses. If confidential data was used by mistake, remove the customised model, strip the confidential details out of the training set and run the customisation again; masking or encrypting responses does not stop the model from generating it ([Encryption of custom models](https://docs.aws.amazon.com/bedrock/latest/userguide/encryption-custom-job.html)).
- **Fine-tuning data format:** prompt–completion records in JSON Lines (JSONL), stored in Amazon S3.
- **RAG pipeline timing:** embeddings of the source content and the vector search index can be built and refreshed offline in batch; embedding the user query, retrieving passages and generating the answer happen at query time.

## Bedrock Agents, Amazon Titan and Amazon Nova

### Bedrock Agents recap

- **Agents for Amazon Bedrock** let a foundation model break a request into steps, call APIs or AWS Lambda functions (action groups), optionally query knowledge bases, and combine the results.
- Typical use: automating repetitive tasks and orchestrating multi-step workflows, for example "check my claim status" or "update my address".
- Agents differ from a plain model call because they plan and act, and from Knowledge Bases because they can take actions, not only retrieve information.
- For running agents in production at scale with any framework, see **Amazon Bedrock AgentCore** ([Agentic AI and new AWS services](agentic-ai-and-new-aws-genai-services.md#amazon-bedrock-agentcore)).

### Amazon Titan and Amazon Nova

- **Amazon Titan** is an earlier family of Amazon-built foundation models on Bedrock, including text, embeddings and image generation models (for example Titan Text Embeddings and Titan Image Generator, whose images can carry a watermark that Bedrock watermark detection can check).
- **Amazon Nova** is Amazon's newer family of foundation models on Bedrock, with models for understanding and for generating images, video and speech. Exam guide 1.2 lists Amazon Nova among in-scope machine learning services. See [Amazon Nova](agentic-ai-and-new-aws-genai-services.md#amazon-nova).

**Go deeper**: [Bedrock deep dive](../../deep-dives/bedrock.md)

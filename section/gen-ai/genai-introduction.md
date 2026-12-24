# GenAI Introduction

Covers task statements 2.1 (basic generative AI concepts), 2.2 (capabilities and limitations) and 2.3 (AWS infrastructure and technologies for generative AI). Sources: PDF 1 (transformers, diffusion, GANs, services overview), PDF 4 (prompt performance, Amazon Q). Sections marked *General AWS knowledge* fill gaps the PDFs do not cover.

## Core concepts

| Concept | Meaning |
|---|---|
| Generative AI | AI that creates new content (text, images, audio, video, code) |
| Foundation model (FM) | A large model pre-trained on broad data that can be adapted to many tasks |
| LLM | A foundation model specialised in language |
| Token | A piece of text (word or sub-word) processed by the model |
| Embedding | A numeric vector representing a token or document; similar meanings are close in vector space |
| Context window | The maximum number of tokens a model can consider at once |
| Multimodal model | Handles more than one data type, such as text and images |
| Hallucination | Plausible-sounding but incorrect or invented output |
| Non-determinism | The same prompt can produce different outputs because the next token is sampled from a probability distribution |

## How LLMs generate text

1. The prompt is split into tokens and turned into embeddings.
2. Transformer layers with self-attention relate tokens to each other.
3. The model outputs probabilities for the next token.
4. A token is chosen (influenced by temperature, top-p and top-k), appended, and the process repeats.

Because tokens are sampled, outputs are **non-deterministic** unless randomness is reduced.

## Capabilities and limitations

| Capabilities | Limitations and risks |
|---|---|
| Content generation, summarisation, translation, question answering | Hallucinations and factual errors |
| Code generation and explanation | Non-deterministic output |
| Chatbots and virtual assistants | Knowledge limited by training data and context |
| Personalisation and recommendations | Bias inherited from training data |
| Search and knowledge retrieval | Cost and latency of large models |
| Image, audio and video generation | Copyright, privacy and safety concerns |

Choosing generative AI makes sense when the task needs flexible language understanding or content creation; rule-based automation is better for fixed, deterministic logic.

## Inference parameters

| Parameter | Low value | High value |
|---|---|---|
| Temperature | ~0.2: more deterministic and focused | ~1.0: more diverse and unpredictable |
| Top-p (nucleus sampling) | ~0.1: only the most probable tokens | ~0.9: wider set of tokens, more varied |
| Top-k | ~10: top 10 tokens | ~250: many candidate tokens |
| Max length | Short responses | Longer responses |
| Stop sequences | Tell the model when to stop generating | — |

**System prompts** are predefined instructions that set context or behaviour, for example "You are an expert in machine learning."

**Latency** is the time to generate a response. It is influenced by model size and complexity, model type, number of input tokens and number of output tokens. The slides note that temperature, top-p and top-k do not affect latency.

## AWS generative AI services

| Service | What it is | Typical use |
|---|---|---|
| Amazon Bedrock | Fully managed service to build and scale generative AI applications using foundation models from Amazon and third-party providers through an API | Chatbots, summarisation, RAG, agents |
| Amazon Q Business | Generative AI assistant for enterprises that answers questions from company data with citations, respecting user permissions | HR, IT help desk, sales support |
| Amazon Q Developer | Assistant for developers: code completion, error fixes, refactoring, documentation, AWS questions | Software development |
| Amazon Q in QuickSight | Natural-language questions, visuals and summaries in BI dashboards | Business intelligence |
| Amazon SageMaker JumpStart | Hub of foundation models, built-in algorithms and prebuilt solutions that can be deployed and fine-tuned | Custom ML and FM deployment |
| PartyRock | No-code playground for building generative AI apps | Learning and prototyping |

### Amazon Bedrock features (from the slides and general AWS knowledge)

- Model catalog with models from multiple providers; playgrounds for chat/text, image and video.
- Prompt management and prompt templates.
- **Guardrails** to filter harmful content and block denied topics.
- Watermark detection for generated images (shown in the console screenshots).
- *General AWS knowledge:* knowledge bases for RAG, agents, model evaluation, fine-tuning and continued pre-training, and provisioned throughput.

### Amazon Q

Amazon Q Business, Amazon Q Apps, Amazon Q Developer and Amazon Quick are covered in [Amazon Q](amazon-q.md).

## Choosing an approach (*General AWS knowledge*)

```mermaid
flowchart TD
    Q[What does the business need?] --> A{Ready-made assistant?}
    A -->|Employees asking about company data| QB[Amazon Q Business]
    A -->|Help writing code| QD[Amazon Q Developer]
    A -->|No| B{Build a custom GenAI app?}
    B -->|Yes, via API, minimal infrastructure| BR[Amazon Bedrock]
    B -->|Need full control over model training and hosting| SM[SageMaker JumpStart / SageMaker]
    B -->|No-code experiment| PR[PartyRock]
```

## Pricing models (*General AWS knowledge*)

- **On-demand:** pay per input and output token (or per image); good for variable workloads.
- **Batch:** discounted price for large asynchronous jobs.
- **Provisioned throughput:** reserved model capacity for consistent, high-volume workloads or custom models.
- Cost drivers: model choice, token counts, customisation, and throughput commitments.

## Generative AI concepts in more detail

### Generative vs traditional AI

Traditional AI analyses or classifies existing data ("is this a cat or a dog?"). Generative AI creates new content ("generate a picture of a cat playing piano").

### LLM characteristics

- **Unpredictable (non-deterministic):** the same prompt can give different outputs.
- **Context window:** limits how much text the model can consider at once.
- **Knowledge cutoff:** the model only knows information up to its training date, which is one reason to use RAG for current information.
- **Hallucination:** can produce believable but false statements.
- **Parameters:** learned values; more parameters usually means more capability but higher compute cost.

### Capabilities and challenges of generative AI

| Capabilities | Challenges |
|---|---|
| Adaptability across tasks | Regulatory violations if ungoverned |
| Responsiveness | Social risks such as bias or misinformation |
| Simplicity of use through prompts | Data security and privacy |
| Creativity | Toxicity |
| Personalisation | Hallucinations |
| Scalability to many users | Hard to interpret |
| | Non-determinism |
| | Plagiarism and copyright concerns |

**Image generation uses:** text-to-image, image-to-image, inpainting (filling missing parts), style transfer. Diffusion models start from noise and denoise step by step guided by the prompt.

Next dives: [GenAI challenges and risks](../ai-challenges-and-responsibilities/genai-challenges.md)

Deeper dives: [Amazon Bedrock](amazon-bedrock.md) · [Vector stores and GenAI building blocks](vector-stores-and-genai-building-blocks.md)

Next: [Amazon SageMaker](../sagemaker/aws-sagemaker.md)

## Exam guide 1.2 additions

- **Amazon Q Business is no longer open to new customers.** See [Amazon Q](amazon-q.md) for details.
- **Token-based pricing:** foundation model APIs usually charge per input and output token; longer prompts and answers cost more and take longer. See [Agentic AI and new AWS services](agentic-ai-and-new-aws-genai-services.md#token-based-pricing).
- **Context engineering:** managing all the information placed in the model's context (instructions, retrieved documents, history, memory, tool results). See [Agentic AI and new AWS services](agentic-ai-and-new-aws-genai-services.md#context-engineering).
- **Agentic AI concepts:** agents, tools, memory, workflow orchestration, multi-agent patterns and MCP. See [Agentic AI and new AWS services](agentic-ai-and-new-aws-genai-services.md#agentic-ai).
- **Business value metrics for generative AI (task 2.2):** cross-domain performance, ROI, efficiency, conversion rate, average revenue per user, accuracy and **customer lifetime value**.
- **New AWS services for generative AI (task 2.3):** Amazon Bedrock, Amazon SageMaker AI, SageMaker JumpStart, Amazon Quick, Kiro, Strands Agents and Amazon Bedrock AgentCore. See [Agentic AI and new AWS services](agentic-ai-and-new-aws-genai-services.md#aws-services-for-agentic-and-generative-ai-guide-12).
- **Advantages of AWS generative AI services and infrastructure**, and **cost trade-offs**: see [Agentic AI and new AWS services](agentic-ai-and-new-aws-genai-services.md#why-aws-for-generative-ai).

## Exam-style points from practice sets

- **Context window:** the maximum number of tokens a model can handle in one request. Check it when a question asks how much information fits into a prompt.
- **Amazon Q Developer:** generates code suggestions, explains and upgrades code, and offers **reference tracking**: it can flag suggestions similar to open-source code and show the source repository and licence ([Using code references](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/code-reference.html)). It is not a serverless runtime, a voice interface or a speech-to-text service.
- **Runtime efficiency metric:** average response time (latency) measures how quickly a deployed model answers; training time per epoch and instance counts describe training, not runtime.
- **Business use cases of LLMs:** summarising documents, answering questions, classification such as sentiment, generating text or code, and turning natural language into SQL.

# Applications of Foundation Models and Prompt Engineering

The largest exam domain. Task statements: 3.1 design considerations for FM applications, 3.2 prompt engineering techniques, 3.3 training and fine-tuning, 3.4 evaluating FM performance. Source: PDF 4 (prompt engineering and optimisation). Training, fine-tuning, RAG and evaluation are only lightly covered by the PDFs, so those sections are marked *General AWS knowledge*.

## Design considerations (3.1)

| Consideration | Questions to ask |
|---|---|
| Model selection | Does the task need text, images or multimodal input? What accuracy, context length, language support? |
| Cost | Token volume, model size, on-demand vs provisioned throughput |
| Latency | Interactive chat needs low latency; batch summarisation can tolerate more |
| Customisation | Is prompting enough, or is RAG or fine-tuning needed? |
| Safety | Guardrails, content filtering, sensitive data handling |
| Output control | Temperature, top-p, top-k, max length, stop sequences (see [GenAI introduction](genai-introduction.md)) |

## Prompt engineering (3.2)

A **prompt** is natural-language text that asks a generative AI model to perform a task. **Prompt engineering** is designing prompts to get better outputs.

**Prompt components**

| Component | Purpose | Example |
|---|---|---|
| Instruction | What to do | "Explain the concept of supervised learning" |
| Context | Background or audience | "I am a high school teacher teaching 10th grade students" |
| Input data (optional) | Content to work on | A review to classify |
| Output indicator | Desired format or constraints | "Answer in three bullet points" |
| Negative prompt | What to avoid | "Do not include technical jargon or formulas" |

**Techniques**

| Technique | Description | Best for |
|---|---|---|
| Zero-shot | No examples; relies on pre-trained knowledge | Simple tasks: translation, summaries, factual questions |
| One-shot (single-shot) | One example | Showing the expected format |
| Few-shot | A few examples | Tasks needing a specific format, style or context |
| Chain-of-thought | Ask the model to reason step by step | Logic, maths and multi-step problems |
| Negative prompting | Tell the model what not to include | Content filtering, simplifying explanations, bias mitigation, customer service |
| System prompt | Set role or behaviour | Consistent assistant persona |
| Prompt templates | Reusable prompt structures with variables | Consistency, efficiency, scalability |

> Exam tip: phrases like "think step by step" or "break down the reasoning" indicate chain-of-thought prompting.

```mermaid
flowchart TD
    S[Start with a clear instruction and context] --> Z{Output good?}
    Z -->|Yes| D[Done]
    Z -->|Format or style wrong| F[Add few-shot examples]
    Z -->|Reasoning errors| C[Use chain-of-thought]
    Z -->|Unwanted content| N[Add negative prompt or guardrails]
    Z -->|Missing company knowledge| R[Add RAG / knowledge base]
    F --> Z
    C --> Z
    N --> Z
```

## Customisation options (*General AWS knowledge*)

| Approach | Changes the model? | Data needed | Cost and effort | Use when |
|---|---|---|---|---|
| Prompt engineering | No | None | Lowest | Task can be solved with instructions and examples |
| Retrieval Augmented Generation (RAG) | No | Company documents indexed for retrieval | Low to medium | Answers must use current, private or domain data with citations |
| Fine-tuning | Yes | Labelled prompt–response pairs | Higher | Consistent style, format or domain behaviour |
| Continued pre-training | Yes | Large unlabelled domain corpus | High | Domain language differs strongly from general text |
| Distillation | Creates a smaller model | Teacher model outputs | Medium | Lower cost and latency with similar quality |

```mermaid
flowchart LR
    Q[Need better answers?] --> P[Try prompt engineering]
    P --> K{Needs up-to-date or private knowledge?}
    K -->|Yes| RAG[RAG with a knowledge base]
    K -->|No| B{Needs specific style or task behaviour?}
    B -->|Yes| FT[Fine-tuning]
    B -->|No| OK[Keep prompting]
```

**RAG flow:** documents are chunked, converted to embeddings and stored in a vector store. At query time, relevant chunks are retrieved and added to the prompt so the model answers using that context. Amazon Bedrock Knowledge Bases provide managed RAG.

**Agents:** foundation models that plan steps and call tools or APIs to complete tasks (for example Amazon Bedrock Agents).

## Training and fine-tuning terms (3.3) (*General AWS knowledge*)

- **Pre-training:** training on large amounts of broad data, often self-supervised.
- **Fine-tuning:** further training on task- or domain-specific labelled data.
- **Instruction tuning:** fine-tuning on instruction–response pairs so the model follows instructions.
- **RLHF:** reinforcement learning from human feedback; humans rank outputs and the model learns preferences. SageMaker Ground Truth supports human feedback workflows.
- **Parameter-efficient fine-tuning** (e.g. adapters) updates a small part of the model.

## Evaluating foundation models (3.4) (*General AWS knowledge*)

| Metric | Measures |
|---|---|
| ROUGE | Overlap between generated and reference summaries |
| BLEU | Overlap for translation |
| BERTScore | Semantic similarity using embeddings |
| Perplexity | How well a language model predicts text (lower is better) |
| Benchmark datasets | Standardised tasks for comparing models |

- **Human evaluation:** reviewers rate helpfulness, relevance, coherence and safety. Amazon Bedrock model evaluation supports automatic and human evaluation; SageMaker Clarify supports foundation model evaluation.
- **Business metrics:** user satisfaction, task completion, cost per interaction.
- Evaluate for robustness, toxicity and bias as well as accuracy.

## Prompt engineering: worked example from the slides

The slides show a prompt improving in stages:

| Stage | Example |
|---|---|
| Naive | "What is weather?" |
| Enhanced | "Can you provide a detailed weather forecast for Washington DC for the next three days?" |
| Improved | "Explain the concept of supervised learning in machine learning. Start with a definition, then describe the key components such as labeled data and algorithms, and finally provide a real-world example like spam email detection, and please keep the answer less than 200 words." |

The improved prompt is labelled with its parts: **instruction**, **context** ("I am a high school teacher and want to teach the concept to 10th grade students"), **output indicator** ("keep the answer less than 200 words") and **negative prompt** ("Do not include any technical jargon or complex mathematical formulas").

**Negative prompting is useful for:** content filtering, simplifying technical explanations, bias mitigation and customer service.

**System prompts** are predefined instructions that set context or behaviour, for example "You are an expert in machine learning."

**Bedrock console features shown:** playgrounds for chat/text, image and video; prompt management; guardrails; watermark detection.

**Prompt templates** are reusable structures with variables (the slides show a Titan template with placeholders for text, question and choices). Benefits: consistency, efficiency, clarity, scalability.

**Latency factors:** model size and complexity, model type, input tokens, output tokens. Not affected by temperature, top-p or top-k.

Next: [Responsible AI](../ai-challenges-and-responsibilities/responsible-ai.md)

## Exam guide 1.2 additions

| Guide item | Where it is covered |
|---|---|
| FM selection criteria include prompt caching | [Prompt caching](agentic-ai-and-new-aws-genai-services.md#prompt-caching) |
| Cost trade-offs of pre-training, fine-tuning, in-context learning, RAG and model distillation | [In-context learning](agentic-ai-and-new-aws-genai-services.md#in-context-learning), [Model distillation](agentic-ai-and-new-aws-genai-services.md#model-distillation) and the customisation table above |
| Role of AI agents and their business applications | [Agentic AI](agentic-ai-and-new-aws-genai-services.md#agentic-ai) |
| Prompt versioning and management with Amazon Bedrock Prompt Management | [Prompt versioning](agentic-ai-and-new-aws-genai-services.md#prompt-versioning-and-management) |
| Training elements include distillation | [Model distillation](agentic-ai-and-new-aws-genai-services.md#model-distillation) |
| Evaluation metrics include LLM-as-a-judge | [LLM-as-a-judge](agentic-ai-and-new-aws-genai-services.md#llm-as-a-judge) |
| Evaluating RAG, agents and workflows; task completion rate, user satisfaction, cost per interaction | [Evaluating RAG, agents and workflows](agentic-ai-and-new-aws-genai-services.md#evaluating-rag-agents-and-workflows) |
| Vector databases: OpenSearch Service, Aurora, Neptune, RDS for PostgreSQL | [Vector stores](vector-stores-and-genai-building-blocks.md#vector-stores-on-aws) |

**Cost trade-offs of customisation approaches (summary):**

| Approach | Upfront cost | Ongoing cost | Notes |
|---|---|---|---|
| In-context learning (prompting with examples) | Very low | Tokens for examples on every request | No training; limited by context window |
| RAG | Low to medium (indexing, vector store) | Retrieval plus extra context tokens | Keeps knowledge current without retraining |
| Fine-tuning | Medium to high (training job, labelled data) | Hosting the custom model | Changes weights for style or task behaviour |
| Continued pre-training | High (large unlabelled corpus) | Hosting | Domain adaptation |
| Pre-training from scratch | Very high | Hosting | Rarely needed |
| Model distillation | Medium (teacher outputs, student training) | Lower inference cost | Smaller model with similar quality for a task |

## Exam-style points from practice sets

- **Prompt templates** fix instructions for style, tone, language and length, so they are the usual answer when output must be concise or follow a specific style. Raising temperature or top-k makes output more varied, not more controlled.
- **Few-shot for classification:** include a few labelled examples of the same task (for example reviews labelled positive or negative) before the new input. Examples of unrelated tasks confuse the model.
- **Consistency:** lower the temperature to get more consistent, focused answers to the same prompt.
- **Least operational overhead:** zero-shot prompting needs only an instruction; few-shot needs examples; fine-tuning and continued pre-training need data and training.
- **Prompt refinement:** iteratively editing and testing the prompt is the simplest way to get responses that follow approved tone and messaging.
- **Fine-tuning data:** labelled prompt and completion pairs, usually in JSONL format.
- **Evaluating an image classification foundation model:** compare predictions with a labelled benchmark dataset for an automatic accuracy measure.

**Go deeper**: [Prompt engineering deep dive](../../deep-dives/prompt-engineering.md)

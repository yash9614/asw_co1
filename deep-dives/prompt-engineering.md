# Deep Dive: Prompt Engineering

Existing notes: [Foundation model applications and prompt engineering](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md).

## Anatomy of a prompt

- **Instruction**: what the model should do.
- **Context**: background information the model needs.
- **Input data**: the content to process.
- **Output indicator**: the desired format, such as "Answer as JSON".
- **Negative prompt**: what the model should avoid, for example "Do not mention prices".

## Techniques

| Technique | Meaning | Small example |
|-----------|---------|---------------|
| Zero-shot | Ask without examples | "Classify the sentiment of this review: 'The battery died in a day.'" |
| Single-shot (one-shot) | Give one example | "Review: 'Great screen.' Sentiment: Positive. Review: 'Battery died.' Sentiment:" |
| Few-shot | Give several examples | Provide three labeled reviews before the new review |
| Chain-of-thought | Ask the model to reason step by step | "A store sold 12 items on Monday and twice as many on Tuesday. Think step by step, then give the total." |
| Role or system prompt | Set a persona or behavior | System: "You are a patient tutor for beginners." |
| Prompt template | Reusable prompt with placeholders | "Summarize the following {{document_type}} in {{number}} bullet points." |
| Negative prompting | State what not to do | "Explain the result. Do not include customer names." |

**In-context learning** is the general idea of teaching a model through instructions and examples in the prompt without changing its weights.

## Inference parameters

| Parameter | Effect | Guidance |
|-----------|--------|----------|
| Temperature | Lower values make output more focused and repeatable; higher values make it more varied | Low for factual extraction; higher for brainstorming |
| Top-p | Samples from the smallest set of tokens whose combined probability reaches p | Lower values narrow the choices |
| Top-k | Samples only from the k most likely next tokens | Lower values narrow the choices |
| Maximum tokens / response length | Caps output length | Controls cost and latency |
| Stop sequences | End generation when a sequence appears | Useful for structured output |

Temperature, top-p, and top-k change how tokens are selected, not how long generation takes. Longer outputs increase latency and cost.

## Worked example: improving a prompt

Weak prompt:

```text
Tell me about this ticket.
```

Improved prompt:

```text
You are a support analyst. Classify the support ticket below as billing, technical, or account.
Return only JSON with the keys "category" and "reason". Do not include personal data.

Ticket: "I was charged twice for my subscription this month."
```

The improved prompt adds a role, a clear instruction, an output format, and a negative constraint.

## Best practices

- Be specific and concise.
- Separate instructions from input, for example with delimiters.
- Specify the output format.
- Experiment and iterate; compare prompts with evaluation.
- Use prompt templates for consistency.
- Use guardrails to enforce safety policies.

## Risks and limitations

| Risk | Description | Mitigation |
|------|-------------|------------|
| Prompt injection | User input or retrieved content contains instructions that override the developer's instructions | Separate instructions from user input, validate input and output, apply guardrails, limit tool permissions |
| Jailbreaking | A user tries to bypass safety rules | Guardrails, safety testing, monitoring |
| Prompt leaking / exposure | The model reveals hidden system instructions or sensitive context | Avoid putting secrets in prompts; filter outputs |
| Prompt poisoning | Malicious content in training data, retrieved documents, or templates changes behavior | Curate and secure data sources |
| Hijacking | An attacker redirects the model's goal | Input filtering, least privilege for tools |

**Amazon Bedrock Prompt Management** lets you create, version, test, and reuse prompts.

## Choosing an approach

See the [decision table in the Bedrock deep dive](bedrock.md#decision-table-prompt-engineering-vs-rag-vs-fine-tuning-vs-continued-pre-training). Start with prompt engineering; add RAG when answers need external knowledge; fine-tune when you need consistent behavior or style that prompting cannot reliably achieve.

**Official sources**: [Prompt engineering guidelines](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-engineering-guidelines.html) · [Prompt management](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-management.html)

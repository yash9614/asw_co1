# GenAI Capabilities and Challenges

Summarised in our own words from the kananinirav study notes (MIT license) and general AWS knowledge. Touches Domains 2, 4 and 5.

## Risk overview

| Risk | What it is | Mitigations |
|---|---|---|
| Toxicity | Offensive, abusive or harmful content | Curate training data, guardrails and moderation, human review |
| Hallucinations | Confident but false output | User education, verification, labelling AI output, grounding with retrieval (RAG) |
| Plagiarism and copyright | Output reproducing protected content; misuse for cheating | Policies, detection tools, provenance/watermarking, governance |
| Prompt misuse | Attacks that manipulate or extract from models | Guardrails, prompt hardening, monitoring, access control |

## Toxicity

What counts as toxic depends on culture, audience and intent. Filtering toxic content can be hard to separate from censorship, and quoting harmful content raises questions. Mitigations: remove toxic phrases from training data, balance datasets, apply guardrails, and use human review for borderline cases.

## Hallucinations

LLMs predict likely next tokens rather than checking facts, so they can invent facts or cite fake sources. Mitigations: educate users, verify against trusted sources, label content as AI-generated or unverified, and ground answers with retrieved sources.

## Prompt misuse

| Attack | Description |
|---|---|
| Poisoning | Injecting malicious or biased data into training data |
| Prompt injection / hijacking | Hidden instructions in user input that override system instructions |
| Exposure of sensitive information | Model reveals confidential data from training or context |
| Prompt leaking | Unintended disclosure of system prompts or inputs |
| Jailbreaking | Bypassing safety constraints of a model |

**Defences:** explicit instructions to ignore unrelated or malicious requests, input and output filtering with guardrails, least-privilege access for tools, logging and monitoring, and keeping sensitive data out of prompts and training data.

```mermaid
flowchart LR
    U[User input] --> F1[Input filters / guardrails]
    F1 --> M[Foundation model]
    M --> F2[Output filters / PII redaction / grounding checks]
    F2 --> R[Response]
    F1 -. blocked .-> L[Log and monitor]
    F2 -. blocked .-> L
    R --> H[Human review for sensitive cases]
```

## Takeaway

Toxicity is about harmful content, hallucinations about false content, plagiarism about ethical and legal risk, and prompt misuse about security. Mitigation combines guardrails, human review and governance.

Related: [Responsible AI](responsible-ai.md) · [Security, compliance and governance](../aws-security-services/security-compliance-and-governance.md)

## Hallucination detection and grounding

Guide 1.2 adds hallucination detection and grounding techniques: RAG grounding, output validation and confidence scoring. See [Responsible AI and governance guide topics](responsible-ai-and-governance-guide-topics.md#hallucination-detection-and-grounding).

## Exam-style points from practice sets

- **Prompt attack mitigation:** a strong system prompt or prompt template can instruct the model to recognise and refuse manipulative requests. Combine it with Guardrails prompt attack filters, input validation and least-privilege access for anything the model can call. Limiting input tokens or raising temperature does not prevent prompt injection.

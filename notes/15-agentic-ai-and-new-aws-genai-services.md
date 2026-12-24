# 15 · Agentic AI and New AWS Generative AI Services

**Iteration 4.** Written from the official AIF-C01 exam guide version 1.2 (published October 29, 2026) and current AWS documentation, summarised in our own words. Guide version 1.2 adds agentic AI, the Model Context Protocol (MCP), and services such as Amazon Bedrock AgentCore, Strands Agents, Kiro, Amazon Quick, Amazon Nova and AWS Transform. None of these appeared in the earlier notes. The coverage of every guide item is mapped in [14 · Exam guide coverage map](14-exam-guide-coverage-map.md).

## Agentic AI

- **Agentic AI:** AI systems that pursue a goal with some autonomy. They break the goal into steps, plan, call tools or APIs, observe the results, and adjust until the task is done, instead of only answering one prompt.
- **AI agent:** a model-driven component that reasons about a task, uses tools (search, databases, code execution, business APIs), keeps memory of what happened, and acts on behalf of a user.

| Concept | How it fits with the others |
|---|---|
| AI | The broad field of systems that do tasks needing human-like intelligence |
| ML | A subset of AI that learns patterns from data |
| Deep learning | A subset of ML that uses multi-layer neural networks |
| Generative AI | AI that creates new content, usually with foundation models |
| Agentic AI | Generative AI models used inside a loop of planning, tool use and memory to complete multi-step goals |

Generative AI produces an output for a request. Agentic AI uses generative models to decide and carry out a sequence of actions. For example, a GenAI assistant drafts a reply to a customer, while an agent checks the order, issues the refund through an API, and sends the confirmation.

### Core agentic concepts named in the exam guide

| Concept | Meaning |
|---|---|
| Tool usage | The agent calls external functions, APIs or services to get data or take actions it cannot do with text alone |
| Memory management | Short-term memory keeps context within a conversation; long-term memory keeps facts and preferences across sessions |
| Workflow orchestration | Coordinating steps, tools and agents in a defined or dynamic order, including branching and retries |
| Multi-agent system patterns | Several specialised agents cooperate, for example a supervisor agent that delegates to research, writing and review agents |
| Multi-agent communication patterns | How agents exchange tasks and results, for example supervisor–worker delegation, sequential hand-offs, or peer-to-peer messages |
| Model Context Protocol (MCP) | An open standard for connecting AI models and agents to external tools and data sources through a common interface, so each tool does not need a custom integration |

```mermaid
flowchart LR
    U[User goal] --> A[Agent: plan next step]
    A --> T{Need a tool?}
    T -->|Yes| M[MCP server or API]
    M --> O[Observation]
    O --> A
    A --> MEM[(Memory)]
    MEM --> A
    T -->|No, task done| R[Final result]
```

### Business applications of AI agents

- Customer service agents that look up orders, process returns and escalate to people.
- IT and operations agents that triage tickets, run diagnostics and apply fixes.
- Research agents that gather information from many sources and write a cited report.
- Software development agents that write, test and refactor code.
- Back-office agents that extract data from documents and enter it into business systems.

## AWS services for agentic and generative AI (guide 1.2)

| Service | What it is | Exam keyword |
|---|---|---|
| Amazon Bedrock | Fully managed access to foundation models through an API, with Knowledge Bases, agents, Guardrails and evaluation | Build custom GenAI apps without managing infrastructure |
| Amazon Bedrock AgentCore | An agentic platform to build, deploy and operate agents securely at scale, with any framework and any foundation model | Deploy and run agents in production |
| Strands Agents | An open-source SDK for building AI agents; listed under Developer Tools in the guide | Open-source agent framework |
| Kiro | An AI-powered development environment that helps build software from prototype to production across IDE, CLI and other surfaces; listed under Developer Tools | Agentic coding / AI development environment |
| Amazon Quick | An AI-powered assistant for work that automates tasks, analyses data, builds apps and does research through natural-language chat | Business assistant, analytics, automation |
| Amazon Nova | Amazon's family of foundation models, accessed through Amazon Bedrock | Amazon's own FMs |
| AWS Transform | Agentic AI service that accelerates modernisation and migration of infrastructure, applications and code | Modernise legacy systems with agents |
| Amazon SageMaker AI | Build, train and deploy ML models (Amazon SageMaker was renamed Amazon SageMaker AI on December 3, 2024) | Custom ML |
| SageMaker JumpStart | Hub of pre-trained and foundation models | Start from a pre-trained model |

### Amazon Bedrock AgentCore

AgentCore is made of modular services that can be used together or separately, with open-source frameworks such as Strands Agents, LangGraph, CrewAI and LlamaIndex ([AgentCore overview](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)).

| Capability | Purpose |
|---|---|
| Runtime | Secure, serverless environment to deploy and scale agents and tools, with session isolation |
| Memory | Short-term memory for multi-turn conversations and long-term memory across sessions |
| Gateway | Turns APIs, Lambda functions and services into MCP-compatible tools for agents |
| Identity (AgentCore Identity) | Manages agent identity, access and authentication; works with identity providers |
| Policy (Policy in AgentCore) | Deterministic, fine-grained rules that keep agent actions within defined boundaries, for example intercepting tool calls before they run |
| Code Interpreter | Isolated sandbox for agents to run code |
| Browser | Managed browser for agents to interact with websites |
| Observability | Traces and monitors each step of an agent's workflow in production |

The exam guide names **Amazon Bedrock AgentCore Identity** and **Policy in AgentCore** in task 5.1 (securing AI systems): Identity controls *who or what* the agent is and what it can access, and Policy controls *which actions* the agent is allowed to take.

### Amazon Quick and Amazon Q

- **Amazon Quick** (called **AWS Quick** in the AWS documentation) evolved from Amazon QuickSight. Its features include Quick Sight (business intelligence dashboards), Flows (no-code automation of routine tasks), Automate (enterprise process orchestration), Index (connect company data so answers are grounded), Research (cited research reports) and Apps ([What is AWS Quick?](https://docs.aws.amazon.com/quicksuite/latest/userguide/what-is.html)).
- **Amazon Q Business** is no longer open to new customers; AWS points to Amazon Quick for similar capabilities ([What is Amazon Q Business?](https://docs.aws.amazon.com/amazonq/latest/qbusiness-ug/what-is.html)). Guide 1.2 lists Amazon Quick in scope and does not list Amazon Q.
- Older practice questions in this repository still mention Amazon Q variants. Treat them as background; for new questions, scenarios about an employee assistant over company data map to Amazon Quick.

### Amazon Nova

Amazon Nova models are accessed through Amazon Bedrock ([What is Amazon Nova?](https://docs.aws.amazon.com/nova/latest/userguide/what-is-nova.html)). Categories:

| Category | Examples | Use |
|---|---|---|
| Understanding | Nova Premier, Pro, Lite (multimodal); Nova Micro (text only, lowest latency) | Chat, RAG, agents, document and video understanding |
| Creative content | Nova Canvas (images), Nova Reel (video) | Marketing and media content generation |
| Speech | Nova Sonic | Real-time voice conversations |

Model line-ups change; the exam tests categories and trade-offs (capability, cost, latency, modality), not version numbers.

### AWS Transform

AWS Transform uses AI agents to accelerate transformation of infrastructure, applications and code, for example migrating servers to Amazon EC2, modernising .NET applications, and containerising source code ([What is AWS Transform?](https://docs.aws.amazon.com/transform/latest/userguide/what-is-service.html)).

## New concepts for foundation model applications

### Context engineering

**Context engineering** is designing and managing everything the model sees in its context window: the system prompt, instructions, retrieved documents (RAG), conversation history, memory, tool results and examples. Good context engineering gives the model the right information in the right form, within token limits. It is broader than prompt engineering, which focuses on the wording of the prompt.

### Token-based pricing

Most foundation model APIs charge by **tokens**: input tokens (the prompt and context) and output tokens (the response), sometimes at different rates. Effects:

- Longer prompts, more retrieved chunks and longer answers cost more.
- Output tokens are often priced higher than input tokens, so limiting output length saves money.
- Larger, more capable models usually cost more per token.
- Cost and latency both grow with token count.

### Prompt caching

**Prompt caching** is an optional Amazon Bedrock feature that reuses previously processed prompt content to reduce response latency and input token costs. It helps when long, repeated context (for example a large document or a long system prompt) is sent with many queries ([Prompt caching](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-caching.html)).

### In-context learning

**In-context learning** means the model learns the task from the prompt itself, for example from instructions and few-shot examples, without changing its weights. It is cheap and fast to try, but it uses context window space and tokens on every request, and it cannot add knowledge beyond what is in the prompt or the model's training.

### Model distillation

**Model distillation** trains a smaller, faster "student" model to imitate a larger, more capable "teacher" model. The student can reach similar quality for a specific use case at lower cost and latency.

### Prompt versioning and management

**Amazon Bedrock Prompt Management** lets you create, edit and save reusable prompts with variables, choose the model and inference parameters, test and compare prompt variants, save versions while iterating, and use prompts in applications or Amazon Bedrock Flows ([Prompt management](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-management.html)). Versioning lets teams track changes, compare results and roll back.

### LLM-as-a-judge

**LLM-as-a-judge** uses a strong language model to score or compare the outputs of another model, for example for correctness, helpfulness or safety. It scales better than human review but inherits the judge model's own biases and errors, so it is often combined with human evaluation.

### Evaluating RAG, agents and workflows

| Application | What to evaluate | Example measures |
|---|---|---|
| RAG | Are the retrieved passages relevant, and is the answer faithful to them? | Retrieval relevance, groundedness (faithfulness to sources), citation accuracy, answer correctness |
| Agents | Does the agent finish the task correctly, safely and efficiently? | Task success rate, correct tool selection, number of steps, errors |
| Workflows | Does the whole pipeline meet its goal? | End-to-end success rate, latency, cost per run |

Business alignment metrics named in the guide: **task completion rate**, **user satisfaction** and **cost per interaction**.

## Why AWS for generative AI

- **Advantages of AWS generative AI services:** accessibility and a lower barrier to entry (APIs instead of infrastructure), efficiency, cost-effectiveness (pay per use), speed to market, and the ability to meet business objectives.
- **Benefits of AWS infrastructure for generative AI:** security, compliance, responsibility and safety, for example encryption, private connectivity, Guardrails and compliance programs.
- **Cost trade-offs:** responsiveness, availability, redundancy, performance and regional coverage versus cost; token-based pricing versus provisioned throughput; and the extra cost of custom models.

Related: [05 · Applications of Foundation Models](05-foundation-model-applications.md) · [09 · Amazon Bedrock in depth](09-amazon-bedrock.md) · [16 · Responsible AI, security and governance additions](16-responsible-ai-security-governance-additions.md)

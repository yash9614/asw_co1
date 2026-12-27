# High-Yield Comparison Tables (AIF-C01)

These tables cover the distinctions that appear most often in practice questions.

## Foundation Model Customization Ladder (Cost & Effort Order)

| Approach | Effort / Cost | When to Use | Changes Model Weights? |
|----------|---------------|-------------|------------------------|
| Prompt engineering | Lowest | Quick adaptation, style, format | No |
| RAG (Retrieval-Augmented Generation) | Low–Medium | Need current or proprietary knowledge | No |
| Fine-tuning | Medium–High | Change style, tone, or task performance on domain data | Yes |
| Continued pre-training | High | Adapt to new domain or language with large unlabeled data | Yes |
| Pre-training from scratch | Highest | Completely new model or architecture | Yes |

## SageMaker Inference Options

| Option | Latency | Payload | Processing Time | Scales to Zero? | Best For |
|--------|---------|---------|-----------------|-----------------|----------|
| Real-time | ms–s | Up to 6 MB | Up to 60 s | No (always-on) | Interactive apps, chatbots |
| Serverless | Low (cold starts possible) | Up to 6 MB | Up to 60 s | Yes | Intermittent or unpredictable traffic |
| Asynchronous | Near real-time | Up to 1 GB | Up to 1 hour | Can | Large payloads or long jobs |
| Batch Transform | Minutes–hours | Large datasets | Hours | N/A | Bulk scoring, no persistent endpoint |

## Prompt Inference Parameters

| Parameter | Low Value | High Value | Affects Latency? | Common Trap |
|-----------|-----------|------------|------------------|-------------|
| Temperature | More deterministic / focused | More diverse / creative | No | Higher does not mean more accurate |
| Top-p | Narrower token set | Wider token set | No | |
| Top-k | Fewer candidate tokens | More candidate tokens | No | |
| Max length | Shorter output | Longer output | Yes (output tokens) | |

## Key Evaluation Metrics

| Metric | Used For | What It Measures |
|--------|----------|------------------|
| Accuracy | Classification | Overall correct predictions |
| Precision | Classification | Of predicted positives, how many are true |
| Recall | Classification | Of actual positives, how many were found |
| F1 | Classification | Harmonic mean of precision & recall |
| AUC / ROC | Classification | Ability to rank positives over negatives |
| RMSE / MAE | Regression | Prediction error magnitude |
| BLEU / ROUGE | Generative (text) | N-gram overlap with reference |
| Faithfulness / Groundedness | RAG / Generative | How well answers stick to retrieved context |

## Bedrock Guardrails Features

| Feature | Purpose | Typical Use |
|---------|---------|-------------|
| Content filters | Block harmful categories (hate, violence, etc.) | Safety |
| Denied topics | Block specific subjects | Compliance, policy |
| Word filters | Custom word/phrase lists | Brand protection, profanity |
| Sensitive information filters | Detect and mask PII | Privacy |
| Contextual grounding | Check if response is grounded in provided context | Reduce hallucinations in RAG |
| Automated Reasoning checks | Logical consistency checks | High-stakes reasoning |

## Bedrock vs SageMaker (Quick Decision)

| Need | Prefer |
|------|--------|
| Call foundation models via API, serverless, minimal ops | Bedrock |
| Train or heavily customize models on your own data | SageMaker |
| RAG, agents, Guardrails with low ops | Bedrock |
| Full MLOps control, classical ML, custom containers | SageMaker |
| Fastest time-to-production for GenAI features | Bedrock |

These tables pair with the domain notes and the keyword map in `notes/08-exam-tips-and-traps.md`.

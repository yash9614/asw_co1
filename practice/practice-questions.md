# AIF-C01 Practice Questions (Curated)

Cleaned and polished examples drawn from the exact practice sets in the shared Google Drive folder (notably Set-10 and related sets). These are **practice-style questions with explanations**, not official AWS exam questions.

Questions below are representative high-yield items covering all five domains. Full sets contain additional volume.

## Domain 5 – Security, Compliance & Governance

### Question 1
A company must log every API request made to Amazon Bedrock and retain the logs securely for 5 years at the lowest possible cost. Log access patterns are unpredictable. Which combination meets these requirements?

**Answer: A. AWS CloudTrail delivering logs to Amazon S3 Intelligent-Tiering**

AWS CloudTrail records every API call made to Amazon Bedrock. Delivering those logs to Amazon S3 Intelligent-Tiering provides secure long-term retention at the lowest cost. Intelligent-Tiering automatically moves objects between tiers based on actual access patterns—ideal when access is unpredictable.

- CloudWatch is for metrics, not full API logging.
- Audit Manager collects compliance evidence, not primary API logging.
- S3 Standard is more expensive for long-term, infrequent access.

### Question 2
A security team wants to continuously check that all SageMaker AI notebook instances have direct internet access disabled and to flag any that do not. Which AWS service meets this requirement?

**Answer: D. AWS Config**

AWS Config continuously records the configuration of AWS resources (including SageMaker notebook instances) and can evaluate them against rules. It can flag notebooks that have direct internet access enabled.

## Domain 2 / 3 – Generative AI & Applications

### Question 3
A retail chain wants business users to ask questions such as "Show total sales of our top 10 products by store for the last 12 months" and get charts automatically. Which AWS solution should the company use?

**Answer: D. Amazon Q in Amazon QuickSight**

Amazon Q in Amazon QuickSight lets business users ask natural-language questions about their data and automatically generates the corresponding visualizations and insights.

- Q Developer is for coding assistance.
- Q in Chatbot / EC2 are not the primary BI natural-language interface.

### Question 4
A company is building generative AI apps on Amazon Bedrock. The team wants to evaluate subjective qualities such as helpfulness and style across thousands of responses at scale, without recruiting a human workforce. Which evaluation job type should the team use?

**Answer: B. Model evaluation jobs that use a judge model (LLM-as-a-judge)**

LLM-as-a-judge (or model-based evaluation) allows another LLM to score responses against criteria such as helpfulness and style at scale without a human workforce. Built-in algorithmic metrics (BLEU, ROUGE, etc.) measure objective overlap, not subjective qualities. Human reviewers work but require people.

### Question 5
A RAG chatbot answers questions about product warranties. Answers often miss details because only 2 passages are retrieved for each question, even though the relevant information spans 5 passages. What is the BEST adjustment?

**Answer: A. Increase the number of retrieved results passed to the model**

In RAG, the system retrieves a limited number of passages (top-k) and passes them as context. If relevant details span 5 passages but only 2 are retrieved, the model never sees the missing information. Increasing the number of retrieved results directly supplies more complete context.

- Changing max tokens, prompting style, or temperature does not bring in missing retrieved passages.

### Question 6
An insurance company stores known patterns of fraudulent behavior as relationships between claimants, addresses, phone numbers, and repair shops. Investigators want a graph-based ML tool to uncover hidden fraud rings. Which AWS service meets these requirements?

**Answer: C. Amazon Neptune**

Amazon Neptune is a graph database optimized for storing and querying relationships. It is suitable for graph-based analysis of fraud rings that involve interconnected entities.

- Aurora is relational; MemoryDB is in-memory key-value / Redis-compatible.

---

## How to Use

1. Attempt each question before reading the explanation.
2. Map the question back to the domain and the relevant note (especially `comparisons.md` and Domain 2/3/5 notes).
3. Review the full practice sets in the original Drive folder for additional volume.
4. Combine with the keyword map in `notes/08-exam-tips-and-traps.md`.

**Source**: Analyzed and cleaned from the practice sets in the shared Google Drive folder (Set-10 and related materials). Last updated: December 2026.

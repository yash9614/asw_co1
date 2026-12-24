# 10 · Vector Stores and GenAI Building Blocks

**Beyond the slides.** Tokens and embeddings are mentioned briefly in the slides; vector databases are not covered. This note uses well-established AWS knowledge; vector store options for Bedrock Knowledge Bases were checked against the AWS docs in iteration 4 (see below).

## Tokens, embeddings and context windows

- **Token:** a unit of text (word, sub-word or character) that a model processes. Cost and limits are often measured in tokens.
- **Embedding:** a vector of numbers representing meaning. Similar meanings are close together, which enables semantic search.
- **Embedding model:** converts text (or images) into embeddings.
- **Context window:** the maximum tokens a model can consider in one request, including prompt and response. Long documents may need chunking or RAG.

## Vector stores on AWS

| Option | Good fit |
|---|---|
| Amazon OpenSearch Service / Serverless (vector engine) | Large-scale semantic and hybrid search; common choice for Bedrock Knowledge Bases |
| Amazon Aurora PostgreSQL / Amazon RDS for PostgreSQL with pgvector | Teams already using PostgreSQL who want vectors next to relational data |
| Amazon Neptune Analytics | Graph data combined with vector similarity |
| Amazon DocumentDB | Document database workloads that add vector search |
| Amazon MemoryDB | In-memory, very low-latency vector search |
| Amazon S3 Vectors | Storing and querying vectors directly in S3; generally available since December 2, 2025 ([AWS announcement](https://aws.amazon.com/about-aws/whats-new/2025/12/amazon-s3-vectors-generally-available/)); suited to infrequent queries and lower cost |

```mermaid
flowchart TD
    Q{What data and needs?} --> G{Graph relationships matter?}
    G -->|Yes| N[Neptune Analytics]
    G -->|No| P{Already on PostgreSQL?}
    P -->|Yes| A[Aurora / RDS PostgreSQL + pgvector]
    P -->|No| L{Need very low latency in memory?}
    L -->|Yes| M[MemoryDB]
    L -->|No| D{Document database already in use?}
    D -->|Yes| DOC[DocumentDB]
    D -->|No| O[OpenSearch Service / Serverless]
```

## Evaluation metrics for generative models

| Metric | Task | Idea |
|---|---|---|
| ROUGE | Summarisation | Overlap of n-grams between generated and reference summaries |
| BLEU | Translation | Precision of n-gram overlap with reference translations |
| BERTScore | Semantic similarity | Compares embeddings of generated and reference text |
| Perplexity | Language modelling | How well the model predicts text; lower is better |
| Human evaluation | Any | People rate quality, relevance, safety |

## Cost and latency trade-offs

| Choice | Lower cost / latency | Higher quality / capability |
|---|---|---|
| Model size | Smaller models, SLMs | Larger models |
| Output length | Limit max tokens | Longer answers |
| Throughput | On-demand for variable load | Provisioned throughput for steady load |
| Retrieval | Fewer retrieved chunks | More context, more tokens |
| Deployment | Batch for offline jobs | Real-time for interactive apps |

Trade-offs: bigger models and longer outputs usually cost more and take longer; smaller models are cheaper and faster but may be less capable.

Related: [09 · Amazon Bedrock in depth](09-amazon-bedrock.md)

## Iteration 4 · Bedrock Knowledge Bases vector stores

The Bedrock documentation lists these vector stores for knowledge bases: Amazon OpenSearch Serverless, Amazon OpenSearch Service managed clusters, Amazon Aurora PostgreSQL, Amazon Neptune Analytics, Amazon S3 Vectors, and third-party stores Pinecone, Redis Enterprise Cloud and MongoDB Atlas ([Prerequisites for using a vector store](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-setup.html)). Exam guide 1.2 names Amazon OpenSearch Service, Amazon Aurora, Amazon Neptune and Amazon RDS for PostgreSQL as examples of AWS services that store embeddings.

## Iteration 6 (from the practice sets)

- **Multimodal embedding models** place text and images as vectors in one shared embedding space, so search can accept text or image queries and return similar items. Example: Amazon Titan Multimodal Embeddings G1 on Amazon Bedrock, which creates embeddings from text and images for multimodal search and recommendations ([model card](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-titan-multimodal-embeddings-g1.html)). A text embedding model handles only text; generation models create content instead of supporting similarity search.

```mermaid
flowchart LR
    T[Text query] --> M[Multimodal embedding model]
    I[Image query] --> M
    D[Catalogue images and text] --> M
    M --> V[(Vector store: shared embedding space)]
    V --> R[Similarity search results]
```

## Iteration 7 (from practice set 4)

- **Amazon OpenSearch Service for RAG:** its k-nearest neighbour (k-NN) vector search finds the stored embeddings closest to a query embedding, which is what makes it usable as a vector store.

```mermaid
flowchart LR
    subgraph Offline [Offline batch processing]
        D[Source documents] --> C[Chunk documents]
        C --> E[Create content embeddings]
        E --> I[(Build or update vector index)]
    end
    subgraph Online [At query time]
        U[User question] --> QE[Embed query]
        QE --> R[Retrieve similar chunks]
        I --> R
        R --> G[Generate grounded answer]
    end
```

# Deep Dive: SageMaker AI Inference Options

Existing notes: [Deployment and inference options](../section/sagemaker/aws-sagemaker.md#deployment-and-inference-options) · [Comparison table](../comparisons.md#sagemaker-inference-options).

Amazon SageMaker AI (formerly Amazon SageMaker) can host models in several ways. Choose based on latency, payload size, processing time, traffic pattern, and cost.

## Options

| Option | How it works | Latency | Payload and time limits | Idle cost |
|--------|--------------|---------|-------------------------|-----------|
| **Real-time inference** | An endpoint runs on instances that stay available | Milliseconds to seconds | Up to 6 MB; up to 60 seconds | Instances are billed while running |
| **Serverless inference** | AWS runs the model without you managing instances and scales with traffic | Low, but cold starts are possible after idle periods | Up to 4 MB; up to 60 seconds | Scales down when idle |
| **Asynchronous inference** | Requests are queued; results are written to Amazon S3; optional notifications | Near real-time, with queueing | Up to 1 GB; up to 1 hour | Can scale to zero |
| **Batch transform** | A job reads a dataset from S3, scores it, writes results to S3, and stops | Minutes to hours | Large datasets; up to 100 MB per mini-batch request | No endpoint remains after the job |

Limits are from the AWS documentation as summarized in the existing SageMaker notes. The course slides list 6 MB for serverless; current documentation lists 4 MB.

## Decision criteria

```mermaid
flowchart TD
    A[How will predictions be used?] --> B{Needed immediately by an application?}
    B -->|No: score a whole dataset offline| C[Batch transform]
    B -->|Yes| D{Payload over 6 MB or processing over 60 seconds?}
    D -->|Yes| E[Asynchronous inference]
    D -->|No| F{Traffic intermittent or unpredictable, and cold starts acceptable?}
    F -->|Yes| G[Serverless inference]
    F -->|No: steady traffic, consistent low latency| H[Real-time inference]
```

| Scenario | Best fit | Why |
|----------|----------|-----|
| Mobile app needs predictions in under a second all day | Real-time | Always-on instances give consistent low latency |
| Internal tool used a few times a day | Serverless | Pay for usage; idle capacity scales down |
| Users upload large documents or videos for processing | Asynchronous | Supports large payloads and long processing, with results in S3 |
| Score last month's transactions overnight | Batch transform | Offline bulk scoring with no persistent endpoint |
| Predictions needed only when new data arrives, with long gaps | Asynchronous or serverless | Both can scale down when idle |

## Related deployment choices

- **SageMaker JumpStart** provides pre-trained and foundation models that can be deployed to SageMaker endpoints or used in Bedrock, depending on the model.
- **Multi-model endpoints** host many models behind one endpoint to save cost.
- **Inference pipelines** chain preprocessing, prediction, and postprocessing.
- **SageMaker Neo** compiles models for faster inference on target hardware.
- Monitoring deployed models is covered in [Responsible AI](responsible-ai.md#model-monitor-basics).

**Exam tip**: "large payload" or "long processing time" points to asynchronous inference. "Entire dataset", "overnight", or "no persistent endpoint" points to batch transform. "Intermittent traffic" points to serverless. "Consistent low latency" points to real-time.

**Official sources**: [Deploy models for inference](https://docs.aws.amazon.com/sagemaker/latest/dg/deploy-model.html) · [Supported features by inference option](https://docs.aws.amazon.com/sagemaker/latest/dg/model-deploy-feature-matrix.html)

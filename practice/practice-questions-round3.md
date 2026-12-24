# Practice Questions — Round 3

Original questions on topics added from the kananinirav study notes: ML project phases, hyperparameters, association rules, service features, Bedrock evaluation and monitoring, GenAI risks, governance, exam format, and a case study. Includes multiple-response, ordering and matching items. Each answer is directly below its question.

| Section | Questions |
|---|---|
| [AI and ML fundamentals](#ai-and-ml-fundamentals) | T1–T8 |
| [AWS AI services](#aws-ai-services) | T9–T17 |
| [Generative AI and foundation models](#generative-ai-and-foundation-models) | T18–T27 |
| [Responsible AI, security and governance](#responsible-ai-security-and-governance) | T28–T36 |
| [Exam format and cloud basics](#exam-format-and-cloud-basics) | T37–T39 |
| [Case study](#case-study) | T40–T42 |

## AI and ML fundamentals

### T1. A supermarket wants to find which products are frequently bought together. Which technique fits?

- A. Image classification
- B. Linear regression
- C. Reinforcement learning
- D. Association rule learning

**Answer:** D
**Explanation:** Association rules find items that occur together. [01](../notes/01-ai-ml-fundamentals.md)

---

### T2. Which algorithm is classically associated with association rule learning?

- A. Apriori
- B. Random Cut Forest
- C. K-means
- D. DeepAR

**Answer:** A
**Explanation:** Apriori.

---

### T3. Which hyperparameter controls the step size when updating model weights?

- A. Batch size
- B. Learning rate
- C. Number of epochs
- D. Early stopping patience

**Answer:** B
**Explanation:** Learning rate is the step size.

---

### T4. Training for too many epochs most commonly leads to:

- A. Underfitting
- B. Lower data quality
- C. Overfitting
- D. Data leakage from the test set

**Answer:** C
**Explanation:** Too many epochs can overfit.

---

### T5. (Multiple response) Which TWO can help reduce overfitting? (Select TWO.)

- A. Early stopping
- B. Training longer on the same small dataset
- C. More diverse training data
- D. Removing the validation set

**Answer:** A, C
**Explanation:** Early stopping and more diverse data reduce overfitting.

---

### T6. Which tuning method tries every combination of hyperparameter values?

- A. Grid search
- B. Data augmentation
- C. Random search
- D. Early stopping

**Answer:** A
**Explanation:** Grid search is exhaustive.

---

### T7. (Ordering) Put these ML project phases in order.

1. Deployment  2. Define business goals  3. Model development  4. Data processing  5. Monitoring

**Answer:** 2 → 4 → 3 → 1 → 5
**Explanation:** Goals, data, modelling, deployment, monitoring.

---

### T8. RLHF mainly helps to:

- A. Reduce the size of the model
- B. Encrypt the training data
- C. Replace the need for any human involvement
- D. Align model outputs with human preferences

**Answer:** D
**Explanation:** RLHF aligns outputs with human feedback.

---

## AWS AI services

### T9. A media company wants Rekognition to detect its own product logos. Which feature fits?

- A. Rekognition face comparison
- B. Rekognition Custom Labels
- C. Rekognition content moderation
- D. Rekognition celebrity recognition

**Answer:** B
**Explanation:** Custom Labels trains on your own images. [04](../notes/04-aws-ai-services.md)

---

### T10. Which service can detect protected health information (PHI) in clinical text?

- A. Amazon Comprehend PII detection
- B. Amazon Macie
- C. Amazon Comprehend Medical
- D. Amazon Textract

**Answer:** C
**Explanation:** Comprehend Medical detects PHI.

---

### T11. Which Transcribe feature detects toxic content using tone, pitch and transcribed words?

- A. Custom Labels
- B. Speech marks
- C. Channel identification
- D. Toxicity detection

**Answer:** D
**Explanation:** Transcribe toxicity detection.

---

### T12. What is the difference between a Transcribe custom vocabulary and a custom language model?

- A. Custom language models only work for translation
- B. Vocabulary is for images
- C. Vocabulary adds specific words; custom language model adds domain context
- D. They are identical

**Answer:** C
**Explanation:** Words vs context.

---

### T13. Which Polly feature provides timing information for words to support lip-syncing?

- A. Lexicons
- B. Speech marks
- C. Speaking styles
- D. Neural voices

**Answer:** B
**Explanation:** Speech marks give timing.

---

### T14. Which Kendra capability uses user feedback to promote preferred results?

- A. Incremental learning
- B. Relevance tuning by document attributes
- C. FAQ matching
- D. Incremental data source sync

**Answer:** A
**Explanation:** Incremental learning. Note: Amazon Kendra is no longer open to new customers (since July 30, 2026); AWS recommends Amazon Bedrock Knowledge Bases for similar capabilities ([Amazon Kendra availability change](https://docs.aws.amazon.com/kendra/latest/dg/kendra-availability-change.html)).

---

### T15. Which service provides a crowdsourced workforce for human intelligence tasks such as labelling images?

- A. Amazon SageMaker Ground Truth Plus
- B. Amazon Mechanical Turk
- C. Amazon Augmented AI (A2I)
- D. SageMaker Canvas

**Answer:** B
**Explanation:** Mechanical Turk.

---

### T16. (Matching) Match the hardware to its main purpose.

1. AWS Trainium  2. AWS Inferentia  3. Amazon Mechanical Turk
A. Low-cost, high-throughput inference  B. Training deep learning models  C. Human task marketplace

**Answer:** 1-B, 2-A, 3-C
**Explanation:** Hardware and workforce.

---

### T17. A2I sends which predictions to human reviewers?

- A. All predictions
- B. Only predictions the model is confident about
- C. Low-confidence predictions
- D. A random sample of predictions

**Answer:** C
**Explanation:** Low-confidence predictions go to review. Note: Amazon SageMaker A2I is no longer open to new customers ([Using Amazon Augmented AI for Human Review](https://docs.aws.amazon.com/sagemaker/latest/dg/a2i-use-augmented-ai-a2i-human-review-loops.html)).

---

## Generative AI and foundation models

### T18. An LLM gives outdated answers about recent events because of its:

- A. Context window size
- B. Temperature setting
- C. Tokenizer vocabulary
- D. Knowledge cutoff

**Answer:** D
**Explanation:** Knowledge cutoff. [02](../notes/02-generative-ai-fundamentals.md)

---

### T19. Which fine-tuning type uses unlabelled domain text?

- A. Continued pre-training
- B. Zero-shot prompting
- C. Instruction-based fine-tuning
- D. RAG

**Answer:** A
**Explanation:** Continued pre-training uses unlabelled data. [09](../notes/09-amazon-bedrock.md)

---

### T20. Instruction-based fine-tuning data consists of:

- A. Prompt–completion pairs
- B. Unlabelled domain text
- C. Human rankings of responses
- D. Retrieved documents added to the prompt

**Answer:** A
**Explanation:** Prompt–completion pairs.

---

### T21. Fine-tuning is a form of:

- A. Unsupervised learning
- B. Reinforcement learning
- C. Self-supervised pre-training from scratch
- D. Transfer learning

**Answer:** D
**Explanation:** Fine-tuning is transfer learning.

---

### T22. In Bedrock automatic model evaluation, what compares model answers with benchmark answers?

- A. A human review workforce only
- B. Metrics or a judge model
- C. A human only
- D. The embedding model used for retrieval

**Answer:** B
**Explanation:** Automatic evaluation uses metrics or a judge model.

---

### T23. Which Bedrock feature records model inputs and outputs for monitoring?

- A. Model evaluation jobs
- B. Prompt Management
- C. Model invocation logging
- D. Watermark detection

**Answer:** C
**Explanation:** Invocation logging.

---

### T24. Which Bedrock feature checks whether an image was generated by Amazon Titan Image Generator?

- A. Watermark detection
- B. Guardrails content filters
- C. Model invocation logging
- D. Model evaluation

**Answer:** A
**Explanation:** Watermark detection.

---

### T25. (Multiple response) Which TWO do NOT affect Bedrock pricing? (Select TWO.)

- A. Top-p
- B. Chosen model
- C. Temperature
- D. Number of input tokens

**Answer:** A, C
**Explanation:** Sampling parameters change behaviour, not price.

---

### T26. (Matching) Match the prompting technique to the scenario.

1. Zero-shot  2. Few-shot  3. Chain-of-thought  4. RAG
A. Need consistent output format  B. Need external or current information  C. Quick task relying on model knowledge  D. Complex multi-step reasoning

**Answer:** 1-C, 2-A, 3-D, 4-B
**Explanation:** Technique selection. [05](../notes/05-foundation-model-applications.md)

---

### T27. Which prompt attack is also described as making the model ignore the prompt template?

- A. Data poisoning
- B. Model inversion
- C. Prompt injection
- D. Prompt leaking

**Answer:** C
**Explanation:** Prompt injection. [12](../notes/12-genai-challenges-and-risks.md)

---

## Responsible AI, security and governance

### T28. Which term describes how easily a person can directly understand a model's decision process?

- A. Robustness
- B. Interpretability
- C. Veracity
- D. Inclusivity

**Answer:** B
**Explanation:** Interpretability. [06](../notes/06-responsible-ai.md)

---

### T29. Which model type is generally highly interpretable?

- A. Large ensemble
- B. LLM
- C. Deep neural network
- D. Decision tree

**Answer:** D
**Explanation:** Decision trees.

---

### T30. Which plot shows how one feature affects predictions while others are held constant?

- A. ROC curve
- B. Histogram
- C. Partial dependence plot
- D. Confusion matrix

**Answer:** C
**Explanation:** Partial dependence plot.

---

### T31. Which service lets you download AWS compliance reports such as SOC or ISO?

- A. AWS Artifact
- B. AWS Audit Manager
- C. AWS Config
- D. AWS Trusted Advisor

**Answer:** A
**Explanation:** Artifact reports. [07](../notes/07-security-compliance-governance.md)

---

### T32. Which service scans EC2, container images and Lambda for software vulnerabilities?

- A. Amazon Macie
- B. Amazon Inspector
- C. AWS Config
- D. AWS CloudTrail

**Answer:** B
**Explanation:** Inspector.

---

### T33. A resource was deleted and you need to find who did it. Which service do you check first?

- A. AWS Config
- B. Amazon CloudWatch metrics
- C. AWS Trusted Advisor
- D. AWS CloudTrail

**Answer:** D
**Explanation:** CloudTrail.

---

### T34. (Multiple response) Which TWO are examples of prompt misuse risks? (Select TWO.)

- A. Data poisoning
- B. Prompt leaking
- C. Training data leakage
- D. Jailbreaking

**Answer:** B, D
**Explanation:** Jailbreaking and prompt leaking.

---

### T35. (Matching) Match the risk.

1. Poisoning  2. Jailbreaking  3. Hallucination
A. Bypassing model safety constraints  B. Injecting malicious data into training data  C. Confident but false output

**Answer:** 1-B, 2-A, 3-C
**Explanation:** Risk definitions.

---

### T36. Which data lineage element records licences and terms of use of datasets?

- A. Data retention policy
- B. Source citation
- C. Feature attribution
- D. Model evaluation report

**Answer:** B
**Explanation:** Source citation.

---

## Exam format and cloud basics

### T37. How is the AIF-C01 exam scored overall?

- A. Pass/fail per question type
- B. Must pass every domain separately
- C. Negative marking for wrong answers
- D. Compensatory scaled score; pass overall

**Answer:** D
**Explanation:** Compensatory scoring. [13](../notes/13-exam-format-and-cloud-basics.md)

---

### T38. Which cloud characteristic means resources can scale up or down quickly?

- A. Measured service
- B. Broad network access
- C. Rapid elasticity
- D. Resource pooling

**Answer:** C
**Explanation:** Rapid elasticity.

---

### T39. (Matching) Match the cloud service model.

1. IaaS  2. PaaS  3. SaaS
A. Use a finished application  B. Virtual servers such as EC2  C. Platform to deploy apps without managing servers

**Answer:** 1-B, 2-C, 3-A
**Explanation:** Service models.

---

## Case study

*Scenario:* A healthcare company wants an internal assistant that answers staff questions using frequently updated clinical guidelines stored in Amazon S3. Answers must cite sources. The assistant must not reveal patient identifiers, and low-confidence or sensitive answers should be reviewed by clinicians. The company also needs records of who accessed the system.

### T40. Which approach best keeps answers current without retraining?

- A. RAG with a Bedrock knowledge base
- B. Raising temperature
- C. Batch transform
- D. Continued pre-training every day

**Answer:** A
**Explanation:** RAG updates with documents and supports citations.

---

### T41. (Multiple response) Which TWO help prevent exposure of patient identifiers? (Select TWO.)

- A. Amazon Comprehend Medical PHI detection
- B. Removing logging
- C. Guardrails sensitive information filters
- D. Increasing top-k

**Answer:** A, C
**Explanation:** Guardrails filters and Comprehend Medical PHI detection.

---

### T42. Which service records API activity for access auditing?

- A. AWS Config
- B. AWS CloudTrail
- C. Amazon CloudWatch metrics
- D. AWS Trusted Advisor

**Answer:** B
**Explanation:** CloudTrail.

---

Previous: [round 2](practice-questions-round2.md) · [mock exam](mock-exam.md)

# Hands-on Labs (Low Cost)

Practical labs for AIF-C01. The earlier [study plan labs](study-plan-labs-and-logistics.md#hands-on-labs) cover the Bedrock playground, Knowledge Bases, PartyRock, and Comprehend. This page adds cost checks, Amazon Quick, SageMaker AI exploration, and a bias analysis exercise.

## Before you start: cost safety

- [ ] Check which [AWS Free Tier](https://aws.amazon.com/free/) applies to your account. New customers receive up to 200 USD in credits, and the Free plan lasts up to 6 months. Credits reduce charges but do not make every service free.
- [ ] Create an **AWS Budgets** alert before creating resources.
- [ ] Use an IAM role or IAM user, not the root user.
- [ ] Use sample or synthetic data only.
- [ ] Delete resources as soon as a lab ends, and check the bill the next day.
- [ ] Some services used in older courses, including Amazon Q Business and SageMaker Clarify, are closed to new customers. Deploying a SageMaker JumpStart model creates an endpoint that costs money while it runs. If a service is unavailable, use the console exploration alternative.

## Lab 1: Bedrock playground and inference parameters

**Cost:** charged per token. A handful of short prompts is inexpensive.

1. Open the Amazon Bedrock console and request model access if the console requires it.
2. Open a text or chat playground and select a small, low-cost model.
3. Send: "List three uses of generative AI in customer support."
4. Set temperature low, send the same prompt twice, and compare the answers. Repeat with a higher temperature.
5. Try a system prompt such as "Answer in exactly two bullet points."

**Learn:** temperature changes variation; instructions and output constraints change format.

**Cleanup:** playgrounds leave no persistent resources. Delete any saved prompts you do not need.

## Lab 2: Simple RAG with a Knowledge Base

**Cost:** embedding and generation are charged by usage. **The vector store can be the largest cost**: some quick-create options, such as OpenSearch Serverless collections, can charge while they exist even when idle. Choose the lowest-cost vector store offered, and delete it immediately afterward.

1. Create an S3 bucket and upload two or three short sample documents, such as a fictional product FAQ.
2. In Bedrock, create a knowledge base with S3 as the data source. Let Bedrock create the service role.
3. Choose an embeddings model and a vector store.
4. Sync the data source.
5. Ask a question answered by the documents and inspect the cited sources.
6. Add a document, sync again, and ask a question about the new content.

**Learn:** RAG updates knowledge by updating documents; citations show retrieved sources.

**Cleanup:** delete the knowledge base, delete the vector store it created, and empty and delete the S3 bucket, including object versions.

## Lab 3: Amazon Quick or a generative AI assistant

**Cost:** depends on the subscription or usage plan shown when you start. Check the pricing page before enabling a paid tier. Amazon Q Business is no longer open to new customers, so new accounts should explore Amazon Quick instead.

1. Open Amazon Quick if it is available to your account.
2. If you can upload a sample document, ask a question that is answered in it and check whether the answer cites the source.
3. If Quick is not available, use the Bedrock playground to compare answers with and without pasted context.

**Learn:** assistants ground answers in connected business data; access controls determine which documents a user can retrieve.

**Cleanup:** delete uploaded sample documents and any trial resources.

## Lab 4: SageMaker AI Studio and JumpStart exploration

**Cost:** opening the console is free. Creating a Studio domain can create storage that is billed, and **deploying a JumpStart model creates an endpoint that is billed while it runs**. Prefer exploration unless you are prepared to delete the endpoint right away.

1. Open the SageMaker AI console and look at Studio, JumpStart, training jobs, and endpoints.
2. Browse JumpStart models and read a model card or description, noting intended use and limitations.
3. Optional, paid: deploy a small JumpStart model to an endpoint, send one test request, then delete the endpoint immediately.
4. Look at Model Registry and Model Cards if available.

**Cleanup checklist:**
- [ ] Delete endpoints and endpoint configurations.
- [ ] Delete models.
- [ ] Stop running notebook instances or Studio apps.
- [ ] Delete Studio domains and their storage if you created them only for this lab.
- [ ] Check for leftover S3 buckets.

## Lab 5: Bias analysis on a sample dataset

**Cost:** data storage is minimal. Processing jobs are billed for compute time. SageMaker Clarify is no longer open to new customers, so new accounts may not be able to run a Clarify job.

1. Create a small synthetic CSV, for example loan applications with columns for group, income, and approval.
2. Count approvals by group and compare approval rates. This is a simple pre-training style check of the dataset.
3. If Clarify is available to your account, configure a bias analysis and read the pre-training bias metrics.
4. Otherwise, compute the comparison in a spreadsheet or notebook and read the [Clarify documentation](https://docs.aws.amazon.com/sagemaker/latest/dg/clarify-fairness-and-explainability.html) to see how metrics are reported.

**Learn:** bias can be measured in data before training and in predictions after training.

**Cleanup:** delete the dataset, analysis outputs, processing jobs, and any S3 buckets created for the lab.

## Final check

- [ ] Review Billing and Cost Management for unexpected charges.
- [ ] Search for resources tagged for the labs.
- [ ] Keep the budget alert active.

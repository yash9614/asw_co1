# Practice Test 2

65 original questions. Each question is followed directly by a collapsible **Answer** block with the correct answer and explanation. Multiple-response questions are marked **(Select TWO.)** or similar.

| Domain | Questions |
|---|---|
| Domain 1 · Fundamentals of AI and ML | 1–13 (13) |
| Domain 2 · Fundamentals of Generative AI | 14–29 (16) |
| Domain 3 · Applications of Foundation Models | 30–47 (18) |
| Domain 4 · Guidelines for Responsible AI | 48–56 (9) |
| Domain 5 · Security, Compliance and Governance | 57–65 (9) |

## Domain 1 · Fundamentals of AI and ML

1. A manufacturer collects temperature and vibration readings from machines every minute and wants to forecast next week's readings to plan maintenance. Which type of data is this?

    - A. Unstructured text data
    - B. Graph data
    - C. Time-series data
    - D. Image data

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Measurements recorded in time order and used to forecast future values are time-series data. The readings are numeric, not images or free text, and graph data describes relationships between entities. ([AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md#types-of-data))
    </details>

2. A data science team wants to start a computer vision project quickly by using a model that someone else has already trained, then adapting it to the team's own images. Which SageMaker capability is designed for this?

    - A. SageMaker Model Monitor
    - B. SageMaker JumpStart
    - C. SageMaker Data Wrangler
    - D. SageMaker Ground Truth

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: SageMaker JumpStart offers pre-trained models and solution templates that teams can deploy or fine-tune. Ground Truth labels data, Model Monitor watches deployed models for drift, and Data Wrangler prepares and transforms data. ([Amazon SageMaker](../section/sagemaker/aws-sagemaker.md#tools-suite))
    </details>

3. A company has 200,000 product photos and needs them labelled with product categories by human workers before training an image classifier. Which SageMaker feature should it use?

    - A. SageMaker Ground Truth
    - B. SageMaker Canvas
    - C. SageMaker Clarify
    - D. SageMaker Feature Store

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: SageMaker Ground Truth builds labelled datasets with human labellers. Feature Store stores and reuses features, Clarify detects bias and explains predictions, and Canvas lets business users build models without code. ([Amazon SageMaker](../section/sagemaker/aws-sagemaker.md#tools-suite))
    </details>

4. Several teams at a bank keep recomputing the same customer features, such as average monthly spend, and get slightly different results. Which SageMaker feature lets them store, share and reuse features consistently for training and inference?

    - A. Amazon Rekognition
    - B. SageMaker Automatic Model Tuning
    - C. SageMaker Experiments
    - D. SageMaker Feature Store

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: SageMaker Feature Store is a central repository for features that can be reused across teams for both training and inference. Automatic Model Tuning searches hyperparameter values, Experiments organises training runs, and Rekognition analyses images. ([Amazon SageMaker](../section/sagemaker/aws-sagemaker.md#feature-store-details))
    </details>

5. An ML team wants to try every combination of a small set of hyperparameter values and pick the combination with the best validation score. Which tuning strategy is this?

    - A. Early stopping
    - B. Grid search
    - C. Random search
    - D. Data augmentation

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Grid search evaluates every combination in the specified grid. Random search samples combinations instead, early stopping ends training when validation performance stops improving, and data augmentation creates varied training examples. ([AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md#hyperparameters))
    </details>

6. A streaming company tests a new recommendation model. Which TWO of these measures reflect business impact rather than predictive quality? (Select TWO.)

    - A. Customer satisfaction score
    - B. F1 score
    - C. Precision
    - D. Area under the ROC curve
    - E. Revenue per user

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A, E

    Explanation: Customer satisfaction and revenue per user measure business outcomes. Precision, AUC and F1 measure how well the model predicts and are model performance metrics. ([AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md#exam-guide-12-additions))
    </details>

7. An e-commerce company wants to show each shopper products that similar shoppers also viewed. Which type of ML system is this?

    - A. Recommendation system
    - B. Forecasting
    - C. Anomaly detection
    - D. Speech recognition

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Suggesting items based on the behaviour of similar users is a recommendation task (Amazon Personalize is the AWS service for it). Anomaly detection finds unusual records, forecasting predicts future values, and speech recognition turns audio into text. ([AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md#exam-guide-12-additions))
    </details>

8. A credit union wants a model that sorts loan applications into approved or declined, and regulators require the team to document exactly how the model reaches each decision by following its internal steps. Which model type best meets this requirement?

    - A. A decision tree
    - B. A diffusion model
    - C. A deep neural network
    - D. A large language model

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: A decision tree follows a visible path of if-then splits, so the team can document how each decision is made. Neural networks, LLMs and diffusion models are complex black-box models that need separate explanation methods. ([Responsible AI](../section/ai-challenges-and-responsibilities/responsible-ai.md#exam-style-points-from-practice-sets))
    </details>

9. A manufacturer has a small dataset of images of a new machine part. Instead of training a vision model from scratch, it starts from a model already trained on millions of general images and adapts it to its parts. Which strategy is this?

    - A. Rule-based programming
    - B. Unsupervised clustering
    - C. Increasing the number of epochs
    - D. Transfer learning

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Transfer learning reuses knowledge from a pre-trained model for a related task, which saves data, time and compute. Clustering finds groups without labels, changing epochs only changes training length, and rules do not learn from data. ([AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md#exam-style-points-from-practice-sets))
    </details>

10. A labelling company wants AWS to run the whole data labelling workflow, including supplying a trained expert workforce, so its own staff do not have to build labelling applications or manage labellers. Which SageMaker offering fits?

    - A. SageMaker Feature Store
    - B. SageMaker Ground Truth Plus
    - C. SageMaker Model Monitor
    - D. SageMaker Clarify

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: SageMaker Ground Truth Plus is a turnkey labelling service in which AWS sets up the workflow and an expert workforce labels the data. Ground Truth lets you choose and manage the workforce yourself. Model Monitor watches deployed models, Clarify detects bias and explains predictions, and Feature Store stores features. ([Amazon SageMaker](../section/sagemaker/aws-sagemaker.md#exam-style-points-from-practice-sets))
    </details>

11. A team has trained an image model and wants to compile and optimise it so it runs faster and uses fewer resources on edge devices and cloud instances. Which SageMaker capability does this?

    - A. SageMaker Canvas
    - B. SageMaker Ground Truth
    - C. SageMaker Neo
    - D. SageMaker Model Cards

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: SageMaker Neo compiles and optimises trained models for the target hardware so they run faster with less memory. Ground Truth labels data, Canvas builds models without code, and Model Cards document models. ([Amazon SageMaker](../section/sagemaker/aws-sagemaker.md#exam-style-points-from-practice-sets))
    </details>

12. An online photo library wants users to search its catalogue by typing a description or by uploading a picture, and get visually and semantically similar photos back. Which type of model should power the search?

    - A. A multimodal embedding model
    - B. A text-only embedding model
    - C. A text summarisation model
    - D. An image generation model

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: A multimodal embedding model maps text and images into one shared vector space, so a text query can match images and an image query can match similar images. A text-only embedding model cannot process images, and generation or summarisation models create content rather than support similarity search. ([Vector stores and GenAI building blocks](../section/gen-ai/vector-stores-and-genai-building-blocks.md#exam-style-points-from-practice-sets))
    </details>

13. A logistics company trained a model that predicts delivery delays. When the deployed model receives data for a new shipment and returns a delay estimate, what is this process called?

    - A. Inference
    - B. Feature engineering
    - C. Hyperparameter tuning
    - D. Training

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Using a trained model to make predictions on new data is inference. Training is learning from historical data, feature engineering prepares inputs, and tuning searches training settings. ([AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md#key-terms))
    </details>

## Domain 2 · Fundamentals of Generative AI

14. An app sends a long conversation history plus a large document to a model, and the model returns an error saying the input is too long. Which limit has been exceeded?

    - A. The number of stop sequences
    - B. The context window
    - C. The temperature range
    - D. The batch size

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: The context window is the maximum number of tokens a model can consider in one request, including input and output. Batch size, temperature and stop sequences do not set this limit. ([Vector stores and GenAI building blocks](../section/gen-ai/vector-stores-and-genai-building-blocks.md#tokens-embeddings-and-context-windows))
    </details>

15. A company processes 2 million archived support tickets through a foundation model overnight to produce summaries. No user is waiting for the results, and the company wants a lower price than on-demand. Which Amazon Bedrock option fits?

    - A. Real-time inference endpoints
    - B. Provisioned Throughput
    - C. Batch inference
    - D. PartyRock

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Bedrock batch inference processes large volumes of requests offline at a discounted price. Provisioned Throughput reserves capacity for steady real-time traffic, real-time endpoints serve interactive requests, and PartyRock is a playground. ([Amazon Bedrock](../section/gen-ai/amazon-bedrock.md#throughput-and-pricing))
    </details>

16. Which TWO of the following are drawbacks a team should plan for when using generative AI? (Select TWO.)

    - A. It can produce toxic or biased content
    - B. It always gives the same answer for the same prompt
    - C. It needs no data at all
    - D. It cannot generate text
    - E. It can produce output that infringes copyright

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A, E

    Explanation: Generative AI can produce toxic or biased content and output that copies protected material. Its output is non-deterministic, it is trained on large amounts of data, and generating text is one of its main capabilities. ([GenAI introduction](../section/gen-ai/genai-introduction.md#capabilities-and-limitations))
    </details>

17. A developer wants a coding assistant that explains unfamiliar code, suggests fixes and helps upgrade applications inside the IDE. Which Amazon Q product is designed for developers?

    - A. Amazon Q Business
    - B. Amazon Comprehend
    - C. Amazon QuickSight
    - D. Amazon Q Developer

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Amazon Q Developer helps developers write, explain, debug and upgrade code. Q Business answers questions from company data, QuickSight is business intelligence, and Comprehend analyses text. ([GenAI introduction](../section/gen-ai/amazon-q.md#amazon-q-developer))
    </details>

18. A company wants to run a small language model on factory devices with limited memory, where sending data to the cloud is not possible. Which statement best explains why a small language model fits?

    - A. Small language models need less compute and memory, which suits edge devices
    - B. Small language models can only run on GPUs in the cloud
    - C. Small language models cannot run outside the cloud
    - D. Small language models always outperform large ones

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Small language models need less compute and memory, so they can run on edge devices. They are not always more accurate than large models, they are trained on data, and they can run locally. ([AI and ML introduction](../section/ai-and-ml/ai-and-ml-introduction.md#small-vs-large-language-models-slide-edge-inferencing))
    </details>

19. A mobile app wants to generate product descriptions and also create matching product images from text. Which capability of generative AI is being used?

    - A. Regression
    - B. Multimodal generation
    - C. Clustering of customers
    - D. Classification of images

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Generating different types of content, such as text and images, is multimodal generative AI. Regression, classification and clustering are traditional ML tasks. ([GenAI introduction](../section/gen-ai/genai-introduction.md#core-concepts))
    </details>

20. A company compares foundation models for its app. Which of the following are factors to consider when choosing a model on Amazon Bedrock? (Select TWO.)

    - A. Cost and supported languages
    - B. The AWS Region of the deployment only
    - C. The size of the S3 bucket that stores the prompts
    - D. The name of the IAM role used by the app
    - E. Model size and latency

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A, E

    Explanation: Model choice depends on factors such as size, latency, cost, supported languages, modality and accuracy for the task. Console themes, bucket counts and user names are unrelated. ([Amazon Bedrock](../section/gen-ai/amazon-bedrock.md#model-choice-factors))
    </details>

21. An agent keeps track of the current conversation so it can refer back to what the user said earlier in the same session, but forgets it when the session ends. Which type of memory is this?

    - A. Model weights
    - B. Short-term memory
    - C. A vector database index
    - D. Long-term memory

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Short-term memory holds context within a session, while long-term memory keeps information across sessions. A vector index stores embeddings, and model weights are learned parameters. ([Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#core-agentic-concepts-named-in-the-exam-guide))
    </details>

22. A software team wants an AI coding assistant that suggests code, shows the source and licence of suggestions that resemble open-source code, and helps upgrade applications. Which AWS service fits?

    - A. Amazon Q Developer
    - B. Amazon Bedrock playgrounds
    - C. Amazon SageMaker Canvas
    - D. Amazon Q Business

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Amazon Q Developer suggests and explains code and can flag suggestions similar to open-source code with reference and licence information. Bedrock playgrounds are for testing prompts, SageMaker Canvas builds ML models without code, and Amazon Q Business answers questions from enterprise content. ([GenAI introduction](../section/gen-ai/genai-introduction.md#exam-style-points-from-practice-sets))
    </details>

23. A publishing company wants to know the maximum amount of text a foundation model can take in and produce in a single request, so it can decide how long its documents can be. Which model attribute should it check?

    - A. Temperature
    - B. The context window
    - C. Batch size
    - D. Top-k

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: The context window is the maximum number of tokens a model can handle in one request. Temperature and top-k control output variety, and batch size is how many samples are processed together. ([GenAI introduction](../section/gen-ai/genai-introduction.md#exam-style-points-from-practice-sets))
    </details>

24. A startup wants to call foundation models on Amazon Bedrock and pay only for what it uses, with no long-term commitment. Which pricing model fits?

    - A. On-demand
    - B. Spot Instances
    - C. Provisioned Throughput
    - D. Reserved capacity for one year

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: On-demand pricing charges per token used and needs no commitment. Provisioned Throughput reserves capacity, usually with a commitment, and Spot Instances are an EC2 pricing option, not a Bedrock one. ([Amazon Bedrock](../section/gen-ai/amazon-bedrock.md#exam-style-points-from-practice-sets))
    </details>

25. A research library wants an LLM application that pulls out the main points from scanned reports, transcripts and web articles. Which type of application meets this need?

    - A. A translation system
    - B. A summarisation application
    - C. A speech recognition system
    - D. A recommendation engine

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Extracting the main points from long texts is summarisation, a core generative AI task. Recommendations suggest items, translation changes language, and speech recognition converts audio to text. ([GenAI introduction](../section/gen-ai/genai-introduction.md#exam-style-points-from-practice-sets))
    </details>

26. An operations team wants to measure how quickly its deployed generative AI application responds to user requests at runtime. Which metric fits?

    - A. Number of model parameters
    - B. Training time per epoch
    - C. Average response time (latency)
    - D. Customer lifetime value

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Average response time measures how long the application takes to answer at runtime. Training time per epoch and parameter counts describe training or model size, and customer lifetime value is a business metric. ([GenAI introduction](../section/gen-ai/genai-introduction.md#exam-style-points-from-practice-sets))
    </details>

27. A company compares two ways to build a generative AI solution: using a pre-trained foundation model through an API, or training its own model on its proprietary data. Which TWO are typical trade-offs of training or heavily customising its own model? (Select TWO.)

    - A. Lower cost
    - B. Higher cost
    - C. No need for training data
    - D. Higher implementation complexity
    - E. Less implementation effort

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B, D

    Explanation: Training or heavily customising a model usually costs more and is more complex to implement than using a pre-trained model. It also needs suitable training data, so the other options are wrong. ([Amazon Bedrock](../section/gen-ai/amazon-bedrock.md#exam-style-points-from-practice-sets))
    </details>

28. A clothing brand plans to use generative AI to write product descriptions for its online store. Which limitation of generative AI should the brand plan for?

    - A. The output can be biased, inaccurate or inappropriate, so human review is needed
    - B. Generative AI cannot produce text
    - C. Generative AI cannot follow product details given in the prompt
    - D. Generative AI cannot work with large datasets

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Generative AI can produce biased, inaccurate or inappropriate content, so outputs need review. It generates text, is trained on large datasets, and can use product details supplied in the prompt or through retrieval. ([GenAI introduction](../section/gen-ai/genai-introduction.md#capabilities-and-limitations))
    </details>

29. A product manager asks what a foundation model is. Which description is correct?

    - A. A database that stores model files
    - B. A big, general model trained beforehand on wide-ranging data, which teams can adapt to many later tasks
    - C. A theory of how neural networks represent data
    - D. A model trained for one narrow task in one domain only

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: A foundation model is a big general model trained in advance on varied data, and it can be adapted to many tasks. It is not limited to one task, is not a theory, and is not a storage system. ([GenAI introduction](../section/gen-ai/genai-introduction.md#core-concepts))
    </details>

## Domain 3 · Applications of Foundation Models

30. A team wants an automatic metric that uses embeddings to compare the meaning of generated summaries with reference summaries, rather than exact word overlap. Which metric fits?

    - A. ROUGE
    - B. BERTScore
    - C. BLEU
    - D. Accuracy

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: BERTScore uses contextual embeddings to measure semantic similarity between generated and reference text. ROUGE and BLEU rely on word overlap, and accuracy is a classification metric. ([Vector stores and GenAI building blocks](../section/gen-ai/vector-stores-and-genai-building-blocks.md#evaluation-metrics-for-generative-models))
    </details>

31. A company wants to compare several foundation models on Amazon Bedrock before choosing one, using built-in benchmark datasets and automatic scoring, and later a human review team. Which Bedrock feature should it use?

    - A. Guardrails
    - B. Prompt caching
    - C. Knowledge Bases
    - D. Model evaluation

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Bedrock model evaluation runs automatic evaluations with benchmark tasks and metrics, and supports human evaluation with a work team. The other features do not compare models. ([Amazon Bedrock](../section/gen-ai/amazon-bedrock.md#model-evaluation))
    </details>

32. A prompt template for a support assistant contains placeholders such as {{customer_name}} and {{issue}} that are filled in for each request. Why would the team use prompt templates?

    - A. They make prompts reusable and consistent across requests
    - B. They remove the need for a foundation model
    - C. They guarantee that answers are always correct
    - D. They retrain the model for each customer

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Prompt templates let teams reuse the same prompt structure with different values, which keeps prompts consistent. They do not train the model, replace it, or guarantee correctness. ([Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md#prompt-engineering-worked-example-from-the-slides))
    </details>

33. A company needs its assistant to adopt specialised medical terminology and style. It has millions of unlabelled medical documents but very few labelled examples. Which customisation approach fits best?

    - A. Zero-shot prompting only
    - B. Lowering temperature
    - C. Continued pre-training (domain adaptation) on the unlabelled documents
    - D. Raising max tokens

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Continued pre-training on a large unlabelled domain corpus adapts the model to domain language. Zero-shot prompting does not teach new terminology well, and temperature and max tokens do not change what the model knows. ([Amazon Bedrock](../section/gen-ai/amazon-bedrock.md#customisation-fine-tuning-vs-continued-pre-training))
    </details>

34. A team wants the model to write product reviews but never mention competitor brands. Which prompt technique should it use?

    - A. A negative prompt
    - B. Chain-of-thought prompting
    - C. Increasing top-k
    - D. Few-shot prompting

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Negative prompting names the content the output must leave out, here competitor brands. Chain-of-thought encourages reasoning, few-shot gives examples, and top-k controls diversity. ([Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md#prompt-engineering-32))
    </details>

35. A company evaluates its AI agent that handles returns. Which of the following best measure whether the agent meets its goals? (Select TWO.)

    - A. The average time and cost to resolve a return
    - B. The percentage of return requests completed successfully without human help
    - C. The size of the context window
    - D. The number of tokens in the system prompt
    - E. The number of parameters in the model

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A, B

    Explanation: Task completion rate and resolution time or cost show whether the agent achieves its business goal. Parameter counts, context window size and prompt length describe the model or setup, not outcomes. ([Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#evaluating-rag-agents-and-workflows))
    </details>

36. A RAG application gives answers that cite the wrong passages. The team wants to evaluate the retrieval step separately from generation. Which measure checks the retrieval step?

    - A. The temperature used for generation
    - B. The number of output tokens
    - C. The model's training cost
    - D. Whether the retrieved passages contain the information needed to answer the question

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Retrieval is evaluated by checking whether the retrieved passages are relevant and contain the needed information (retrieval relevance). Temperature, output length and training cost do not measure retrieval quality. ([Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#evaluating-rag-agents-and-workflows))
    </details>

37. A developer designs the information sent to a model for each request, choosing which system instructions, retrieved documents, tool outputs and conversation turns to include and how to order them. Which practice is this?

    - A. Hyperparameter tuning
    - B. Model distillation
    - C. Context engineering
    - D. Data labelling

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Context engineering is the practice of selecting and organising everything placed in the model's context. Hyperparameter tuning adjusts training settings, labelling adds targets to data, and distillation trains a smaller model. ([Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#context-engineering))
    </details>

38. A publisher runs a summarisation app on Amazon Bedrock and pays on demand. Which change would most directly lower its monthly bill?

    - A. Adding more examples to every prompt
    - B. Reducing the number of input and output tokens
    - C. Increasing the length of the input documents
    - D. Raising the temperature

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: With on-demand pricing, the bill grows with the tokens sent and received, so shorter prompts and responses cost less. Longer inputs, more examples and higher temperature do not reduce token usage. ([Agentic AI and new AWS services](../section/gen-ai/agentic-ai-and-new-aws-genai-services.md#token-based-pricing))
    </details>

39. After deploying a generative AI application, a team collects thumbs-up and thumbs-down ratings from users and uses them to improve prompts and the model. Which lifecycle stage does this describe?

    - A. Data ingestion for the vector store
    - B. Feedback and continuous improvement
    - C. Tokenisation
    - D. Pre-training

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Collecting user feedback after deployment and using it to improve the application is the feedback and continuous improvement stage. Pre-training builds the base model, ingestion loads documents, and tokenisation splits text into tokens. ([Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md#exam-guide-12-additions))
    </details>

40. A retailer wants an LLM on Amazon Bedrock to label product reviews as positive or negative. Its prompt shows three reviews with their correct labels before the new review to classify. Which prompting technique is this?

    - A. Few-shot prompting
    - B. Chain-of-thought prompting
    - C. Zero-shot prompting
    - D. Negative prompting

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Giving a few labelled examples in the prompt is few-shot prompting. Zero-shot gives no examples, negative prompting says what to avoid, and chain-of-thought asks for step-by-step reasoning. ([Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md#exam-style-points-from-practice-sets))
    </details>

41. A bank wants its LLM to give more consistent answers when the same question is asked repeatedly. Which change to the inference parameters helps most?

    - A. Increase max tokens
    - B. Decrease the temperature
    - C. Increase the temperature
    - D. Increase top-k

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: A lower temperature makes the model favour the most likely tokens, so outputs are more focused and consistent. Higher temperature or top-k increases variety, and max tokens only limits length. ([Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md#exam-style-points-from-practice-sets))
    </details>

42. An online shop wants an LLM to write product descriptions from a clear instruction, with the least operational overhead. It does not want to prepare examples or train the model. Which technique fits?

    - A. Continued pre-training
    - B. Fine-tuning
    - C. Zero-shot prompting
    - D. Few-shot prompting

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Zero-shot prompting needs only a clear instruction, so it has the least overhead. Few-shot needs prepared examples, and fine-tuning and continued pre-training need training data and compute. ([Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md#exam-style-points-from-practice-sets))
    </details>

43. A medical research group wants an LLM to answer questions using the group's own knowledge base, FAQs and policies, so answers are more consistent and grounded. Which technique fits?

    - A. Reducing the context window
    - B. Raising the temperature
    - C. Increasing max tokens
    - D. Retrieval Augmented Generation (RAG)

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: RAG retrieves relevant passages from the knowledge base and adds them to the prompt, which grounds answers in the organisation's content. The other options change generation settings or limits, not the information available. ([Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md#exam-style-points-from-practice-sets))
    </details>

44. A retailer plans to use Agents for Amazon Bedrock to handle thousands of customer support requests each day. Which TWO benefits do Bedrock agents provide? (Select TWO.)

    - A. They train new foundation models from scratch
    - B. They replace the need for any permissions
    - C. They automate repetitive tasks
    - D. They orchestrate multi-step workflows by calling APIs
    - E. They remove all hallucinations

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C, D

    Explanation: Bedrock agents automate repetitive tasks and orchestrate multi-step workflows by calling APIs or Lambda functions. They use existing foundation models, still need permissions, and do not remove hallucinations. ([Amazon Bedrock](../section/gen-ai/amazon-bedrock.md#exam-style-points-from-practice-sets))
    </details>

45. A company wants to fine-tune a text model on Amazon Bedrock with its own data. What format should the labelled training examples have?

    - A. Prompt and completion pairs
    - B. Only images with bounding boxes
    - C. Unlabelled audio files
    - D. A list of model hyperparameters

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Fine-tuning for text generation uses labelled prompt–completion pairs, commonly stored as JSONL. Bounding boxes are for object detection, unlabelled audio is not labelled text data, and hyperparameters are training settings. ([Amazon Bedrock](../section/gen-ai/amazon-bedrock.md#exam-style-points-from-practice-sets))
    </details>

46. A team evaluates a foundation model used for image classification and wants an automatic accuracy measure with low operational overhead. Which approach fits?

    - A. Hire human reviewers to rate every image
    - B. Measure accuracy on a predefined benchmark dataset with labels
    - C. Collect user opinions on social media
    - D. Measure the cost of the resources used

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Automatic evaluation compares the model's predictions with the labels in a benchmark dataset, which is fast and low overhead. Human review costs more effort, social media opinions are not a measure of accuracy, and cost is not an accuracy metric. ([Foundation model applications](../section/gen-ai/foundation-model-applications-and-prompt-engineering.md#exam-style-points-from-practice-sets))
    </details>

47. A support team prepares examples for customising a Bedrock text model so it replies in the company style. Which TWO requirements must the training data meet? (Select TWO.)

    - A. The data is stored as image files
    - B. The dataset is in JSON Lines (JSONL) format
    - C. Each record contains a prompt and a completion
    - D. The data must be unlabelled
    - E. The data must be stored in a CSV text file only

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B, C

    Explanation: Bedrock fine-tuning for text uses labelled prompt–completion records in JSONL format. Images, unlabelled data and CSV-only files do not meet this format. ([Amazon Bedrock](../section/gen-ai/amazon-bedrock.md#fine-tuning-data-formats))
    </details>

## Domain 4 · Guidelines for Responsible AI

48. A team evaluates a credit model separately for each age group and notices that older applicants are rejected far more often than others. Which evaluation technique revealed this?

    - A. Cross-validation
    - B. Subgroup analysis
    - C. Data augmentation
    - D. Hyperparameter tuning

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Subgroup analysis measures performance for different groups to find disparities. Cross-validation estimates generalisation, tuning searches settings, and augmentation expands training data. ([Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#detecting-and-monitoring-bias-trustworthiness-and-truthfulness))
    </details>

49. A company wants to reduce the environmental impact of its AI workloads while still meeting quality requirements. Which choice best supports sustainability?

    - A. Train a new model from scratch for every request
    - B. Choose the smallest model that meets the quality requirements
    - C. Keep unused GPU instances running
    - D. Always choose the largest available model

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: Using the smallest model that meets the requirements reduces compute, energy use and cost. Larger models, unnecessary training and idle hardware increase environmental impact. ([Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#responsible-model-selection-environmental-considerations-and-sustainability))
    </details>

50. A team considers publishing every detail of its model's safety filters, but worries that attackers could use the details to bypass them. Which trade-off is the team facing?

    - A. Batch versus real-time inference
    - B. Cost versus storage
    - C. Safety versus transparency
    - D. Latency versus accuracy only

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Revealing safety details improves transparency but can weaken safety, which is the safety versus transparency trade-off. The other options are unrelated trade-offs. ([Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#safety-vs-transparency-trade-off))
    </details>

51. An AI assistant shows users a short reason for each recommendation and lets them correct mistakes. Which human-centered design goal does this support?

    - A. Helping users understand and trust the system's decisions
    - B. Increasing model size
    - C. Reducing the number of users
    - D. Hiding that AI is used

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Explaining outcomes and allowing feedback helps users understand and trust AI decisions, which is part of human-centered design. Hiding AI use works against transparency, and model size and user counts are unrelated. ([Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#human-centered-design-for-explainable-ai))
    </details>

52. Which TWO tools or reports help a team spot bias or quality problems once a model is live? (Select TWO.)

    - A. Raising the temperature
    - B. Removing the validation dataset
    - C. SageMaker Model Monitor bias drift monitoring
    - D. Turning off logging
    - E. SageMaker Clarify bias reports

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C, E

    Explanation: Model Monitor can track bias drift in deployed models, and Clarify produces bias reports for data and models. Disabling logging, removing validation data and changing temperature do not help detect bias. ([Responsible AI](../section/ai-challenges-and-responsibilities/responsible-ai.md#aws-services-for-responsible-ai))
    </details>

53. An analyst prepares a report for non-technical executives explaining a forecasting model. Which visual shows how changing one feature affects the model's predictions while the other features are held constant?

    - A. A list of training samples
    - B. A confusion matrix
    - C. A partial dependence plot
    - D. The model training code

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: A partial dependence plot shows how a feature's value affects predictions while other features stay constant, and is easy for non-technical readers to follow. A confusion matrix counts classification outcomes, and code or samples do not explain feature effects. ([Responsible AI](../section/ai-challenges-and-responsibilities/responsible-ai.md#exam-style-points-from-practice-sets))
    </details>

54. A team generates images of people in different jobs and finds that the training data mostly shows one ethnicity, so the outputs are biased. Which TWO actions help address this? (Select TWO.)

    - A. Increase the temperature
    - B. Remove the evaluation step
    - C. Add more diverse training images for under-represented groups
    - D. Evaluate outputs separately for different demographic groups
    - E. Use only the original data

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C, D

    Explanation: Balancing and diversifying the training data, for example with augmentation for under-represented groups, and checking results per demographic group help find and reduce bias. Temperature, skipping evaluation and keeping biased data do not help. ([Responsible AI](../section/ai-challenges-and-responsibilities/responsible-ai.md#exam-style-points-from-practice-sets))
    </details>

55. A customer service chatbot built with Amazon Bedrock uses RAG to answer from the company's verified knowledge base. Why does this support responsible AI?

    - A. It guarantees that the model never makes mistakes
    - B. It removes the need for access control
    - C. It makes the model deterministic
    - D. It grounds answers in trusted information and can reduce hallucinations

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Grounding answers in verified sources supports accuracy and truthfulness, which are responsible AI concerns, and can reduce hallucinations. RAG does not make output deterministic, replace access control, or guarantee correctness. ([Responsible AI](../section/ai-challenges-and-responsibilities/responsible-ai.md#exam-style-points-from-practice-sets))
    </details>

56. A diagnostic tool built on a foundation model must be transparent, and its predictions must be explainable to meet regulatory requirements. Which approach fits?

    - A. Collect more unlabelled data
    - B. Use Amazon Inspector to configure compliance
    - C. Encrypt training data with Amazon Macie
    - D. Generate metrics, reports and examples with Amazon SageMaker Clarify

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: SageMaker Clarify provides explainability through feature attributions, reports and examples. Inspector scans for vulnerabilities, Macie finds sensitive data, and more unlabelled data does not explain predictions. ([Amazon SageMaker](../section/sagemaker/aws-sagemaker.md#clarify-explainability))
    </details>

## Domain 5 · Security, Compliance and Governance

57. A company needs to keep a record of the prompts sent to and the answers its Bedrock models produce so it can review content later. Which Bedrock capability should it enable?

    - A. AWS Transform
    - B. Amazon Polly lexicons
    - C. Model invocation logging
    - D. SageMaker Ground Truth

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Bedrock model invocation logging records model inputs, outputs and metadata to CloudWatch Logs or S3. Polly lexicons customise pronunciation, Ground Truth labels data, and AWS Transform modernises applications. ([Amazon Bedrock](../section/gen-ai/amazon-bedrock.md#other-features-and-monitoring))
    </details>

58. A governance team wants to document where each training dataset came from, how it was changed and which licences apply. Which practice is this?

    - A. Prompt engineering
    - B. Hyperparameter tuning
    - C. Tokenisation
    - D. Data lineage tracking

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: Data lineage records the origin, transformations and usage terms of data. Prompt engineering, tuning and tokenisation do not document data origins. ([Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#source-citation-and-documenting-data-origins))
    </details>

59. An application sends AI traffic from its VPC to AWS services. The security team wants this traffic to stay on the AWS network and never go over the public internet. Which AWS capability supports this?

    - A. Amazon Lex
    - B. AWS PrivateLink (VPC endpoints)
    - C. Amazon Rekognition
    - D. PartyRock

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B

    Explanation: AWS PrivateLink, through VPC endpoints, keeps traffic between a VPC and AWS services on the AWS network. The other options are AI services or a playground. ([Security, compliance and governance](../section/aws-security-services/security-compliance-and-governance.md#security-service-details))
    </details>

60. A security team wants to scan its Amazon EC2 instances, container images and Lambda functions for known software vulnerabilities. Which AWS service fits this need?

    - A. Amazon Inspector
    - B. Amazon Macie
    - C. AWS Config
    - D. AWS CloudTrail

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: Amazon Inspector automatically scans workloads for software vulnerabilities. Macie finds sensitive data in S3, Config tracks configurations, and CloudTrail records API calls. ([Security, compliance and governance](../section/aws-security-services/security-compliance-and-governance.md#security-service-details))
    </details>

61. A company runs AI agents in production. Which of the following Amazon Bedrock AgentCore capabilities help secure the agents? (Select TWO.)

    - A. Increasing the model temperature
    - B. AgentCore Identity, which manages agent identities and credentials
    - C. Disabling all authentication
    - D. Publishing agent credentials in prompts
    - E. AgentCore Policy, which enforces rules about which tools and actions an agent may use

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: B, E

    Explanation: AgentCore Identity manages identities and credentials for agents, and AgentCore Policy enforces fine-grained rules on agent actions. Temperature, disabled authentication and exposed credentials do not secure agents. ([Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#securing-agents-agentcore-identity-and-policy-in-agentcore))
    </details>

62. A Bedrock knowledge base uses documents in an S3 bucket that are encrypted with a customer managed AWS KMS key. Ingestion fails with an access error. What should the team check?

    - A. That the S3 bucket is publicly readable
    - B. That the documents contain no sensitive information
    - C. That the IAM role used by Bedrock is allowed to decrypt with the KMS key
    - D. That the prompt asks the model to decrypt the data

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C

    Explanation: Reading SSE-KMS encrypted objects requires permission to use the KMS key, so the role Bedrock uses needs decrypt permission. Making the bucket public is a security risk and does not fix key permissions, prompts cannot grant permissions, and sensitivity is unrelated to the error. ([Security, compliance and governance](../section/aws-security-services/security-compliance-and-governance.md#exam-style-points-from-practice-sets))
    </details>

63. A software vendor wants an email whenever AWS publishes a new compliance report or a new version of an agreement. Which AWS service provides this?

    - A. Amazon CloudWatch alarms
    - B. AWS Data Exchange
    - C. Amazon Simple Email Service
    - D. AWS Artifact notifications

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: D

    Explanation: AWS Artifact lets you subscribe to notifications for new reports and agreements or new versions of them. SES sends email but does not track reports, Data Exchange shares third-party data, and CloudWatch alarms monitor metrics. ([Security, compliance and governance](../section/aws-security-services/security-compliance-and-governance.md#exam-style-points-from-practice-sets))
    </details>

64. A company hosts an AI application in a private VPC with no internet access and needs it to call Amazon Bedrock without traffic going over the public internet. Which option fits?

    - A. AWS PrivateLink with a VPC endpoint
    - B. An internet gateway
    - C. AWS Site-to-Site VPN
    - D. A NAT gateway

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: A

    Explanation: AWS PrivateLink, through interface VPC endpoints, connects a VPC privately to AWS services. Internet and NAT gateways send traffic to the internet, and Site-to-Site VPN connects on-premises networks to AWS. ([Security, compliance and governance](../section/aws-security-services/security-compliance-and-governance.md#exam-style-points-from-practice-sets))
    </details>

65. Using the AWS framework that ranks generative AI solutions by how much of the solution the organisation owns, which TWO statements about security responsibility are correct? (Select TWO.)

    - A. Responsibility decreases as the organisation builds more of the solution
    - B. Scope depends only on the cloud Region
    - C. Using a public consumer generative AI app gives the organisation the least ownership
    - D. Training a model from scratch gives the organisation the most ownership
    - E. Fine-tuning a model gives less ownership than using a public consumer app

    <details markdown=1><summary markdown="span">Answer</summary>

    Correct answer: C, D

    Explanation: Responsibility grows with ownership: Scope 1 (consumer app) has the least, and Scope 5 (self-trained model) has the most. Fine-tuning (Scope 4) gives more ownership than a consumer app, and Region does not define the scope. ([Responsible AI and governance guide topics](../section/ai-challenges-and-responsibilities/responsible-ai-and-governance-guide-topics.md#generative-ai-security-scoping-matrix))
    </details>

---

Back to the [practice test list](tests.md) · [README](../README.md)

# 06 · Responsible AI (Domain 4, 14%)

Task statements: 4.1 developing responsible AI systems and 4.2 transparent and explainable models. Sources: PDF 1 (bias types), PDF 2 (SageMaker Clarify, Model Cards, Ground Truth). The PDFs do not have a dedicated responsible AI module, so parts marked *General AWS knowledge* fill gaps.

## Dimensions of responsible AI (*General AWS knowledge*)

| Dimension | Meaning |
|---|---|
| Fairness | Avoiding unjust outcomes for groups |
| Explainability | Understanding how and why a model makes predictions |
| Transparency | Sharing information about data, models and limitations |
| Robustness | Performing reliably under varying conditions |
| Privacy and security | Protecting data used by AI systems |
| Governance | Policies and processes for responsible use |
| Safety | Preventing harmful outputs |
| Controllability | Ability to monitor and steer system behaviour |
| Veracity and robustness | Outputs are truthful and consistent |

## Bias and fairness

Bias types and examples are in [01 · AI/ML fundamentals](01-ai-ml-fundamentals.md#bias-types-fairness).

- Use diverse, representative datasets.
- Detect bias before training (data) and after training (model) with **SageMaker Clarify**.
- Monitor bias drift in production with **SageMaker Model Monitor**.
- Include humans in review with **SageMaker Ground Truth** or **Amazon A2I**.

## Transparency and explainability

| Tool | Contribution |
|---|---|
| SageMaker Clarify | Feature attributions with SHAP values; global and local explanations |
| SageMaker Model Cards | Intended use, risk rating, training data, evaluation results, limitations |
| Amazon Bedrock model cards (*general AWS knowledge*) | Information about foundation models in Bedrock |
| AWS AI Service Cards (*general AWS knowledge*) | Intended use cases, limitations and responsible AI design for AWS AI services |

**Interpretability vs explainability:** interpretable models (linear regression, decision trees) can be understood directly; complex models (deep neural networks) need post-hoc explanations such as feature attributions.

**Trade-off:** more complex models often perform better but are harder to explain. Choose based on the need for accuracy vs explanation, especially in regulated domains.

## Human-centred design

- Keep humans in the loop for high-stakes or low-confidence decisions (A2I).
- Collect user feedback and monitor outcomes across groups.

Next: [07 · Security, compliance and governance](07-security-compliance-governance.md)

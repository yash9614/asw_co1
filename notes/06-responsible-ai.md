# 06 · Responsible AI (Domain 4, 14%)

## Core Dimensions

| Dimension | Meaning | AWS Tools / Approaches |
|-----------|---------|------------------------|
| Fairness | Avoid unfair outcomes across groups | SageMaker Clarify (bias detection), data curation |
| Explainability | Understand why a model made a prediction | Clarify (SHAP, partial dependence), Model Cards |
| Privacy & Security | Protect data and model access | KMS, IAM, PrivateLink, Guardrails sensitive info filters |
| Robustness | Perform reliably under real-world conditions | Model Monitor (drift), evaluation |
| Transparency | Clear documentation of intended use and limitations | Model Cards, AI Service Cards |
| Governance | Policies, audits, and accountability | Config, CloudTrail, Model Dashboard |

## AI Service Cards vs Model Cards

| | AI Service Cards | Model Cards |
|--|------------------|-------------|
| Scope | Managed AI services (Rekognition, Comprehend, etc.) | Specific models (including custom or foundation models) |
| Content | High-level intended use, limitations, fairness considerations | Detailed training data, metrics, risk ratings, intended use |
| Use | Quick reference for service suitability | Audit and compliance for a particular model |

## Key Tools

- **SageMaker Clarify**: Bias detection (pre-training, post-training) and explainability (SHAP values, partial dependence plots).
- **SageMaker Model Monitor**: Detect data drift, model quality drift, bias drift, and feature attribution drift in production.
- **Bedrock Guardrails**: Content filters, denied topics, word filters, sensitive information filters, contextual grounding, Automated Reasoning checks.
- **Amazon A2I / Ground Truth**: Human review for low-confidence or high-stakes predictions.

## Exam Tips

- Bias (fairness) ≠ statistical bias (underfitting).
- Clarify for bias + explainability; Model Monitor for ongoing drift.
- Guardrails for real-time safety on generative outputs.
- AI Service Cards are lighter than Model Cards.

See `comparisons.md` for Guardrails feature table.

# AWS Certified AI Practitioner (AIF-C01) — Study Guide

Focused exam guide, domain weights, AWS service lookup, and practice checklist for **AWS Certified AI Practitioner (`AIF-C01`)**.

> Want to benchmark your readiness? Try **[20 free AIF-C01 practice questions on PassIT](https://passitstudy.com/en/certifications/aws_aif_c01/)** (no sign-up, instant explanations and domain score breakdown). Also available in [Spanish](https://passitstudy.com/certifications/aws_aif_c01/) and [Portuguese](https://passitstudy.com/pt-br/certifications/aws_aif_c01/).

## Exam Snapshot

| Field | Details |
| :--- | :--- |
| Exam | AWS Certified AI Practitioner (`AIF-C01`) |
| Questions | 65 (50 scored + 15 unscored) |
| Time limit | 90 minutes |
| Passing score | 700 / 1000 (~70%) |
| Official exam guide | [AWS AIF-C01 Exam Guide](https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/) |

## Domain Weights

Over half the exam focuses on generative AI fundamentals and applying foundation models in real architectures.

| Domain | Weight | Core Topics |
| :--- | :---: | :--- |
| Applications of Foundation Models | 28% | Model selection, prompt engineering, RAG, fine-tuning vs continued pre-training, Bedrock Knowledge Bases & Agents |
| Fundamentals of Generative AI | 24% | Tokens, embeddings, transformers, diffusion models, latency/cost trade-offs, inference parameters |
| Fundamentals of AI and ML | 20% | Supervised/unsupervised/reinforcement learning, overfitting, precision/recall/F1, SageMaker lifecycle |
| Guidelines for Responsible AI | 14% | Fairness, bias mitigation, explainability (SageMaker Clarify), Bedrock Guardrails, hallucinations |
| Security, Compliance, and Governance for AI Solutions | 14% | IAM least privilege, KMS encryption, VPC endpoints (PrivateLink), CloudTrail, AWS Artifact, prompt injection defense |

See [CHEATSHEET.md](./CHEATSHEET.md) for the full AWS AI service decision matrix, evaluation metrics, and inference parameters.

## Choosing the Right Customization Strategy

This comparison appears repeatedly across scenario questions:

| Approach | Best When | Cost & Effort | Needs Labeled Training Data? |
| :--- | :--- | :---: | :---: |
| **Prompt engineering** (few-shot, CoT, system prompts) | Output format or reasoning can be guided with examples | Lowest | No |
| **RAG** (Amazon Bedrock Knowledge Bases + vector store) | Model needs fresh, private, verifiable company facts | Low–Medium | No (needs documents) |
| **Instruction fine-tuning** | Model must learn a specific style, tone, or narrow task | Medium–High | Yes (labeled prompt/completion pairs) |
| **Continued pre-training** | Model needs deep domain vocabulary (medical, legal, code) | High | Unlabeled domain corpus |

## Quick Self-Check Questions

### 1. Cost-Effective Experimentation with Foundation Models
A team wants to experiment with multiple foundation models from different providers (Anthropic, Meta, Amazon) using serverless APIs without provisioning GPU instances. Which AWS service fits best?

- A) Amazon SageMaker JumpStart dedicated endpoints
- B) Amazon Bedrock with on-demand pricing
- C) Amazon EC2 P5 instances
- D) Amazon Bedrock Provisioned Throughput

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B — Amazon Bedrock with on-demand pricing.**

Amazon Bedrock provides serverless API access to multiple foundation model families with pay-per-token on-demand billing, avoiding idle GPU costs during early experimentation. Provisioned Throughput is meant for predictable high-volume workloads with reserved capacity.

</details>

### 2. Reducing Hallucinations on Internal Policy Documents
An HR chatbot built on an LLM keeps inventing outdated vacation rules. The company updates its HR handbook every quarter and wants answers grounded in the latest PDFs with minimal retraining cost. What should they implement?

- A) Continued pre-training on all past HR emails
- B) Retrieval-Augmented Generation (RAG) using Amazon Bedrock Knowledge Bases
- C) Increasing model temperature to 0.9
- D) Training a new transformer from scratch on SageMaker

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B — RAG using Amazon Bedrock Knowledge Bases.**

RAG retrieves relevant passages from the updated vector index at query time and injects them into the prompt context. Whenever the HR PDF changes, re-syncing the knowledge base updates the chatbot's answers without retraining model weights.

</details>

### 3. Detecting Bias and Explaining Predictions
A financial company deploys a credit-risk tabular ML model on Amazon SageMaker and needs to check for pre-training demographic bias and generate feature attribution reports (SHAP values) for auditors. Which capability should they use?

- A) Amazon Comprehend
- B) Amazon SageMaker Clarify
- C) Amazon Rekognition
- D) Amazon Bedrock Agents

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B — Amazon SageMaker Clarify.**

SageMaker Clarify measures pre-training and post-training bias metrics and computes SHAP-based feature importance to explain how model predictions were made.

</details>

## Suggested 10-Day Study Plan

- **Days 1–2**: AI/ML fundamentals, supervised vs unsupervised vs RL, evaluation metrics (accuracy, precision, recall, F1, RMSE, AUC-ROC).
- **Days 3–4**: Generative AI mechanics (tokens, embeddings, attention, diffusion), temperature / top-p / top-k, prompt techniques.
- **Days 5–6**: Amazon Bedrock (Knowledge Bases, Agents, Guardrails, Model Evaluation), RAG vs fine-tuning, AWS managed AI services.
- **Days 7–8**: Responsible AI, SageMaker Clarify, Model Cards, Security/IAM/KMS/PrivateLink/CloudTrail/Macie.
- **Days 9–10**: Timed 65-question mock exams and drilling weak domains.

## Practice More

- Explained sample questions (no sign-up): **[Read AIF-C01 practice questions](https://passitstudy.com/en/certifications/aws_aif_c01/practice/)** ([ES](https://passitstudy.com/certifications/aws_aif_c01/practice/) | [PT-BR](https://passitstudy.com/pt-br/certifications/aws_aif_c01/practice/))
- Free 20-question timed mock exam: **[Start free AIF-C01 practice exam](https://passitstudy.com/en/demo/aws_aif_c01/#demo)**
- Full AIF-C01 blueprint and study pack (1,451 explained questions, flashcards, cheatsheet, and guide in EN/ES/PT, €2.99 one-time for this certification): **[PassIT AIF-C01 page](https://passitstudy.com/en/certifications/aws_aif_c01/)**

## Related Free Study Guides

[IAPP AIGP](https://github.com/jsaproject/iapp-aigp-study-guide) · [Microsoft AI-103](https://github.com/jsaproject/azure-ai-103-study-guide) · [AWS AIP-C01](https://github.com/jsaproject/aws-aip-c01-study-guide) · [Anthropic Claude Architect (CCAR-F)](https://github.com/jsaproject/anthropic-claude-architect-study-guide) · [Google Cloud Generative AI Leader](https://github.com/jsaproject/gcp-generative-ai-leader-study-guide) · [NVIDIA NCA-GENL](https://github.com/jsaproject/nvidia-nca-genl-study-guide) · [Zabbix 7.0 ZCP](https://github.com/jsaproject/zabbix-7-zcp-study-guide)

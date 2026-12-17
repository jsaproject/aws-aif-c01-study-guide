# AWS AIF-C01 — Technical Cheatsheet

High-frequency service mappings, metrics, and security controls for **AWS Certified AI Practitioner (`AIF-C01`)**.

## 1. AWS Managed AI Services Quick Map

| Use Case | AWS Service |
| :--- | :--- |
| Serverless foundation models (LLMs, image, embeddings) | **Amazon Bedrock** |
| Full ML lifecycle (notebooks, training, hosting, MLOps) | **Amazon SageMaker** |
| Pre-trained open/proprietary models hosted on your endpoints | **Amazon SageMaker JumpStart** |
| Enterprise assistant over internal company data | **Amazon Q Business** |
| Coding and AWS architecture assistant | **Amazon Q Developer** |
| Extract text, tables, and forms from scanned PDFs/images | **Amazon Textract** |
| Sentiment, entities, key phrases, PII detection in text | **Amazon Comprehend** |
| Speech to text (audio/video transcription) | **Amazon Transcribe** |
| Text to lifelike speech | **Amazon Polly** |
| Real-time / batch language translation | **Amazon Translate** |
| Image and video object/face/moderation detection | **Amazon Rekognition** |
| Conversational chatbots (voice/text NLU) | **Amazon Lex** |
| Enterprise semantic search over documents | **Amazon Kendra** |
| Recommendations / personalization | **Amazon Personalize** |
| Fraud detection using ML | **Amazon Fraud Detector** |
| Discover sensitive PII in Amazon S3 buckets | **Amazon Macie** |

## 2. Inference Parameters

- **Temperature**: Higher = more random/creative; `0` or low = deterministic, factual answers.
- **Top-p (nucleus sampling)**: Samples from the smallest set of tokens whose cumulative probability reaches `p` (e.g., `0.9`).
- **Top-k**: Restricts sampling to the `k` highest-probability next tokens.
- **Max tokens / Stop sequences**: Control output length and cost.

## 3. Evaluation Metrics

### Traditional ML
- **Precision**: Out of predicted positives, how many were truly positive (minimize false positives, e.g., spam filter).
- **Recall**: Out of actual positives, how many were caught (minimize false negatives, e.g., cancer or fraud detection).
- **F1 score**: Harmonic mean of precision and recall (useful on imbalanced datasets).
- **RMSE / MAE / R²**: Regression metrics for continuous numerical predictions.

### Generative AI
- **ROUGE**: Overlap-based metric for summarization (recall-focused).
- **BLEU**: Precision-focused n-gram overlap metric for machine translation.
- **BERTScore**: Semantic similarity using contextual embeddings.
- **Perplexity**: Measures how uncertain a language model is when predicting text (lower = better).
- **Human evaluation / LLM-as-a-judge**: Best for nuance, tone, and helpfulness (supported in Amazon Bedrock Model Evaluation).

## 4. Amazon Bedrock Key Features

- **Knowledge Bases**: Managed RAG pipeline (chunking -> embeddings -> vector DB like OpenSearch Serverless, Aurora pgvector, Pinecone, Redis -> citation-backed responses).
- **Agents**: Break user goals into multi-step tasks and invoke AWS Lambda action groups or query Knowledge Bases.
- **Guardrails**: Filter hate/insults/violence, deny custom topics, redact PII, and check contextual grounding to reduce hallucinations.
- **On-Demand vs Provisioned Throughput vs Batch Inference**:
  - *On-Demand*: Pay per token, variable traffic, experimentation.
  - *Provisioned Throughput*: Reserved model units, guaranteed latency, required for custom fine-tuned models.
  - *Batch Inference*: Asynchronous large datasets at lower cost (~50% cheaper than on-demand).

## 5. Security, Governance & Compliance

- **Data privacy on Bedrock**: Prompts and outputs are NOT used to train base models and are not shared with model providers.
- **Network isolation**: Use **AWS PrivateLink** (VPC interface endpoints) so inference traffic never traverses the public internet.
- **Encryption**: TLS in transit, **AWS KMS** (AWS-managed or customer-managed keys) at rest.
- **Auditing & compliance**: **AWS CloudTrail** (API audit logs), **Amazon CloudWatch** (model invocation logs/metrics), **AWS Audit Manager** & **AWS Artifact** (compliance reports), **SageMaker Model Cards** (model documentation), **Amazon A2I** (human-in-the-loop review).

---

Practice these concepts with **[20 free AIF-C01 questions on PassIT](https://passitstudy.com/en/demo/?cert=aws_aif_c01&tab=exam#demo)**.

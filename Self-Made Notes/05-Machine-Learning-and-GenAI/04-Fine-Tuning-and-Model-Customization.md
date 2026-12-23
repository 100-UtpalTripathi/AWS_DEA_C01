# Fine-Tuning and Model Customization

## Fine-Tuning

- **Adapts an existing large language model to your specific use case** by doing **additional training** using your own data - potentially a lot of it.
- Benefits:
  - **Eliminates the need to build up a big conversation/context** to get the results you want each time - reduces reliance on heavy "prompt engineering."
  - **Saves on tokens** in the long run (less context needed per request).
  - A fine-tuned model is used **just like any other model** afterward.
  - You can **fine-tune a fine-tuned model**, making it progressively "smarter" for your use case over time.
- Applications:
  - A chatbot with a specific **personality, style, or objective** (customer support, ad copywriting).
  - Training with data **more recent** than the LLM's original training cutoff.
  - Training with **proprietary data** (past emails, customer support transcripts).
  - **Specific applications**: classification, truth evaluation, and similar narrow tasks.

## Fine-Tuning in Bedrock: "Custom Models"

- **Titan, Cohere, and Meta** models may currently be fine-tuned in Bedrock.
- **Text models**: provide **labeled training pairs** of prompts and completions (can be Q&A format). Upload training data to **S3**.

```json
{"prompt": "What is the meaning of life?", "completion": "The meaning of life is 42."}
{"prompt": "Who was the best Dr. Who?", "completion": "Matt Smith in Series 5 was the best."}
```

- **Image models**: provide pairs of **image S3 paths to image descriptions (prompts)** - used for text-to-image or image-to-embedding models.
- Use a **VPC + PrivateLink** for sensitive training data.
- **This can get expensive** - fine-tuning jobs consume meaningfully more compute than inference alone.
- The resulting **custom model** is then usable like any other Bedrock model.

## "Continued Pre-Training"

- **Like fine-tuning, but with unlabeled data** - just feed the model text to familiarize it with, no prompt/completion pairs required.
- Example input: your own business documents, or any other raw text corpus.

```json
{"input": "Spring has sprung."}
{"input": "The grass has riz."}
```

- Conceptually: you're **baking extra knowledge directly into the model itself**, so you **don't need to include it in every prompt** at inference time.

> **Exam tip:** "I have labeled prompt/completion pairs and want the model to learn a specific behavior/style" -> **Fine-tuning**. "I just have a pile of raw, unlabeled documents I want the model to be familiar with" -> **Continued Pre-Training**. The data shape (labeled pairs vs. raw text) is the tell.

## Low-Rank Adaptation (LoRA)

- Instead of updating the **entire** model, LoRA adds small **"low-rank matrices"** onto the attention weights (usually) and trains **only those**.
- "Low-rank" describes the mathematical complexity of the added matrices - the exam doesn't require deep linear-algebra understanding of this, just the mechanism and tradeoffs.
- At **inference time**, the fine-tuned low-rank weights are **added into the base model** - the **base model itself remains unchanged**.
- **Very efficient** for storage, training, and inference compared to full fine-tuning, since you're only training/storing a small set of additional weights.
- **Different from an "adapter layer"** stacked on top of a model - LoRA weights are merged *into* existing attention weights, not appended as a separate layer.

```
Pre-trained weights (frozen, unchanged) --+
                                            +--> combined --> Output
Fine-tuned low-rank matrices (trained) ----+
```

> **Exam tip:** "fine-tune efficiently, without the storage/compute cost of updating the whole model, and the base model should remain reusable for other purposes" -> **LoRA**. This is the efficiency-focused customization technique, as opposed to full fine-tuning (which updates the entire model and is more expensive).

## Exam Tips / Gotchas

- Fine-tuning **saves tokens long-term** (less need for verbose prompts) but **costs money upfront** (training compute) - it's a tradeoff between per-request efficiency and setup cost, worth weighing against RAG (see the next note) for the same customization goal.
- **Continued Pre-Training = unlabeled data, broad familiarization. Fine-tuning = labeled pairs, specific behavior.** Don't confuse the two data shapes.
- **LoRA is efficiency-focused fine-tuning** - smaller footprint, base model untouched, fine-tuned weights merged at inference. It's not a different *kind* of customization so much as a cheaper *way* to do fine-tuning.
- Sensitive training data in Bedrock custom-model jobs should go through **VPC + PrivateLink**, same pattern used elsewhere in this vault for keeping sensitive training/inference traffic off the public internet.

## Related

- [Foundation Models and Amazon Bedrock](03-Foundation-Models-and-Amazon-Bedrock.md)
- [Retrieval Augmented Generation](05-Retrieval-Augmented-Generation.md) - the alternative/complementary way to add new knowledge to an LLM
- [Amazon VPC - Connectivity and Endpoints](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/Amazon-VPC-Networking/Amazon-VPC-Connectivity-and-Endpoints.md)
- [Machine Learning Comparisons & Tradeoffs](Machine-Learning-Comparisons-Tradeoffs.md)

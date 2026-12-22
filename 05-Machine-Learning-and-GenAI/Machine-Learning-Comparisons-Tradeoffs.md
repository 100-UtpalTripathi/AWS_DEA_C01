# Machine Learning & GenAI: Comparisons & Tradeoffs

## Fine-Tuning vs. RAG vs. Continued Pre-Training vs. Prompt Engineering

The single most commonly tested GenAI decision: **how do I get an LLM to know/do something it doesn't already?** Four fundamentally different answers, each with a different cost/speed/control tradeoff.

| Criteria | Prompt Engineering | RAG | Fine-Tuning | Continued Pre-Training |
|---|---|---|---|---|
| What changes | Nothing - just the prompt | Nothing - external data retrieved per-query | **Model weights** (fully, or via LoRA) | **Model weights**, with unlabeled data |
| Data needed | None (just better prompts) | A searchable corpus (often a vector store) | **Labeled** prompt/completion pairs | **Unlabeled** raw text |
| Update latency | Instant | **Instant** - just update the database | Requires a **new training job** | Requires a **new training job** |
| Cost profile | Cheapest, but costs **tokens per request** (verbose prompts) | Low setup cost, ongoing vector-store cost | **Expensive upfront** (training compute), cheaper per-request after | **Expensive upfront**, similar to fine-tuning |
| Best for | Quick experiments, one-off tasks | Frequently-changing or large external knowledge; "AI search" | A specific behavior, style, or narrow task the model should **internalize** | Broad familiarization with a domain/corpus (without labeled examples) |
| Risk | Prompt sensitivity, context-window limits | Hallucination if retrieval is poor; non-deterministic | Can overfit; base model behavior may drift | Can overfit; doesn't teach a specific task/behavior the way fine-tuning does |

> **Exam tip:** *"knowledge changes often, or is very large - just keep it in a database"* -> **RAG**. *"the model needs to reliably behave/respond in a specific way, and we have labeled examples"* -> **Fine-tuning**. *"we just want it familiar with our domain's vocabulary/documents, no labeled pairs"* -> **Continued Pre-Training**. *"it's a one-off, we just need better instructions"* -> **Prompt Engineering**, cheapest and fastest but doesn't scale well. RAG and fine-tuning are **not mutually exclusive** - a fine-tuned model can still use RAG for fast-changing facts.

See also: [Fine-Tuning and Model Customization](04-Fine-Tuning-and-Model-Customization.md), [Retrieval Augmented Generation](05-Retrieval-Augmented-Generation.md).

## Labeling Training Data: Ground Truth vs. Ground Truth Plus vs. Mechanical Turk vs. Rekognition/Comprehend

All generate labels for training data, but at different levels of managed-ness and for different data types.

| Criteria | SageMaker Ground Truth | Ground Truth Plus | Mechanical Turk (standalone) | Rekognition / Comprehend |
|---|---|---|---|---|
| Who does the labeling | Humans (your choice of workforce) + active-learning model | **AWS's own team** manages workflow and workforce | Crowdsourced humans, pay-per-task | **No humans** - pre-trained ML does it automatically |
| Setup effort | Moderate - you configure the job | **Low** - fill an intake form, AWS handles the rest | Low, but you design the task yourself | **Lowest** - just call the API |
| Cost control | Active learning cuts cost up to 70% | Priced via a sales conversation | You set the per-item reward | Pay-per-API-call, no labeling job at all |
| Best for | Custom labeling needs, in-house control, cost-sensitive at scale | "I don't want to manage a labeling pipeline at all" | Simple, large-scale one-off tasks | Image classification / text classification that an **existing pre-trained model already handles** |
| Status | **Closed to new customers** | Still available | Still available, often **used as the workforce behind Ground Truth** | Current, actively developed |

> **Exam tip:** before reaching for any human-labeling workflow, ask *"does Rekognition or Comprehend already do this label type out of the box?"* - if yes, that's cheaper and faster than standing up Ground Truth or Mechanical Turk. Among the human-labeling options: *"want zero pipeline management"* -> **Ground Truth Plus**. *"want control and cost-efficiency at scale"* -> **Ground Truth** (with Mechanical Turk, an internal team, or a vendor as the workforce).

See also: [SageMaker Data Labeling and Preparation](02-SageMaker-Data-Labeling-and-Preparation.md).

## SageMaker Canvas vs. Data Wrangler vs. Studio Notebooks

A same-family cluster across the no-code/low-code/full-code spectrum for ML work.

| Criteria | SageMaker Canvas | SageMaker Data Wrangler | SageMaker Studio (notebooks) |
|---|---|---|---|
| Code required | **None** | Minimal - visual, with optional custom pandas/PySpark | **Full code** |
| Audience | Business analysts | Data engineers/scientists preparing data | Data scientists/ML engineers |
| Primary job | **Build and run a model** end-to-end, no code | **Prepare/transform data** for ML | Everything - full control over the ML lifecycle |
| Output | Predictions, shareable with Studio | A reusable data-prep pipeline (export to Processing/Pipelines) | Whatever you build |

> **Exam tip:** *"business analyst, predict a column, no code"* -> **Canvas**. *"300+ transformations, visual, feeds a training pipeline"* -> **Data Wrangler**. *"full programmatic control over the entire ML workflow"* -> **Studio notebooks**. They're complementary, not competing - a Data Wrangler flow commonly feeds a Studio-based training job, and a Canvas model can be handed off to Studio for further engineering.

See also: [SageMaker Data Labeling and Preparation](02-SageMaker-Data-Labeling-and-Preparation.md).

## Choosing a Vector Store: OpenSearch vs. Aurora (pgvector) vs. Purpose-Built vs. MemoryDB

The "where do I actually store my embeddings" decision.

| Criteria | Amazon OpenSearch | Amazon Aurora (pgvector) | Purpose-built (Pinecone, Weaviate, etc.) | Amazon MemoryDB |
|---|---|---|---|---|
| Data model | Search index - documents + vectors | Relational tables + a `vector` column | Vectors-first, minimal relational features | In-memory key-value, now with vector support |
| Best for | **Vector-search-first** workloads at scale, especially with hybrid (keyword + vector) search | Mostly **structured/relational** data with a vector-search component, needing complex SQL filtering alongside | Teams wanting a dedicated, managed vector-search product outside the AWS-native stack | **Low-latency** vector lookups, when you're already using MemoryDB for caching |
| Complex filtering | Supported via metadata fields | **Native SQL** - the strongest filtering story | Varies by product | Limited |
| Default for Bedrock Knowledge Bases (dev) | **Yes** - serverless OpenSearch is the default | Supported, not default | Supported, not default | Supported, not default |

> **Exam tip:** *"primarily a search/RAG workload, need hybrid search, exam's default assumption for Bedrock Knowledge Bases"* -> **OpenSearch**. *"mostly structured data, vector search is secondary, need to join/filter with SQL"* -> **Aurora + pgvector**. *"need the lowest possible latency and already run MemoryDB"* -> **MemoryDB**. *"want a dedicated, non-AWS-native vector product"* -> **Pinecone/Weaviate/etc.**, which Bedrock Knowledge Bases also supports directly.

See also: [Vector Stores and Search Optimization](06-Vector-Stores-and-Search-Optimization.md), [Amazon Aurora](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Aurora.md), [Amazon OpenSearch Service](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-OpenSearch-Service/Amazon-OpenSearch-Service.md).

## Chunking Strategies: Fixed vs. Hierarchical vs. Semantic

| Criteria | Fixed Size (Standard) | Hierarchical | Semantic |
|---|---|---|---|
| Basis for splitting | Token count + overlap % | Nested parent/child token counts | **Meaning**, via a foundation model |
| Cost | Free (no extra model call) | Free (no extra model call) | **Costs money** - charged for the underlying FM call |
| Retrieval precision | Lowest | **Balanced** - precise child hits, parent context on demand | **Highest** - chunks align with actual semantic boundaries |
| Complexity to configure | Simplest | Moderate | Most complex (buffer size, breakpoint threshold) |
| Default in Bedrock | **Yes** (300 tokens/chunk, sentence-boundary-aware) | No | No |

> **Exam tip:** *"cheapest, simplest, good enough for most documents"* -> **Fixed Size**. *"need precise retrieval hits but don't want to lose surrounding context"* -> **Hierarchical**. *"chunk boundaries must follow actual topic/meaning shifts, cost is secondary"* -> **Semantic**. Semantic chunking is the only one of the three that **directly incurs foundation-model cost** during ingestion.

See also: [Retrieval Augmented Generation - Chunking](05-Retrieval-Augmented-Generation.md#chunking).

## ANN Search: HNSW vs. IVF

| Criteria | HNSW | IVF |
|---|---|---|
| Speed/quality | **Fast, high-quality** | Can trade recall for speed/memory |
| Memory usage | **High** (graph-based) | Lower, better for **very large datasets** |
| Best for | Moderate-scale datasets where RAM is available | Truly massive datasets where HNSW's memory footprint is impractical |

> **Exam tip:** default to **HNSW** unless a scenario specifically calls out **dataset scale** as the binding constraint - that's the signal pointing to **IVF** instead.

See also: [Vector Stores and Search Optimization - OpenSearch Vector Engines](06-Vector-Stores-and-Search-Optimization.md#opensearch-vector-engines).

## Amazon Quick vs. Amazon Kendra vs. Bedrock Knowledge Bases

See the full table in [Amazon Quick and Kendra - Where Do I Build Search/RAG?](07-Amazon-Quick-and-Kendra.md#amazon-quick-vs-amazon-kendra-vs-bedrock-knowledge-bases---where-do-i-build-searchrag).

> **Short version:** turnkey, multi-source employee assistant -> **Amazon Quick**. Legacy document search (existing deployments only) -> **Kendra**. Custom-built RAG application needing full pipeline control -> **Bedrock Knowledge Bases**.

## Services Closed to New Customers - A Recurring Pattern

Several services in this deck share the same lifecycle status, worth recognizing as a **pattern** rather than memorizing independently:

| Service | Status |
|---|---|
| **SageMaker Ground Truth** | No longer open to new customers; existing customers continue |
| **Amazon Kendra** | No longer open to new customers; existing customers continue |
| **AWS CloudTrail Lake** | No longer open to new customers starting May 31, 2026; existing customers continue |

> **Exam tip:** AWS's consistent pattern for a service being phased out (without a hard shutdown) is "**closed to new customers, existing customers unaffected, no major new features**" - not "deleted" or "immediately unusable." All three remain in their respective official exam guides. When a scenario describes a **brand-new** deployment, steer away from these; when it describes an **existing** one, they're still valid.

See also: [SageMaker Data Labeling and Preparation](02-SageMaker-Data-Labeling-and-Preparation.md), [Amazon Quick and Kendra](07-Amazon-Quick-and-Kendra.md), [AWS CloudTrail](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-CloudTrail.md).

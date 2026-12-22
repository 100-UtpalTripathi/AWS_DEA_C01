# Retrieval Augmented Generation (RAG)

## What Is RAG?

- **Like an open-book exam for LLMs.** Instead of relying purely on what the LLM already knows, you **query an external database** for relevant information, then **work those answers into the prompt** before sending it to the LLM.
- Alternative framing: use **tools/functions** to incorporate the search into the LLM's reasoning in a more structured way (agentic RAG - see below).

```
"What did the President say yesterday?"
        |
        v
  (vector?) Database --retrieve relevant context-->
        |
        v
"What did the President say yesterday? Consider the following article: Last night, President..."
        |
        v
      LLM
```

## RAG: Pros and Cons

**Pros:**

- **Faster and cheaper** way to incorporate new/proprietary information into GenAI, compared to fine-tuning.
- **Updating information is just updating a database** - no retraining required.
- Leverages **semantic search** via vector stores.
- Can **reduce hallucinations** when asked about something the model wasn't trained on.
- If your boss wants **"AI search,"** RAG is the easy way to deliver it.
- Technically, you aren't "training" a model at all with this approach.

**Cons:**

- You've essentially built **the world's most overcomplicated search engine.**
- **Very sensitive to prompt templates** used to incorporate retrieved data.
- **Non-deterministic.**
- **Can still hallucinate.**
- **Very sensitive to the relevancy** of what gets retrieved - bad retrieval produces bad answers, however good the LLM is.

> **Exam tip:** the fine-tuning-vs-RAG decision is one of the most tested GenAI tradeoffs - see [Machine Learning Comparisons & Tradeoffs](Machine-Learning-Comparisons-Tradeoffs.md#fine-tuning-vs-rag-vs-continued-pre-training-vs-prompt-engineering) for the full side-by-side.

## Choosing a Database (Knowledge Base Data Store) for RAG

You can use **whatever database fits the data you're retrieving** - it doesn't have to be a vector database:

| Data Shape | Example Database |
|---|---|
| Relationships/recommendations | **Graph database** (e.g. Neo4j) |
| Traditional keyword/text search | **OpenSearch** (TF/IDF-style search) |
| **Semantic similarity** (the most common RAG pattern) | **Vector database** |

- Note: **OpenSearch/Elasticsearch can function as a vector database too** - it's not an either/or between "search engine" and "vector store."

## Embeddings

- An **embedding** is a large vector associated with a piece of data - think of it as a **point in multi-dimensional space** (typically hundreds or thousands of dimensions).
- Embeddings are computed so that **semantically similar items land close together** in that space.
- **Embedding base models** (like Amazon Titan) compute embeddings at scale.

## Vector Databases

- Store your data **alongside its computed embedding vector**.
- Retrieval flow:
  1. Compute an embedding vector for the **query**.
  2. Query the vector database for the **top-N closest vectors** (K-Nearest Neighbor).
  3. Return those as the most semantically similar results - **"vector search."**

| Category | Examples |
|---|---|
| Existing databases coerced into vector search | OpenSearch/Elasticsearch, SQL, Neptune, Redis, MongoDB, Cassandra |
| Purpose-built, commercial | Pinecone, Weaviate |
| Purpose-built, open source | Chroma, Marqo, Vespa, Qdrant, LanceDB, Milvus |

See [Vector Stores and Search Optimization](06-Vector-Stores-and-Search-Optimization.md) for deep dives on **OpenSearch** and **Aurora (pgvector)** as vector stores specifically.

## RAG in Bedrock: Knowledge Bases

- Upload documents or structured data (via **S3**, possibly with a JSON schema) into a Bedrock **Knowledge Base**.
- Other sources: **web crawler, Confluence, Salesforce, SharePoint**.
- Requires an **embedding model** (you must have model access) - currently **Cohere or Amazon Titan**.
- You control the **vector dimension**.
- Requires a **vector store**:
  - Dev default: a **serverless OpenSearch** instance.
  - **MemoryDB** now has vector capabilities.
  - Or **Aurora, MongoDB Atlas, Pinecone, Redis Enterprise Cloud**.
- You control **chunking** (how many tokens each vector represents) - see below.

```
Documents (S3, web crawler, Confluence, SharePoint, ...)
    |
    v
Amazon Bedrock (Embedding model: Titan or Cohere)
    |
    v
Vector Store (OpenSearch Serverless by default, or MemoryDB/Aurora/MongoDB Atlas/Pinecone/Redis)
    |
    v
Amazon Bedrock (RAG or agent system) --> Response
```

### Using Knowledge Bases

- **"Chat with your document"** - essentially automatic RAG.
- Integrate directly into an application, or incorporate into an **agent** - **"Agentic RAG."**

```
User query --> semantic search --> Vector Store --> Context --> Augmented query --> Bedrock model --> Response
```

### Keeping a Knowledge Base Up to Date

- New or changed content (e.g. a new S3 object) can **trigger a Lambda function**.
- That Lambda function generates new embeddings - **batch-generating** them is more efficient than syncing on every single change.
- Alternative: sync on a **schedule** instead of per-change, via `StartIngestionJob`.

```
Amazon S3 --(event trigger?)--> AWS Lambda --> Amazon Bedrock (StartIngestionJob)
```

## Breaking Up the "R" in RAG

The retrieval pipeline has distinct phases worth knowing separately:

```
Data --> Pre-Retrieval (indexing, chunking, data extraction) --> Retrieval (query rewriting, retrieval itself) --> Post-Retrieval --> Augment & Generate --> Response
```

- **Pre-Retrieval**: indexing, granularity/**chunking** decisions, data extraction.
- **Retrieval**: query rewriting, the actual retrieval/search.
- **Post-Retrieval**: re-ranking, filtering, or otherwise refining what gets passed to the LLM.

## Chunking

- **What should you store in your database?** Every sentence? Every line? A fixed-length block of text? A summary (possibly generated by another LLM)?
- The process of splitting data up prior to storage is called **chunking**, and the granularity choice matters a lot for retrieval quality.

### Chunking with Bedrock: Standard Chunking

| Mode | Behavior |
|---|---|
| **Fixed Size** | You specify tokens-per-chunk and an overlap percentage |
| **Default** | **300 tokens per chunk**, honoring sentence boundaries (complete sentences preserved within each chunk) |
| **No chunking** | Every document is its own single chunk |

> You can also pre-process your own data to chunk it however you want before ingestion, bypassing Bedrock's built-in chunking entirely.

### Chunking with Bedrock: Hierarchical Chunking

- **Nested parent/child chunks.**
- **Initial search hits the small child chunks** (for retrieval precision), then those get **replaced with their parent chunks** to restore broader context when appropriate.
- Goal: precise retrieval from small embeddings, but **comprehensiveness** reclaimed from the parent chunk at generation time.
- You configure **parent chunk size, child chunk size, and overlap**.

### Chunking with Bedrock: Semantic Chunking

- Uses a **foundation model** to split chunks based on **semantic content**, not just sentence/size boundaries.
- You specify:
  - **Maximum tokens** (while still honoring sentence boundaries).
  - **Buffer size** - how many surrounding sentences to consider when embedding each sentence (e.g. buffer size of 1 = 3 sentences considered together).
  - **Breakpoint percentile threshold** - how "semantically similar" content must be to stay in the same chunk. Higher threshold = more distinguishable, fewer, larger chunks.
- Buffer size tradeoff: **too large introduces noise; too small misses important context** (though it's more precise).
- **Costs money** - you're charged for the underlying foundation model call that performs the semantic splitting.

> **Exam tip:** "simple, fast, cheap chunking" -> **Fixed Size / Standard**. "need to preserve broad context while still getting precise retrieval hits" -> **Hierarchical**. "chunk boundaries should follow actual meaning, not just token counts, and cost isn't the primary concern" -> **Semantic Chunking**. See the full comparison in [Machine Learning Comparisons & Tradeoffs](Machine-Learning-Comparisons-Tradeoffs.md#chunking-strategies-fixed-vs-hierarchical-vs-semantic).

## Exam Tips / Gotchas

- RAG is "retrieval, not training" - you're augmenting the **prompt**, not updating **model weights**, which is exactly why it's faster/cheaper to keep current than fine-tuning.
- The vector-database choice doesn't have to be a *dedicated* vector DB - plenty of existing databases (OpenSearch, Redis, MongoDB, even SQL) can serve this role, and the "right" choice depends on what data you're actually retrieving.
- **Agentic RAG** = Knowledge Bases wired into an **agent**, not just a direct chat integration - the distinction matters when a scenario describes multi-step reasoning or tool use on top of retrieval.
- Chunking strategy is a **retrieval-quality knob**, not a one-size-fits-all setting - fixed-size is the cheap default, hierarchical balances precision/context, semantic is the most accurate but costs real money per ingestion.

## Related

- [Vector Stores and Search Optimization](06-Vector-Stores-and-Search-Optimization.md)
- [Fine-Tuning and Model Customization](04-Fine-Tuning-and-Model-Customization.md)
- [Foundation Models and Amazon Bedrock](03-Foundation-Models-and-Amazon-Bedrock.md)
- [AWS Lambda](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/Compute/AWS-Lambda.md)
- [Amazon OpenSearch Service](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-OpenSearch-Service/Amazon-OpenSearch-Service.md)
- [Amazon Aurora](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Aurora.md)
- [Machine Learning Comparisons & Tradeoffs](Machine-Learning-Comparisons-Tradeoffs.md)

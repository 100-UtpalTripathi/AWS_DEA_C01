# Vector Stores and Search Optimization

## Optimizing Your Embeddings

- **Smaller vector sizes reduce cost** - fewer dimensions per chunk means less storage and compute cost. (This is about **vector size**, not **chunk size** - two different knobs.)
- There's a **tradeoff with retrieval performance** - fewer dimensions can mean less nuanced semantic representation.
- **Amazon Titan defaults to 1024+ dimensions** - which may be **more than you actually need**.
- **Balance dimensionality with domain fit**: are the semantic concepts you're searching for actually that complex? A narrow domain may need far fewer dimensions than Titan's default.

## Sparse vs. Dense Embeddings

| Criteria | Sparse | Dense |
|---|---|---|
| Structure | Large vectors, **mostly empty** (e.g. one-hot encoding) | Smaller vectors, **packed with semantic information** |
| Similarity quality | **Greater similarity factors** in some cases | More efficient (memory and general performance) |
| Typical use | Classical AI, compressible via special techniques | **What you generally use** for modern embedding-based RAG |

- **Similarity factor**: a measure of how close two vectors are - a common one is **cosine similarity** (related to the angle between two vectors; has a nice smoothness property for comparison).

> **Exam tip:** "mostly-empty, large vectors" -> **sparse**. "compact, semantically rich vectors, the modern default for RAG" -> **dense**. Dense is the default choice for Bedrock-style RAG; sparse shows up more in classical/traditional IR (information retrieval) contexts.

## Optimizing Retrieval with Metadata

- A vector DB can store more than vectors and raw chunk text - it can also hold **metadata**.
- Bedrock Knowledge Bases can treat certain fields as **content** vs. **metadata**, controlled via a **`metadata.json`** file.
- Why it matters: this ensures you **don't chunk up metadata** (like a creation date) as if it were searchable content, while still being able to **retrieve** it alongside a result.
- Metadata tags (topic, document section, etc.) can also **improve retrieval** directly, and support **relevance scoring/ranking** against metadata.
- Other common metadata: **document ID, category, access control, data lineage, additional context.**

```json
{"section": "introduction", "topic": "biology", "keywords": ["chicken", "domesticated", "bird", "meat", "eggs"]}
```

> **Exam tip:** "need to filter or rank retrieval results by document category/date/access level, not just semantic similarity" -> attach **metadata** to vectors (via `metadata.json` in Bedrock Knowledge Bases), and combine with **hybrid search** (below) for best results.

## OpenSearch as a Vector Store

- **Serverless vector stores exist** - but note "serverless" here does **not** mean "scales to zero." You still get billed if you forget to shut down an unused serverless OpenSearch instance.
- The exam currently treats **OpenSearch as the primary implementation** for backing Bedrock Knowledge Bases, though this may shift as newer options (e.g. S3 Vectors) mature.
- **Not limited to Bedrock** - also integrates with SageMaker AI, Hugging Face, or custom RAG implementations.

### Semantic vs. Hybrid Search

| Mode | What It Does |
|---|---|
| **Semantic search** | Pure **vector search** - relevancy depends heavily on your chunking strategy and embedding quality |
| **Hybrid search** | **Combines vector search with keyword search** - requires indexing **filterable keyword fields** for metadata |

> This distinction is important: semantic search alone can miss exact-match needs (a product SKU, a specific term) that keyword search catches - **hybrid search** closes that gap by running both and combining results.

### OpenSearch Vector Engines

- Top-level engines: **FAISS** (Facebook AI Similarity Search), **NMSLIB** (Non-Metric Space Library), and **Apache Lucene**.

| Search Type | Characteristics |
|---|---|
| **Exact Nearest Neighbor** | Accurate, but **slow** |
| **Approximate Nearest Neighbor (ANN)** | Trades some accuracy for **speed** - the practical default at scale |

**ANN algorithm choices:**

| Algorithm | Characteristics |
|---|---|
| **HNSW** (Hierarchical Navigable Small World) | **Fast, high-quality, simple** - but uses **lots of RAM** |
| **IVF** (Inverted File) | Better for **really huge datasets** - can trade recall for speed/memory |

**HNSW tuning parameters:**

| Parameter | Effect |
|---|---|
| **`M`** | Edges per node - **higher M** = denser graph, **higher recall**, but **more memory** |
| **`ef_construction`** | Size of the dynamic candidate list built during indexing - **higher** = more accurate graph, **slower indexing** |
| **`ef_search`** | How thoroughly the graph is explored at **query time** - **higher** = higher recall, **slower search** |

> **Exam tip:** every one of these parameters follows the same pattern - **turning it up buys you more recall/accuracy at the cost of memory or latency**. There's no free lunch; the exam tests whether you understand that tradeoff direction, not exact numeric thresholds.

### Vector Compression

| Technique | Mechanism | Benefit |
|---|---|---|
| **Binary vectors** | Bit sequences (stored as bytes) - not embeddings themselves, but used for fast distance search | **32x compression** vs. float32 |
| **FP16** | Scalar quantization - store each embedding dimension as a **16-bit** value instead of 32-bit | ~2x compression, less aggressive than binary |

### Sharding Strategies

- Balance **shard size against CPU ratio**.
- **Larger shards (30-50 GB)** suit **semantic (vector) search** - fewer, bigger shards mean **less cross-shard coordination overhead**.
- **Smaller shards (10-30 GB)** suit **hybrid search**.
- **OpenSearch Serverless automates this** for you.

### Multi-Index Approaches

- Different **document types** belong in their **own index**, so you can tune performance per corpus.
- You might even want **different embedding models** for different data types.
- Requires some form of **query routing** to pull this off - the application layer needs to know which index(es) to query for a given request.

## Amazon Aurora as a Vector Store

Already covered in depth in [Amazon Aurora - Aurora as a Vector Store (pgvector)](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Aurora.md#aurora-as-a-vector-store-pgvector) - the short version, for this RAG context specifically:

- The **pgvector** extension (via **Trusted Language Extensions for PostgreSQL**) adds a native `vector` column type.
- Supports **cosine, L2 (Euclidean), or inner product** distance, plus **IVF**-based approximate similarity search.
- Adds **vector operators directly to SQL** - you can combine vector search with ordinary relational filtering in the **same query**.
- **Advantage over OpenSearch**: when you need **complex filtering logic** combined with vector search, and want structured + vector data living in **one place**.
- Best fit: **small/medium RAG systems** that are mostly structured data with a vector-search component - not a massive, vector-search-first workload (that's OpenSearch's territory).

> **Exam tip:** "mostly relational/structured data, with a vector-search component, want it all in one database with real SQL filtering" -> **Aurora + pgvector**. "primarily a search/RAG workload at scale, vector search is the main event" -> **OpenSearch**. See the full vector-store decision table in [Machine Learning Comparisons & Tradeoffs](Machine-Learning-Comparisons-Tradeoffs.md#choosing-a-vector-store-opensearch-vs-aurora-pgvector-vs-purpose-built-vs-memorydb).

## Exam Tips / Gotchas

- **Vector size** (dimensions) and **chunk size** (tokens per chunk) are two **completely separate** cost/performance knobs - don't conflate them.
- **Dense embeddings are the modern default**; sparse embeddings show up more in classical IR and compression-focused scenarios.
- "Serverless" OpenSearch still **bills you if left running** - it means no capacity planning, not zero idle cost.
- **HNSW vs. IVF**: HNSW for speed/quality at moderate scale (RAM-hungry), IVF for truly massive datasets where you're willing to trade some recall for scale.
- **Hybrid search requires explicit keyword-field indexing** - it isn't automatic just because you're using OpenSearch.

## Related

- [Retrieval Augmented Generation](05-Retrieval-Augmented-Generation.md)
- [Amazon OpenSearch Service](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-OpenSearch-Service/Amazon-OpenSearch-Service.md)
- [Amazon OpenSearch - Architecture and Storage](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-OpenSearch-Service/Amazon-OpenSearch-Architecture-and-Storage.md)
- [Amazon Aurora](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Aurora.md)
- [Foundation Models and Amazon Bedrock](03-Foundation-Models-and-Amazon-Bedrock.md)
- [Machine Learning Comparisons & Tradeoffs](Machine-Learning-Comparisons-Tradeoffs.md)

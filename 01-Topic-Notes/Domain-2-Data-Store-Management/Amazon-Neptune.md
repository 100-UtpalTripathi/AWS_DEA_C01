# Amazon Neptune

## Overview

- A fully managed **graph database**.
- Purpose-built for highly connected data and the complex, multi-hop queries that are painful in a relational or document database.
- Highly available across **3 AZs**, with up to **15 read replicas**.
- Can store **billions of relationships** and query the graph with **millisecond latency**.

## What Is a Graph Database For?

A classic example: a social network.

- Users have friends.
- Posts have comments.
- Comments have likes from users.
- Users share and like posts.

Modeling this relationally would require many expensive multi-table joins. A graph database stores the relationships themselves as first-class data, making traversal queries ("friends of friends who liked this post") fast and natural.

## Query Languages

Neptune supports three graph query languages, each with a different underlying data model:

| Language | Graph Model | Example |
|---|---|---|
| **Gremlin** | Property graph | `g.V().has('name','Alice').out('knows').values('name')` |
| **openCypher** | Property graph | `MATCH (a:Person {name:"Alice"})-[:KNOWS]->(b) RETURN b.name` |
| **SPARQL** | RDF triple store (subject-predicate-object) | `SELECT ?person WHERE { :Alice :knows ?person }` |

> **Exam tip:** recognize them by shape rather than memorizing syntax - Gremlin reads like a chained traversal (`g.V()...`), openCypher looks like ASCII-art pattern matching (`(a)-[:REL]->(b)`), SPARQL looks like SQL over triples (`SELECT ?x WHERE {...}`).

## Use Cases

- **Knowledge graphs** (e.g. Wikipedia-style linked data).
- **Fraud detection** - spotting suspicious rings of connected accounts/transactions.
- **Recommendation engines** - "people who bought X also bought Y" via graph traversal.
- **Social networking** features.

## Neptune vs. DynamoDB vs. DocumentDB

| Criteria | Neptune | DynamoDB | DocumentDB |
|---|---|---|---|
| Data model | Graph (nodes + edges / triples) | Key-value | Document (JSON/BSON) |
| Best for | Highly connected data, relationship-heavy traversal queries | High-scale, simple key-based access | Flexible documents, MongoDB compatibility |
| Query style | Gremlin / openCypher / SPARQL | Key-based Query/Scan, PartiQL | MongoDB query language |

> **Exam tip:** if a question's main concern is the *relationships between* records - friends-of-friends, fraud rings, recommendation paths - the answer is **Neptune**, not DynamoDB/DocumentDB.

## Related

- [Amazon DynamoDB](Amazon-DynamoDB/Amazon-DynamoDB.md)
- [Amazon DocumentDB](Amazon-DocumentDB.md)

# Exam Tips and Strategy — AWS Certified Data Engineer – Associate (DEA-C01)

This file covers exam *mechanics* and *technique* — not service content. For "what is Kinesis," see the topic notes; for "how do I approach the question itself," see here.

Two sources, kept clearly separate:

- **Official** — AWS's own exam guide, version 1.2 (published 2026-11-26), fetched directly from `docs.aws.amazon.com/aws-certification/latest/data-engineer-associate-01/`.
- **Third-party** — a practice deck from knowza.ai ("DEA-C01 practice questions deep dive"). Knowza is **not affiliated with or endorsed by AWS**; its content is useful exam-taking technique, not an AWS source.

---

## Exam mechanics (official)

- **65 questions** total: 50 scored, 15 unscored (unidentified, used for future calibration — answer every question as if it counts).
- **130 minutes**.
- **Pass mark: 720 out of 1000** (a scaled score, not a raw percentage).
- Two question formats:
  - **Multiple choice** — 1 correct answer among 4 options.
  - **Multiple response** — 2 (or more) correct answers among 5+ options; the question states how many to pick ("Select TWO," "Select THREE").
- **No penalty for guessing** — an unanswered question scores the same as a wrong one, so always submit an answer.
- **Compensatory scoring** — one overall pass/fail score, not a per-domain pass bar. A weak domain can be offset by strength elsewhere, so don't over-invest in one domain at the expense of the others' weight.

### Domain weights

| Domain | Weight |
|---|---|
| 1 — Data Ingestion and Transformation | 34% |
| 2 — Data Store Management | 26% |
| 3 — Data Operations and Support | 22% |
| 4 — Data Security and Governance | 18% |

---

## ML/GenAI is tested — just not as its own domain (official)

The exam guide does **not** carve out a 5th "ML/GenAI" domain. ML/GenAI concepts are instead woven into 10 specific skill bullets spread across all 4 existing domains:

| Skill bullet | Domain | Topic |
|---|---|---|
| 1.2.10 | 1 | Integrate large language models (LLMs) for data processing |
| 2.1.3 | 2 | Vector indexing algorithms (e.g. HNSW) with Aurora PostgreSQL |
| 2.1.8 | 2 | Describe vector index types (e.g. HNSW, IVF) |
| 2.2.6 | 2 | Create and manage business data catalogs (e.g. Amazon SageMaker Catalog) |
| 2.4.4 | 2 | SageMaker ML Lineage Tracking and SageMaker Catalog |
| 2.4.6 | 2 | Describe vectorization concepts (e.g. Amazon Bedrock knowledge base) |
| 3.1.6 | 3 | SageMaker Unified Studio for data preparation |
| 3.2.2 | 3 | SageMaker Data Wrangler |
| 4.1.7 | 4 | Domains, domain units, and projects for SageMaker Unified Studio |
| 4.5.6 | 4 | Manage data access through SageMaker Catalog projects |

> **Exam tip:** "Perform ML training and inferences" is explicitly **out of scope**. The exam tests *using* SageMaker/Bedrock artifacts inside a data pipeline (cataloging, lineage, vectorization, governance) — not building, training, or tuning a model. Don't over-study SageMaker training mechanics; prioritize the 10 bullets above instead. See `05-Machine-Learning-and-GenAI/` for the matching notes, and `01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-SageMaker-Catalog-and-Unified-Studio.md` for the domain/unit/project mechanics specifically.

---

## The 4-step answering technique (knowza.ai)

1. **Read the question's last sentence first.** That's where the qualifier lives — MOST, LEAST, BEST, FIRST. Know what you're optimizing for before reading the scenario.
2. **Underline numbers, timings, and hard keywords** as you read the scenario — these are the "tests" every answer option must pass.
3. **Cut every answer that breaks a marked keyword**, naming to yourself which keyword it breaks. This does most of the elimination work before you even weigh the qualifier.
4. **Use the qualifier only to rank what survives the cut.** Hard requirements (step 3) are pass/fail; the qualifier (MOST/LEAST/BEST) only ranks the survivors — it doesn't override a requirement an option already failed.

> **Exam tip:** most wrong answers fail step 3, not step 4. If you're stuck choosing between two "equally good" options, re-check step 3 first — one of them is probably breaking a keyword you didn't mark.

---

## Words to watch for

| Phrase in the question | Points toward | Not toward |
|---|---|---|
| **LEAST operational overhead** | Managed/serverless services with built-in retries, conversion, scaling | EC2 fleets, custom code, Lambda glue code |
| **MOST cost-effective** | Pay-per-use, lifecycle tiering, nothing sitting idle | Provisioned capacity sitting unused |
| **MOST effective / efficient** | The option that removes the *root cause* named in the question | Bigger hardware that just hides the symptom |
| **Minimal impact on the source** | Log-based CDC | Full extracts, polling |
| **Immutable / WORM** | S3 Object Lock in **compliance mode** specifically | Bucket policies, MFA Delete, governance mode |
| **Real-time + replay + many independent consumers** | Kinesis Data Streams | SQS (a read message is gone once consumed) |

---

## Exam-day tips (knowza.ai)

- **Don't get stuck.** Eliminate what you can, flag the question, pick the best survivor, move on — return to flagged questions at the end if time allows.
- **Always answer something.** An unanswered question is scored identically to a wrong one; guessing costs nothing extra.
- **"Choose TWO / THREE"** — eliminate until the remaining count matches what's asked. If you're down to exactly the right number, you're done, even if you're not 100% sure why each one is right.
- **Watch for renamed services** — AWS has renamed two core DEA-C01 services:
  - **Kinesis Data Firehose** is now **Amazon Data Firehose**.
  - **Kinesis Data Analytics** is now **Amazon Managed Service for Apache Flink**.
  A question (or an answer option) may use either the old or new name — don't let the rename itself read as a trick.

---

## "When NOT to use X" — where this content actually lives

A recurring high-yield exam pattern is a *disqualifying detail* that rules out an otherwise-plausible service — Redshift vs. Athena, Kinesis Data Streams vs. MSK vs. Firehose, IAM vs. Lake Formation, Glue vs. EMR, DynamoDB vs. RDS vs. Redshift, Step Functions vs. MWAA, S3 storage-class retrieval-time traps, and more. Rather than duplicate that material here, it's merged into each service's own **Exam Tips / Gotchas** section and the matching `02-Service-Comparisons-Tradeoffs/Domain-N-*.md` file, per this vault's standing "always add differences" rule. Read those when revising a domain — this file stays focused on mechanics and technique, not service-vs-service content.

---

## Source note

The 4-step technique, words-to-watch table, and exam-day tips above come from knowza.ai's "DEA-C01 practice questions deep dive" deck — a third-party, non-AWS-affiliated resource. Its worked practice questions cross-validate cleanly against the official exam guide's own stated format (65 questions, 130 minutes, 720/1000 pass mark, 34/26/22/18% domain weights), which is why its technique is reproduced here — but treat any service-specific claim from a third-party deck as something to verify against AWS docs before trusting it, the same standard this vault applies everywhere else.

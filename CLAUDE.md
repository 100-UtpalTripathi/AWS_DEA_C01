# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A personal Markdown note vault for AWS Certified Data Engineer – Associate (DEA-C01) exam prep, built incrementally across sessions as the user feeds in exam-prep slide screenshots topic by topic. There is no build, lint, or test tooling — every "task" here is reading, writing, or restructuring `.md` files.

The repo root holds **two separate, independent note sets** — kept apart because they have different owners and different rules:

- **`Self-Made Notes/`** — the user's own vault, described in full below. This is the only folder Claude edits, fact-checks, or restructures. All house-style rules, the README/INDEX sync requirement, and the "always add differences" audit apply **only** inside this folder.
- **`Laura-Galera-Notes/`** — an unmodified snapshot of a third party's public notes repo (`github.com/lauragalera/aws-data-engineer-associate-notes`), kept for side-by-side reference/comparison while studying. It is **not** this vault's content: don't fact-check it, don't restructure it, don't make it match this vault's house style, and don't edit it at all unless the user explicitly asks to. It has its own README and its own organization — leave both as fetched. When the user asks to refresh it, re-fetch the whole folder from the source repo rather than hand-editing it.

`CLAUDE.md` itself stays at the repo root (not inside `Self-Made Notes/`) since it governs how Claude works across the whole repo, including the boundary between the two folders above.

## Directory structure (inside `Self-Made Notes/`)

- `00-Core-Concepts/` — cross-cutting data engineering concepts not tied to one AWS service (sampling, data skew, data validation).
- `01-Topic-Notes/Domain-{1-4}-.../` — per-service notes, organized by the four official exam domains. A service with enough depth gets its own subfolder with a hub file plus focused sub-pages (e.g. `Amazon-S3/`, `Amazon-Redshift/`, `Amazon-DynamoDB/`); otherwise it's one flat `.md` file.
- `02-Service-Comparisons-Tradeoffs/Domain-{1-4}-....md` — one file per domain holding cross-service comparison tables and "when to choose which" decision guides. This is not optional supplementary material — see House style below.
- `04-Git-Notes/` — supplementary Git reference (basics to advanced), not an exam domain.
- `05-Machine-Learning-and-GenAI/` — ML/GenAI reference (SageMaker, Bedrock, fine-tuning, RAG, vector stores, Amazon Quick/Kendra). **Not a separate exam domain, but genuinely tested** — the official exam guide (v1.2) weaves ML/GenAI into all 4 domains via 10 specific skill bullets: LLM integration for data processing (1.2.10, Domain 1); vector index types/vectorization, SageMaker Catalog, and ML Lineage Tracking (2.1.3, 2.1.8, 2.2.6, 2.4.4, 2.4.6 — Domain 2); SageMaker Unified Studio for data prep and SageMaker Data Wrangler (3.1.6, 3.2.2, Domain 3); SageMaker Unified Studio domains/units/projects and SageMaker Catalog access (4.1.7, 4.5.6, Domain 4). "Perform ML training and inferences" is explicitly **out of scope** — the exam tests *using* these artifacts inside a data pipeline, not building/training models. This folder goes deeper than the exam needs for genuine ML/GenAI background; see `Exam-Tips-and-Strategy.md` for the full skill-bullet map and `01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-SageMaker-Catalog-and-Unified-Studio.md` for the domain/unit/project note specifically. Mirrors `04-Git-Notes/`'s structure: numbered topic files + a `README.md` index + a `*-Comparisons-Tradeoffs.md` file.
- `Exam-Tips-and-Strategy.md` — covers exam mechanics, answering technique, and the official ML/GenAI skill-bullet map. Exam *technique*, not topic content — doesn't get README/INDEX checkbox treatment the way a service note does.
- `README.md` — master checklist/progress tracker with a checkbox per service, nested per domain.
- `INDEX.md` — pure navigation, listing **only files that actually have notes written** (no stubs), nested the same way as the folders.

All paths below (`00-Core-Concepts/`, `01-Topic-Notes/...`, etc.) are relative to `Self-Made Notes/`, not the repo root.

## Keeping README.md and INDEX.md in sync

Every new or restructured note file requires updates in both places, or the vault's two entry points drift apart.

**`INDEX.md` is a single linear revision path, not a filesystem listing.** As of the restructure prompted by the user finding the index "cluttered and confusing" while revising, it reads top to bottom as one sequence: Core Concepts → Domain 1 → Domain 2 → Domain 3 → Domain 4 → Git Notes → Machine Learning & Generative AI — matching the official exam domain order, which doubles as the natural pipeline order (ingest/transform → store → operate/support → secure/govern). Each domain section lists its services (hub bolded, sub-pages indented one level beneath — never deeper than that), immediately followed by a **"Domain N next steps:"** line linking that domain's Comparisons & Tradeoffs file (with a short parenthetical of what's in it). There is **no separate top-level "02 — Comparisons" section** — it's folded inline right after the domain it belongs to, so revising one domain means reading its services, then immediately its comparisons, then moving on, without jumping to a distant section. (There used to also be an inline "Practice Questions/Doubts" link per domain; `03-Practice-Questions-and-Doubts/` was removed as an unused scratchpad, so that line is gone too.)

**There is no "Cross-Cutting Topic Groupings" section, and don't re-add one.** An earlier version of `INDEX.md` re-listed every service a second time under subject-based headings (e.g. "Security, Identity & Compliance," "Networking and Content Delivery," "Management and Governance") mirroring how the source course decks group things. The user found this made the index confusing to revise from (everything appeared twice, with inconsistent nesting) and asked for it to be removed. Keep it removed — list each service exactly once, under its real domain. If a slide deck's content spans multiple domains, split it across those domains' listings the normal way; don't invent a parallel subject-based index to re-describe the same files.

- `README.md`: add the checkbox entry under the right domain (unchecked `[ ]` until the user marks it studied), plus the "Comparisons & Tradeoffs" link for that domain if not already present. This file still serves its own purpose (full checklist including stubs not yet written) and keeps the domain-nested, checkbox-first format — it wasn't part of the clutter complaint and doesn't need the "next steps" inline treatment `INDEX.md` now has.
- `INDEX.md`: add the entry only once actual content exists (not for empty stubs); mirror the nesting used in the folder (hub file bolded with sub-pages indented beneath, matching the S3/Redshift/DynamoDB pattern) — one level of nesting, not more.
- A folder hub file (e.g. `Amazon-S3/Amazon-S3.md`) links out to its own sub-pages in an "Overview" section; `README.md`/`INDEX.md` then link to the hub and optionally the sub-pages (see existing S3/Redshift/DynamoDB entries for the exact format).
- **Empty stub files** (the 7-heading template with nothing filled in under any heading) should not linger indefinitely. If the user asks to remove empty pages, delete the `.md` file itself (not a git repo — there's no safety net, so confirm via a full-content read first, e.g. check every heading truly has nothing under it) and clean up every reference to it (`README.md` checklist line, any `Related` section or comparison-table link elsewhere) so no link points at a deleted file. When the user later wants that topic covered, recreate both the file and its README/INDEX entries from scratch.

## House style for note content

- Short, single-fact bullets; nest sub-bullets under a bold parent term rather than writing run-on semicolon-joined bullets.
- Numbered lists only for genuine sequences/steps.
- Tables reserved for true multi-dimensional comparisons (storage classes, encryption methods, service-vs-service) — not a substitute for a plain list.
- Blockquotes (`>`) for exam tips/gotchas and "why it matters" asides, e.g. `> **Exam tip:** ...`. Within an exam tip, scenario → answer mappings use ASCII `->`, not a unicode arrow.
- Blank lines around every heading, list, and code block.
- When a topic outgrows one file, split it into a subfolder with a hub `.md` (named after the service, e.g. `Amazon-S3/Amazon-S3.md`) linking to focused sub-pages — don't let a single file grow unbounded instead.
- A topic note ends with "Exam Tips / Gotchas" (bulleted scenario → answer) and "Related" (cross-links) sections. ("Related" is the dominant heading in this vault; a handful of older files say "Related Services" — match whichever heading the file you're editing already uses.)

## Always add differences when adding a new service

When writing a note for a new AWS service, identify every cluster of services that can do the same underlying job — not just obviously-named "families." Two patterns both apply:

1. **Same-family services**: EBS/EFS/S3/Instance Store as "storage for EC2"; Kinesis/MSK/Firehose; Redshift/Athena/EMR/RDS.
2. **Cross-family capability overlap**: services from *different* product lines that can independently satisfy the same need. Found by asking "what else could someone legitimately use here instead?" rather than "what's in the same AWS product category?" Examples already found in this vault: "where can I run Spark" (Glue / EMR cluster / EMR Serverless / EMR on EKS / Athena for Apache Spark), "where do I transform a stream in flight" (Kinesis Data Analytics-Managed Flink / Glue Streaming ETL / Lambda / EMR / Firehose+Lambda), "how do I convert data to Parquet/ORC" (Firehose / Glue ETL / Athena CTAS).

For every such cluster, a note is not done until all three of these exist:

1. A "vs. X" (or multi-way) comparison table inside the note itself, not just a link elsewhere — with concrete "pick it when..." exam-tip phrases, not just abstract criteria.
2. An update to the relevant `02-Service-Comparisons-Tradeoffs/Domain-N-*.md` file with a full comparison table and a "when to choose which" decision guide.
3. Cross-links added to the "Related" section of every sibling note in that cluster — not just the new note.

Run this audit unprompted, across the existing vault as well as new additions — don't wait for a gap to be pointed out.

## Fact-checking

Content is cross-checked against live AWS docs, not just the source slides. When a slide states something factually wrong, call it out explicitly in the note with a `> **Correction:**` blockquote rather than silently fixing it (see `Amazon-S3.md`'s note on max object size).

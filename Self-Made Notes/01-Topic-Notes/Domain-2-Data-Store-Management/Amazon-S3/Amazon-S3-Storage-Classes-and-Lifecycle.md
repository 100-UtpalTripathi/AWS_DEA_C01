# Amazon S3 - Storage Classes & Lifecycle

> Part of the [Amazon S3](Amazon-S3.md) notes.

## Storage Classes

- **S3 Standard** - general purpose, frequently accessed data
- **S3 Intelligent-Tiering** - unknown/changing access patterns; automates cost optimization
- **S3 Standard-IA** - infrequent access, needs millisecond retrieval, needs multi-AZ resilience
- **S3 One Zone-IA** - infrequent access, recreatable data, multi-AZ resilience NOT required (cheaper)
- **S3 Glacier Instant Retrieval** - archive data needing millisecond access, accessed roughly once a quarter
- **S3 Glacier Flexible Retrieval** - archive data, retrieval in minutes-to-hours is acceptable
- **S3 Glacier Deep Archive** - long-term archive (7-10 years), retrieval within ~12 hours is acceptable

Move objects between classes manually, or automatically via **S3 Lifecycle configurations**.

## S3 Intelligent-Tiering - Access Tiers

1. **Frequent Access** (automatic) - default tier for all new objects
2. **Infrequent Access** (automatic) - object not accessed for 30 days
3. **Archive Instant Access** (automatic) - object not accessed for 90 days
4. **Archive Access** (optional, must opt in) - configurable, 90 to 700+ days
5. **Deep Archive Access** (optional, must opt in) - configurable, longer still

> Key benefit: a small monthly monitoring/auto-tiering fee, but **zero retrieval charges** regardless of tier - ideal when access patterns are unpredictable.

## Full Storage Class Comparison

Durability is **99.999999999% (11 nines) across every class** - the one column that never changes.

| | Standard | Intelligent-Tiering | Standard-IA | One Zone-IA | Glacier Instant Retrieval | Glacier Flexible Retrieval | Glacier Deep Archive |
|---|---|---|---|---|---|---|---|
| Availability | 99.99% | 99.9% | 99.9% | 99.5% | 99.9% | 99.99% | 99.99% |
| Availability SLA | 99.9% | 99% | 99% | 99% | 99% | 99.9% | 99.9% |
| Availability Zones | >= 3 | >= 3 | >= 3 | 1 | >= 3 | >= 3 | >= 3 |
| Min. Storage Duration | None | None | 30 days | 30 days | 90 days | 90 days | 180 days |
| Min. Billable Object Size | None | None | 128 KB | 128 KB | 128 KB | 40 KB | 40 KB |
| Retrieval Fee | None | None | Per GB retrieved | Per GB retrieved | Per GB retrieved | Per GB retrieved | Per GB retrieved |

## When to Choose Which Storage Class

| If... | Choose |
|---|---|
| Access pattern is unknown/unpredictable | Intelligent-Tiering |
| Frequently accessed, need the lowest latency | Standard |
| Infrequent access, need millisecond retrieval, need multi-AZ durability | Standard-IA |
| Infrequent access, millisecond retrieval OK, data is reproducible (don't need multi-AZ) | One Zone-IA |
| Archive data, but need millisecond retrieval (e.g. accessed ~quarterly) | Glacier Instant Retrieval |
| Archive data, retrieval can take minutes-to-hours, cost matters more than speed | Glacier Flexible Retrieval |
| Long-term archive (7-10+ years), retrieval within ~12 hours is fine, cheapest possible | Glacier Deep Archive |

> **Exam tip:** "Data accessed once a quarter but needs millisecond retrieval" -> **Glacier Instant Retrieval** (not Flexible/Deep - that's the whole point of "Instant").

## Glacier Retrieval Speed Options

Both Glacier Flexible Retrieval and Glacier Deep Archive let you trade speed for cost on a **per-restore-request** basis - the exam expects the specific time windows.

| Tier | Glacier Flexible Retrieval | Glacier Deep Archive |
|---|---|---|
| **Expedited** | 1-5 minutes | Not available |
| **Standard** | 3-5 hours | 12 hours |
| **Bulk** | 5-12 hours (**free**) | 48 hours |

> **Exam tip:** "need an archived object back within minutes, cost is secondary" -> **Expedited** retrieval on **Glacier Flexible Retrieval** - Deep Archive has no Expedited tier at all, so it's never the answer when the scenario needs a minutes-level SLA. "large bulk restore, no rush, minimize cost" -> **Bulk** retrieval - free on Flexible Retrieval.

## S3 Lifecycle Rules

**Transition Actions** - move objects to another (cheaper) storage class after N days.

- Example: move to Standard-IA 60 days after creation.
- Example: move to Glacier after 6 months.

**Expiration Actions** - delete objects after N days.

- Example: delete access log files after 365 days.
- Example: delete old versions of files, once versioning is enabled.
- Example: delete incomplete multi-part uploads.

**Targeting rules:**

- Rules can target a specific **prefix** (e.g. `s3://mybucket/mp3/*`).
- Rules can target specific object **tags** (e.g. `Department: Finance`).
- Transitions generally move "down" the cost ladder: Standard -> Standard-IA / Intelligent-Tiering -> One Zone-IA -> Glacier Instant Retrieval -> Glacier Flexible Retrieval -> Glacier Deep Archive.

## Exam Tips / Gotchas

- Access pattern unknown -> **Intelligent-Tiering** (no retrieval fees, small monitoring fee).
- Archive + need millisecond access -> **Glacier Instant Retrieval**, not Flexible/Deep.

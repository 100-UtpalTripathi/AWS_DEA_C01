# Data Masking and Anonymization

## Overview

- Dealing with **PII** (personally identifiable information) or other sensitive data often means the data needs to stay usable for analytics without exposing the real values.
- **Masking** obfuscates data while preserving its shape - e.g. showing only the last 4 digits of a credit card or SSN, or masking a password entirely.
- Supported natively in **AWS Glue DataBrew** and **Amazon Redshift** (see each service's own note for syntax/operations).

```sql
-- Redshift: create a masking policy that fully masks a credit card number
CREATE MASKING POLICY mask_credit_card_full
WITH (credit_card VARCHAR(256))
USING ('000000XXXX0000'::TEXT);
```

## Anonymization Techniques

| Technique | What It Does |
|---|---|
| **Replace with random** | Substitute the real value with a random one |
| **Shuffle** | Shuffle values across rows, breaking the link between a row and its original sensitive value |
| **Encrypt (deterministic)** | Same input always produces the same ciphertext - preserves the ability to join/group on the encrypted value |
| **Encrypt (probabilistic)** | Same input produces different ciphertext each time - more secure, but **breaks** joins/grouping on the value |
| **Hash** | One-way transform - can't be reversed, but can still be used to check equality |
| **Delete / don't import** | The simplest and most complete anonymization - if you never bring the sensitive field into the pipeline at all, there's nothing left to protect |

> **Exam tip:** "need to join or group on the obfuscated column" -> **deterministic** encryption. "value just needs to be hidden, no downstream join/group needed" -> **probabilistic** encryption (more secure) or a straight **hash**. "don't need the field at all" -> simplest and safest is to **not ingest it in the first place**.

## Key Salting

- **Salting**: prepend or append a random value (the "salt") to a piece of data - typically a password - **before hashing** it.
- Why it matters:
  - Prevents **rainbow table attacks** - precomputed hash lookups for common passwords stop working once every hash is unique per-user.
  - Ensures **two identical inputs** (e.g. two users with the same password) produce **different hashes**, since each has its own salt.
- Best practices:
  - Use a strong, **cryptographically secure random value** for each salt.
  - **Rotate salts periodically.**
  - **Each user should have a unique salt.**
  - Always **salt and hash** before storing - never store a plaintext password.

### Worked Example

| | Username | Salt | String Hashed | Hashed Value (`SHA256(password + salt)`) |
|---|---|---|---|---|
| User 1 | `user1` | `D;%yL9TS:5PalS/d` | `password123D;%yL9TS:5PalS/d` | `9C9B913EB1B6254F...` |
| User 2 | `user2` | `)<,-<U(jLezy4j>*` | `password123)<,-<U(jLezy4j>*` | `6058B4EB46BD6487...` |

Both users chose the identical password `password123`, but because each has a unique salt, their stored hashes are completely different - an attacker with a precomputed hash table for `password123` gains nothing from either row.

> **Exam tip:** "two users with the same password shouldn't produce the same stored hash" or "prevent precomputed rainbow-table lookups" -> **salting**, applied per-user, before hashing.

## Exam Tips / Gotchas

- Masking preserves the *shape* of data (useful for display/formatting); anonymization techniques go further and break the link back to the real value entirely.
- Deterministic vs. probabilistic encryption is the single most commonly tested distinction in this cluster - it hinges entirely on whether the obfuscated value still needs to support joins/grouping.
- A unique salt per user/record is what makes salting effective - a single shared salt across all users defeats the purpose (identical inputs would still hash identically).
- When in doubt, "just don't collect/import the sensitive field" is a legitimate exam answer for the simplest anonymization case.

## Related

- [AWS Glue DataBrew](../01-Topic-Notes/Domain-1-Data-Ingestion-and-Transformation/AWS-Glue-DataBrew.md) - `MASK_*`, `CRYPTOGRAPHIC_HASH`, `DETERMINISTIC_ENCRYPT`, `ENCRYPT`, `SHUFFLE_ROWS` transformations
- [Amazon Redshift](../01-Topic-Notes/Domain-2-Data-Store-Management/Amazon-Redshift/Amazon-Redshift.md) - `CREATE MASKING POLICY`
- [AWS KMS](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/AWS-KMS.md) - the encryption layer underneath deterministic/probabilistic encryption on AWS
- [Amazon Macie](../01-Topic-Notes/Domain-4-Data-Security-and-Governance/Amazon-Macie.md) - discovers the PII that needs masking in the first place
- [Data Validation and Profiling](Data-Validation-and-Profiling.md)

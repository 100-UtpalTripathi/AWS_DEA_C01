# Amazon SageMaker Catalog and Unified Studio

> This is exam-relevant, not supplementary background: the official DEA-C01 exam guide (v1.2) names this content directly in several skill bullets - 2.2.6 "Create and manage business data catalogs (for example, Amazon SageMaker Catalog)," 2.4.4 (SageMaker ML Lineage Tracking and SageMaker Catalog), and 4.1.7 "Use domain, domain units, and projects for SageMaker Unified Studio." The exam tests *using* these organizational constructs, not building/training ML models (that's explicitly out of scope).

## Overview

- **SageMaker Unified Studio** is a single workspace for data engineering, analytics, and ML work, built **on top of Amazon DataZone** - confirmed its console runs at `console.aws.amazon.com/datazone` and its API is the DataZone API. So its organizational model is DataZone's own model (see [Amazon DataZone](Amazon-DataZone.md)), just surfaced through the Unified Studio experience.
- **SageMaker Catalog** is the business data catalog surfaced inside Unified Studio - the same business-catalog/glossary/subscription layer DataZone provides, specialized for ML/analytics assets (datasets, features, models) alongside ordinary data assets.
- This note is about **organizing and delegating work** (teams, workspaces, administration) - not about row/column data permissions. For "who can see which data columns," see [AWS Lake Formation](AWS-Lake-Formation.md) and [AWS Lake Formation (Security & Governance)](../Domain-4-Data-Security-and-Governance/AWS-Lake-Formation-Security.md) instead - don't conflate the two just because both show up in "data platform governance" scenarios.

## Domain -> Domain Unit -> Project

Three nested containment levels, confirmed via DataZone's own terminology docs:

- **Domain** - "the organizing entity for connecting together your assets, users, and their projects," giving "the flexibility to reflect the data and analytics needs of your organizational structure." One domain can cover a whole enterprise, or an org can run multiple domains per business unit - it's the top-level governance boundary everything else sits inside.
- **Domain Unit** - organizes "assets and other domain entities under specific business units and teams," and critically provides **delegated authority**: domain unit owners (not just the central domain/account owner) can set authorization permissions for their own unit's resources, letting them "limit who can create and use which environment profiles depending on the business unit." This is the mechanism that lets departments self-administer without a central admin doing it for them. A project sits in **one domain unit at a time** (confirmed via a "move project to a different domain unit" feature existing).
- **Project** - where "a group of users collaborate on... business use cases," publishing/discovering/subscribing to/consuming data assets. A project itself **acts as an identity principal that receives access grants to underlying resources** (not individual users directly) - members hold roles like owner, contributor, consumer, steward, viewer.

**The pattern:** one shared **Domain** for the whole organization (single governance boundary, one place to administer overall policy) -> a separate **Domain Unit per department** (e.g. `ClinicalResearch`, `Compliance`) so each gets delegated control over its own users/permissions -> **Projects created inside each department's Domain Unit** for the actual day-to-day work. This gives every department an isolated workspace while staying under one domain, and pushes ongoing permission administration down to each domain unit's own owners instead of one central team managing everyone.

**Doesn't work (the logical contrast, not quoted distractors):**
- A **separate Domain per department** - loses the "one shared governance umbrella" and actually *increases* administration, since every domain needs its own independent setup/policies instead of sharing one.
- **Projects with no Domain Units at all** (flat structure directly under one domain) - can't reflect the organization's actual departmental structure, and loses the delegated-authority benefit; a central admin would have to manage every project's permissions directly.

## Why This Matters: Delegated Authority and the Project-as-Principal Model

- The reason this model "reduces ongoing permission maintenance" isn't just tidier folders - **domain unit owners can manage their own unit's access going forward**, so the central team isn't a bottleneck for every new project/user a department adds.
- Access grants attach to the **project**, not to individual users directly - onboarding a new person to a department's work means adding them as a project member with a role (owner/contributor/consumer/steward/viewer), not re-wiring resource-level grants for that person.
- **Comparison to Lake Formation LF-TBAC** (see [AWS Lake Formation](AWS-Lake-Formation.md)) - both patterns exist to avoid "a grant per person per resource" as things scale, but at different layers: LF-TBAC solves **data-column-level authorization** (who sees which columns) via tags; Domain/Domain Unit/Project solves **workspace/collaboration structure** (who works in which team's isolated space) via a containment hierarchy. A SageMaker Unified Studio project would likely still rely on Lake Formation underneath for the actual column-level data permissions.

## Exam Tips / Gotchas

- If a SageMaker Unified Studio question is about **organizing teams/departments and delegating administration** (not about column/row data permissions) -> **Domain -> Domain Unit -> Project**.
- If it's about **who can see which data columns** -> that's a Lake Formation LF-Tag question instead, even if it's phrased in a SageMaker Unified Studio scenario.
- A project is a single identity principal that holds access grants - members get *roles within a project*, they don't get resource grants individually.
- Remember the exam guide explicitly keeps "Perform ML training and inferences" out of scope - questions here test *organizing and governing* SageMaker Unified Studio work, not the ML modeling itself.

## Related

- [Amazon DataZone](Amazon-DataZone.md) - the underlying service Unified Studio's console/API run on
- [AWS Lake Formation](AWS-Lake-Formation.md) - the data-column-level permission layer underneath
- [AWS Lake Formation (Security & Governance)](../Domain-4-Data-Security-and-Governance/AWS-Lake-Formation-Security.md)
- [AWS Glue Data Catalog](AWS-Glue-Data-Catalog.md) - the technical catalog both DataZone and SageMaker Catalog sit on top of
- [Amazon SageMaker Fundamentals](../../05-Machine-Learning-and-GenAI/01-Amazon-SageMaker-Fundamentals.md) - Feature Store and ML Lineage Tracking, the other SageMaker-adjacent skill bullets tested in this exam

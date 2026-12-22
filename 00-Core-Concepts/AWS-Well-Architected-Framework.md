# AWS Well-Architected Framework

## Overview

A set of **guiding principles and pillars** for evaluating and designing cloud architectures - not a service you deploy, but a framework AWS (and the exam) expects you to reason from.

## General Guiding Principles

- **Stop guessing your capacity needs** - let the cloud's elasticity remove the need to pre-provision for peak.
- **Test systems at production scale** - don't validate only against a smaller environment.
- **Automate** to make architectural experimentation easier.
- **Allow for evolutionary architectures** - design expecting change, not a final fixed state.
- **Design based on changing requirements.**
- **Drive architectures using data** - decisions backed by metrics, not intuition.
- **Improve through game days** - simulate real conditions (e.g. a flash-sale traffic spike) to find weaknesses before they happen for real.

> **Exam tip:** these principles are the "why" behind nearly every other exam-tested AWS best practice (auto-scaling over fixed capacity, Multi-AZ over single points of failure, IaC over manual changes) - when a scenario's "best" answer isn't obvious from service facts alone, these principles usually point the way.

## The 6 Pillars

| # | Pillar |
|---|---|
| 1 | **Operational Excellence** |
| 2 | **Security** |
| 3 | **Reliability** |
| 4 | **Performance Efficiency** |
| 5 | **Cost Optimization** |
| 6 | **Sustainability** |

- Critically: **these are not trade-offs to balance against each other - they're meant to work as a synergy.** A well-designed architecture doesn't sacrifice Security for Cost Optimization; good design tends to improve multiple pillars at once (e.g. right-sizing instances improves both Cost Optimization *and* Sustainability).

> **Exam tip:** a question framing two pillars as being in tension (e.g. "sacrifice security for performance") is testing whether you reject that framing - the Well-Architected Framework's own position is that the pillars reinforce each other, not compete.

## AWS Well-Architected Tool

- A **free** tool to review your actual architecture against the 6 pillars and surface best-practice gaps.
- **How it works**:
  1. Select the workload being reviewed and answer a structured set of questions.
  2. Your answers are reviewed against the **6 pillars**.
  3. You get **advice**: linked videos/documentation, a generated **report**, and results visualized in a **dashboard**.

> **Exam tip:** "free, structured way to self-assess an existing architecture against AWS best practices, with a generated report" -> **AWS Well-Architected Tool** - distinct from the Framework itself (the set of principles) vs. the Tool (the thing that actually evaluates your workload against them).

## Exam Tips / Gotchas

- **Framework = principles/pillars (conceptual).** **Tool = the actual free assessment service** that scores a real workload against those pillars. Don't conflate the two when a question asks "what would I *use*" vs. "what are the *pillars*."
- **Sustainability** is the newest pillar (added after the original 5) - a question listing only 5 pillars, or omitting Sustainability, is using outdated framing.
- The pillars are explicitly **not** trade-offs - this is a frequently tested "gotcha" framing where the expected answer rejects a false dichotomy between two pillars.

## Related

- [Data Residency and Compliance](Data-Residency-and-Compliance.md)
- [AWS Config](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-Config.md)
- [AWS CloudFormation](../01-Topic-Notes/Domain-3-Data-Operations-and-Support/AWS-CloudFormation.md)

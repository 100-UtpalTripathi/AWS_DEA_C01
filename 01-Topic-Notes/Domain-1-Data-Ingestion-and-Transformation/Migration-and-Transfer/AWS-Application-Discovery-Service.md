# AWS Application Discovery Service

> Part of the [Migration & Transfer](README.md) services.

## Overview

- The **planning** tool for a migration project - used *before* you migrate anything.
- Gathers information about your **on-premises data center**: what servers exist, how utilized they are, and how they depend on each other.
- Server utilization data and dependency mapping are critical inputs for deciding *how* and *in what order* to migrate.
- Results are viewable within **AWS Migration Hub**.

## Two Discovery Modes

### Agentless Discovery

- Uses the **AWS Agentless Discovery Connector** (a VM deployed into your vCenter environment).
- Collects: VM inventory, configuration, and performance history (CPU, memory, disk usage).
- No software installed on each individual server - lighter-weight to set up.

### Agent-Based Discovery

- Uses the **AWS Application Discovery Agent**, installed on each server you want data from.
- Collects deeper detail: system configuration, system performance, running processes, and **network connection details between systems** - this is what powers dependency mapping.

> **Exam tip:** need to map *which systems talk to which* before migrating, to avoid breaking a dependency -> **Agent-based** discovery, not agentless.

## Use Case

- "We have 500 servers on-prem and don't fully know what's running on them or who depends on whom" -> start here, before touching MGN/DMS/anything else.

## Related

- [AWS Application Migration Service (MGN)](AWS-Application-Migration-Service-MGN.md)
- [Migration & Transfer overview](README.md)

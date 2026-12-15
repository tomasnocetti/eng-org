# RFC template: deep dive

Source document, anonymized. The longer template for a full technical design; see [PRDs and RFCs](../prd-and-rfc.md).

```markdown
<!--
team: "{TEAM}"
title: "{Title}"
owner: "@{owner}"
status: draft
date: {YYYY-MM-DD}
-->

# {Title}

## 📍 Problem Statement

What is the problem we're solving and why does it matter *now*?

Frame it like a story: what happened that led us to identify this issue?

Who is affected? What's the impact if we don't address it?

---

## 🧱 Context

Provide background without overloading with system details.

Explain the current setup in broad strokes, link to diagrams/PRDs, and describe any related projects or decisions that influenced this.

---

## 💡 Proposed Solution

### 🔭 High-Level Overview

What are we implementing and how will it work in principle?

Explain this in plain terms that help the reader follow your reasoning, referring to the PRD where needed.

### 👥 Use Case Diagram

Use a simple actor-based diagram to illustrate the relationships and flows of responsibility.

This helps visualize the ecosystem before getting into sequences.

### 🔄 Sequence / Flows Diagram

Highlight the most important flows and interactions.

Use this to show *when* and *how* things happen, without too much detail.

### 🫂 Entities / ERD Diagram

- What are the entities that we need to create in our logic.
- How are these entities related to each other.
- DB Schema changes.

### 🧩 Use-case Implementation & Interfaces

Tell the story of:

- What new use-cases or endpoints we're introducing and *why*.
- Any existing ones being reused or changed.
- What the new logic does at a high level.
- How the interfaces behave (without dumping types unless essential).

If modifying something existing:

- What's being changed?
- Why?
- How will it behave differently?

---

## 🗂️ Phases

Phases are **units of work composed of tasks that can be deployed to production**.

***It should help you see the DAG of work.***

They are the scaffolding of implementation, ideally structured to deliver end-to-end functional chunks.

For each phase, include:

- 🎯 Objective
- 🛠️ Scope of work
- 👥 Who's working on it
- ⏱️ Estimation (if known)

---

## 🚀 Migration / Rollout Plan

How will we deploy this safely?

Include:

- Feature flag strategies
- Gradual rollouts or shadow traffic
- Data migrations or sync steps
- Rollback mechanisms or fallback paths

---

## 🧪 Metrics

What will we monitor to understand if this worked?

Examples:

- 📉 Error rate thresholds
- 🕒 Latency or throughput
- 📈 Business KPIs
- 🔍 Data accuracy indicators
- 🕵️‍♂️ Data checks

| Metric | Description | Link |
| --- | --- | --- |
|  |  |  |

---

## ⚠️ Risks

Outline what could go wrong and how we're mitigating it.

Cover:

- 🔁 Idempotency risks (e.g. duplicate effects from retries)
- 🧵 Data inconsistencies (e.g. sync failures between systems)
- ❌ Partial failure modes (e.g. mid-process crashes)
- 🔒 Security/permissions
- 🧨 Legacy impacts
- 📱 Mobile app affected

For each:

- What might happen?
- Why is it risky?
- How are we mitigating or monitoring it?

| Risk | Mitigation |
| --- | --- |
|  |  |

---

## 🧭 Alternatives Considered

Document other paths that were evaluated and explain why this one was chosen.

Could include:

- Simpler approaches that didn't scale
- Legacy extensions that were too complex
- Off-the-shelf solutions considered and ruled out

---

## ❓ Open Questions

What do we still not know, or need feedback on?

This could include:

- Implementation gaps
- Infra or ops unknowns
- Product behavior clarifications

---

## 📖 References

Other documents related, such as other RFCs or the PRD
```

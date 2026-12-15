# RFC template: standard

Source document, anonymized. The default template for an RFC; see [PRDs and RFCs](../prd-and-rfc.md).

```markdown
<!--
team: "{TEAM}"
title: "{Title}"
owner: "@{owner}"
status: draft
date: {YYYY-MM-DD}
-->

# {Title}

## 1. TLDR

<Short description of the proposal>

---

## 2. Motivation

<Why is this required? What's the technical/product motivation behind this implementation?>

---

## 3. Implementation Proposal

<Step by step definition of the technical implementation of this feature>

---

## 4. Metrics

<How are we going to measure the success of this feature?>

---

## 5. Risks and Obstacles

<What are the possible blockers/risks that we're assuming with this implementation?>

---

## 6. Alternatives

<What are the alternative ways of doing this?>

---

## 7. Potential Impact and Dependencies

<Which processes does this change impact, if any? Which users does this impact? is the Mobile app affected?>

---

## 8. Open Questions

<Open questions/concerns>

---

<!-- 
  Tracking execution work:
  - Implementation tasks and ownership → create tickets/project in the issue tracker and link them from the PR description.
  - Pre-requisites (blockers or tasks that must be resolved before implementation begins) → add them to the PR description's Pre-requisites section, not here. They change frequently during review and should not require RFC edits to stay up to date.
-->

## 9. Attachments

<Any document, file, or page related to this RFC>
```

# RFC pull request template

Source document, anonymized. The description of the pull request that carries an RFC. It
holds what changes during review, so the RFC itself only holds what stays true after the
merge; see [PRDs and RFCs](../prd-and-rfc.md).

```markdown
## RFC-{TEAM}: {TITLE}

**Owner:** @{owner}
**Status:** Draft | In Review | Approved
**Team:** {owning team}

---

### Pre-requisites

<!-- Blockers, dependencies, or tasks that must be resolved before this RFC can be merged or
     implementation can begin. Keep this list updated as the review evolves. It lives here
     (not in the RFC document) because it changes frequently during the review cycle. -->

- [ ]

---

### Review checklist

- [ ] TLDR is clear and self-contained
- [ ] Problem statement documents the problem, not just the solution
- [ ] Implementation proposal is actionable and step-by-step
- [ ] Metrics are defined and measurable
- [ ] Risks and alternatives are addressed
- [ ] Mobile impact has been assessed (app update needed? UX affected?)
- [ ] Execution has assigned owners and is tracked in the issue tracker
```

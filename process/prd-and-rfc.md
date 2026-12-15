---
title: PRDs and RFCs
status: applied
since: 2024-02
tags: [prd, rfc, documentation, decision-making, product, technical-writing]
---

# PRDs and RFCs

When scope is agreed in conversation and technical decisions are made in chat threads,
nobody can later say what was approved, by whom, or why. Work starts before the problem is
clear, teams solve the same problem in different ways, and the reasoning is gone by the time
someone needs it.

We made two documents the primary artifacts of our work. The product requirements document
(PRD) is the business case for an initiative. The request for comments (RFC) is the proposal
for how to implement it. Each one is written, reviewed and explicitly approved before the
next step starts, and each one is kept.

## What we do

A PRD says what problem we are solving and how we will know it worked. An RFC says how we
will build it and what we are trading away. Tickets and code are derived from those two.

| | PRD | RFC |
| - | --- | --- |
| Aimed at | A business initiative | A proposal for implementation |
| Holds | The problem, why now, use cases, the customer cohorts affected, and the metrics that define success | What it solves, the alternatives, the technical impact, diagrams, challenges, migrations and alerting |
| Owner | The product manager | The engineer who will build it |
| Written | Before design and before any technical scoping | After the PRD, before implementation |
| Reviewed by | The business owners of the initiative, design and engineering | Engineers of the owning team, and an engineering manager when it crosses teams |
| Ends as | Scope the team has agreed to, with a definition of done | A decision: approved, rejected or deferred, kept either way |

The RFC links to the PRD and does not repeat it. Work that is purely technical, such as
paying off a large piece of tech debt, has no PRD and starts at the RFC.

Not everything needs both. The rules of thumb:

- Small work skips the process. One of our teams draws the line at about three weeks of one
  engineer: below it, the investment is low and we move fast.
- If it affects more than one team or will still matter in 12 months, it gets an RFC.
- The scope can be a full PRD or a short document. What matters is that it is written.

The templates are kept in full next to this entry:

| Document | Used for |
| -------- | -------- |
| [PRD, simple](prd-and-rfc/prd-simple-template.md) | Most initiatives |
| [PRD, full](prd-and-rfc/prd-full-template.md) | Large initiatives with phases and targets |
| [RFC, standard](prd-and-rfc/rfc-template.md) | Most technical proposals |
| [RFC, deep dive](prd-and-rfc/rfc-deep-dive-template.md) | Full technical designs with a rollout plan |
| [Technical brief](prd-and-rfc/technical-brief-template.md) | Research and early exploration |
| [RFC pull request](prd-and-rfc/rfc-pull-request-template.md) | The description of the pull request that carries an RFC |

### The PRD

The product manager writes it and engineers are expected to question it: why do we need
this, who is affected, what is the current process, which metric moves, what does success
look like in production, and what does failure look like.

The short form opens with a brief of four boxes (problem, hypothesis, high-level solution,
effort against impact) and then expands them:

| Section | What it holds |
| ------- | ------------- |
| Context and problem statement | The problem, with as much time spent here as needed to make it clear to everyone |
| Hypothesis | How we benefit if the problem is solved, framed so it can be checked |
| Effort, impact and priority | An estimate of each with the reasons, and the product team's recommendation |
| Solution | The proposed solution, in brief |
| Success criteria | How the result will be measured |
| Product requirements | The detailed requirements |
| UX and user stories | The designs and the high-level stories |
| Risks | Each with its mitigation |
| Open questions | Closed before work starts: each answer goes into the scope or is pushed to a later one |

Effort and impact use fixed bands so priorities compare across PRDs:

| | Low | Medium | High |
| - | --- | ------ | ---- |
| Effort | under 2 weeks | 2 to 4 weeks | over 4 weeks |
| Impact (growth or cost reduction) | under 2% | 2% to 5% | 5% to 10% |

Larger initiatives use a longer form. It adds the research behind the problem, a solution
split into phases with effort and impact per phase, a targets table (goal, baseline,
target), and a definition of done. Its section headings are written as claims, not labels:
the problem heading states the problem.

A PRD moves through a fixed set of states, visible to everyone:

| State | Meaning |
| ----- | ------- |
| Pre-PRD | The product manager is gathering input and doing research |
| Planning | The PRD is being written and is not yet approved |
| Ready for design, in design | Handed to design, then picked up |
| Ready for dev, in dev | Handed to engineering, then picked up. This stage ends with go-live dates |
| Done | Live, as the PRD's definition of done describes it |
| Blocked | Design or engineering needs something. Product steps in |

### The RFC

We write one when we introduce a new system or service, change architecture or
infrastructure, set a standard across teams, change a convention that affects several
teams, or make a decision that is hard to reverse. We do not write one for a bug fix, a
minor refactor, a small internal change or routine implementation detail.

The standard template:

```markdown
# Title

## 1. TLDR
## 2. Motivation
## 3. Implementation proposal
## 4. Metrics
## 5. Risks and obstacles
## 6. Alternatives
## 7. Potential impact and dependencies
## 8. Open questions
## 9. Attachments
```

A second, longer template serves full technical designs. It adds use-case, sequence and
entity diagrams, phases that can each be deployed to production, and a migration and
rollout plan. Research and early exploration use a lighter document, the technical brief
(TLDR, motivation, proposal, risks, open questions), which can grow into an RFC later.

The engineer breaks the scope into versions. The first is the smallest thing worth shipping,
and each later one stacks on it without tearing the previous one down.

The writing rules we hold RFCs to:

- Someone with no prior context can read it and form their own opinion.
- Someone can implement it six months from now without asking the author a question.
- Diagrams for systems, text for intent. If you cannot draw it clearly, you probably do not
  understand it clearly.
- No claim like "this is more scalable" without saying what that means in numbers.
- Decisions are never buried in a paragraph, and the template is not optional.

### RFCs live in the repository

RFCs are markdown files in our monorepo, reviewed as pull requests.

1. A generator scaffolds the RFC from the template into `docs/rfcs/{TEAM}-{slug}/`, with the
   owner and date filled in. Diagrams are written inline as text; a folder next to the file
   holds images only.
2. The author opens a draft pull request from a branch named `rfc/{TEAM}-{slug}`.
3. Moving the pull request out of draft puts the RFC in review. All discussion happens in
   review comments, and the document changes through commits, so every revision is a diff.
4. It needs approval from at least two engineers of the owning team. If the change affects
   more than one team, an engineering manager is added as a required reviewer.
5. A command in a pull request comment records the decision. Approving sets the status in
   the file and prefixes the folder with the approval date.
6. Rejected proposals are merged too, marked as rejected, so the reasoning stays on record.

The RFC holds what stays true after the merge. Anything that changes during review, such as
prerequisites and open coordination tasks, goes in the pull request description, along with
a review checklist: the summary stands on its own, the problem is documented and not only
the solution, the proposal can be followed step by step, metrics are defined, risks and
alternatives are covered, the effect on the mobile app is assessed, and execution has
owners and tickets.

### Five business days to a decision

| Day | What happens |
| --- | ------------ |
| 0 | The author publishes, tags reviewers and sets the deadline |
| 1 to 4 | Reviewers comment and the author iterates, all in writing |
| End of 4 | The RFC is approved, rejected or escalated |
| 5, only if needed | A live reading of 15 minutes, 30 for a dense document, with only the people who must decide |

The live reading ends with a decision or with a short list of changes that restarts the
clock. Its purpose is to stop a proposal from sitting in review while busy readers do not
get to it.

## Why

We had no formal structure for approving what was going to be built. Scope reached
engineering in conversation, and technical decisions were settled in whichever thread they
came up in. Both left us without a record of what had been agreed.

We chose two documents and not one because they answer different questions for different
readers. The PRD is read by the people who decide whether an initiative is worth doing. The
RFC is read by the people who have to live with how it is built. Mixing them makes each
group read past the part it cannot judge.

Our first PRD template tried to hold everything, including the technical implementation and
the execution plan. It was too verbose for smaller initiatives, so we wrote a simpler one
and kept the long form for the large ones.

RFCs started in the wiki. We moved them into the repository because review there had no
diffs and no explicit approval, and because engineers were already drafting them with AI
tools that work on files next to the code.

The fixed timeline exists because a proposal with no deadline waits for the busiest reader.

## What we learned

### What worked

Proposals and implementations follow a process. An initiative has a known path from
business case to technical proposal to work, and people know which document to open at each
step.

Decisions rest on a written analysis. The document can be worked on by one person or by
several, and the reasoning is there for anyone who was not in the room.

Approval is explicit. What was decided, and by whom, is on record, which makes decisions
auditable long after the people involved have moved on to other work.

Two sizes of PRD. A short form removes the excuse to skip the document for a small
initiative.

### What could be improved

A document reviewed as a file diff is harder to read than a document reviewed as a page.
Moving RFCs into the repository gave us history and approvals, and made the review itself
more difficult. The format that suits the tooling is not always the one that suits the
reader, and the review experience deserves as much attention as the audit trail.

Reviewers outside the project need a reason to review. A proposal often affects the domain
of a team that is not working on it. That team has no deadline of its own for reading it,
so the author ends up chasing them.

Both problems have the same remedy: an explicit timeline and synchronous steps. A date by
which the decision is due, and a short live reading when written review has not converged,
get a proposal read by the people it affects.

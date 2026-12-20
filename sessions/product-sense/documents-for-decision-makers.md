# Documents for Decision-Makers

Staff+ engineers should be able to create documents that clarify product problems, support decisions, and guide technical execution.

There are three important document types:

## 1. PRD — Product Requirements Document

**Purpose:** Define what problem needs to be solved and why.

A five-line PRD contains:

1. **Problem:** What is broken, expensive, or causing user pain?
2. **User/segment:** Who specifically experiences the problem?
3. **Outcome metric:** What measurable result should improve, and by when?
4. **Constraints/assumptions:** What limitations or conditions must be respected?
5. **Non-goals:** What is explicitly outside the scope?

Example:

- Problem: Reports Dashboard loads too slowly.
- User: Team admins on growth and mid-market plans.
- Outcome: Reduce p95 load time from 4.5s to 2s or less.
- Constraints: No additional infrastructure spending.
- Non-goals: No new charts or UI redesign.

**Key point:** PRD defines the product problem and expected outcome, not the technical implementation.

## 2. 2-pager — Decision Memo

**Purpose:** Compare possible solutions and help decision makers approve an approach.

Five main sections:

1. **TL;DR:** Short summary of the problem, target metric, and recommendation.
2. **Options table:** Compare 2–3 approaches based on impact, effort, risks, and time to learn.
3. **Evidence:** Support the recommendation using metrics, user feedback, and experiment results.
4. **Risks and guardrails:** Identify important risks and define controls such as feature flags, monitoring, and rollback.
5. **Decision ask and next steps:** Clearly state the approval needed, owner, and first-step date.

**Key point:** A 2-pager helps leadership decide which approach to take.

## 3. Design Document

**Purpose:** Explain how the approved solution will be implemented.

Six main sections:

1. **Context:** Why is this change needed now?
2. **Proposal:** Explain the technical solution and architecture.
3. **Alternatives:** Document other approaches considered and their trade-offs.
4. **Risks and mitigations:** Identify potential problems and how to handle them.
5. **Rollout and guardrails:** Explain release sequencing, feature flags, monitoring, and rollback.
6. **Open questions:** List unresolved questions, owners, and deadlines.

For the Reports Dashboard, the design document may define:

- Cache key: tenant + role + report + version.
- Pre-rendering schedule.
- Cache invalidation strategy.
- SLOs and alerts.
- Feature flags and rollback procedures.

**Key point:** The design document turns an approved decision into an actionable engineering plan.

## How They Work Together

| Document        | Main Question                         |
| --------------- | ------------------------------------- |
| PRD             | What problem are we solving, and why? |
| 2-pager         | Which solution should we choose?      |
| Design document | How will we implement it?             |

**Overall process:**

Problem → Decision → Implementation

## Staff+ Mindset

- Understand the business problem before proposing technical solutions.
- Use measurable outcomes instead of vague goals.
- Compare alternatives and explain trade-offs.
- Support recommendations with evidence.
- Document decisions, risks, and implementation plans.
- Make important decisions easy for other teams to understand and follow.

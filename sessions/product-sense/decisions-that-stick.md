# Decisions That Stick

## Why Document Decisions?

Undocumented decisions lead to:

- Repeated architecture discussions.
- Lost context and reasoning.
- Misalignment between teams.
- Unnecessary delays and rework.

Staff+ engineers establish a process to propose, review, decide, and document important technical decisions.

## 1. RFC — Request for Comments

**Purpose:** Propose a change and collect stakeholder feedback before making the final decision.

Typical workflow:

1. Draft an RFC (1–2 pages).
2. Share it for asynchronous review.
3. Collect comments and objections.
4. Hold a decision meeting.
5. Record the final outcome in an ADR.

An RFC usually includes the problem, options, supporting context, and proposed direction.

## 2. Async Review

**Purpose:** Collect feedback before a meeting without requiring everyone to be available at the same time.

Good feedback should:

1. Connect to the stated goal.
2. Suggest a concrete improvement.
3. Acknowledge the trade-off.

Example:

- Weak: "I'm concerned about complexity."
- Strong: "Add one queue. This increases implementation effort but could reduce the time needed to validate the approach."

Keep comments in the RFC document instead of scattering discussions across private messages.

## 3. Decision Meeting

**Purpose:** Finalize the decision rather than restarting the entire discussion.

The meeting should:

- Revisit the decision goal.
- Summarize important comments.
- Resolve remaining objections.
- Agree on one direction.
- Record follow-up actions.

## 4. ADR — Architecture Decision Record

**Purpose:** Document the final architectural decision and why it was made.

Four main sections:

1. **Context:** Why was the decision needed?
2. **Decision:** What approach was selected?
3. **Consequences:** What benefits, limitations, and trade-offs result?
4. **Revisit when:** What specific condition should trigger reconsideration?

Example revisit conditions:

- Cache hit rate stays below 60% for two weeks.
- p95 loading time remains above 2.3 seconds after rollout.

ADRs should be short, searchable, and shared with relevant stakeholders.

## How Everything Works Together

| Step             | Purpose                   |
| ---------------- | ------------------------- |
| RFC              | Propose the change        |
| Async Review     | Collect feedback          |
| Decision Meeting | Finalize the approach     |
| ADR              | Record the final decision |

**Overall process:**

Propose → Review → Decide → Document

## John Quest — Write an RFC

Convert your existing 5-line PRD or 2-pager into a one-page RFC.

Include:

1. **TL;DR:** Short summary of the problem and proposal.
2. **Options table:** Compare the available approaches and trade-offs.
3. **Proposed decision:** State your recommended option in one line.
4. **Two open questions:** Identify unresolved points.
5. **Review window:** Specify when stakeholders should provide feedback.

Add an ADR stub at the bottom with:

- Context
- Decision
- Consequences
- Revisit when

Share the RFC with your Decider and Approver first. Ask them to provide feedback directly in the document.

## Key Takeaway

**RFCs collect feedback. ADRs preserve decisions.**

Staff+ engineers make decisions durable by keeping the proposal, discussion, final outcome, and reasoning accessible to the team.

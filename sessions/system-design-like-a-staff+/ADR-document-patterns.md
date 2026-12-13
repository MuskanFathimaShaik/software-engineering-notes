# ADR Document Patterns

## 1. What is an ADR?

An **Architecture Decision Record (ADR)** is a short, structured document that captures an important technical decision, the reasoning behind it, alternatives considered, and its consequences.

**Purpose:** Make architectural decisions visible, understandable, and reusable by the team.

## 2. Six Components of an ADR

1. **Problem:** What issue needs to be solved?
2. **Constraints:** What limitations influence the decision? (Budget, performance, security, deadlines, team skills.)
3. **Options:** What realistic alternatives were considered?
4. **Decision:** What approach was selected and why?
5. **Risks / Consequences:** What tradeoffs, risks, or limitations come with the decision?
6. **Revisit When:** Under what conditions should the decision be reconsidered?

## 3. Why ADRs Matter

- **Transparency:** Developers understand why a decision was made.
- **Alignment:** Teams share a common understanding of technical choices.
- **Knowledge sharing:** Architectural reasoning doesn't stay in one developer's head.
- **Maintainability:** Future developers can understand the original context.
- **Accountability:** Decisions can be reviewed when requirements or assumptions change.

## 4. Important Terminology

- **Constraint:** A limitation that affects available choices.
- **Tradeoff:** What is gained and what is sacrificed.
- **Consequence:** The outcome of choosing an approach.
- **Assumption:** Something believed to be true when making a decision.
- **Revisit trigger:** A condition that signals the need to reconsider a decision.

## 5. Staff+ Engineering Mindset

- Document significant architectural decisions.
- Consider multiple realistic options before choosing.
- Explain the reasoning, not just the final choice.
- Make risks and tradeoffs explicit.
- Define when a decision should be reconsidered.
- Share architectural knowledge instead of creating dependency on individuals.

**Key takeaway:** An ADR records what we decided, why we decided it, what alternatives we considered, and when we should reconsider it.
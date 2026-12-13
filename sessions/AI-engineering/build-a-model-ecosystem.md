# Build a Model Ecosystem

## 1. What is a Model Ecosystem?

A model ecosystem means using different AI models and tools for different tasks based on their strengths.

**Goal:** Improve productivity, reduce cost and avoid relying on one model for everything.

## 2. Types of Models

### Reasoning Models (Architects)
Used for complex tasks:
- System design.
- Migration planning.
- Repository analysis.
- Complex debugging.
- Technical specification writing.

Characteristics: Strong reasoning, but usually slower and more expensive.

### Mid-tier Models (Builders)
Used for scoped tasks:
- Refactoring.
- Boilerplate generation.
- Test scaffolding.
- Implementing clearly defined features.

Characteristics: Faster and usually cheaper.

### Reviewer
- Developer reviews code changes.
- Automated tests validate behavior.
- CI checks code quality and correctness.

## 3. Coding Agents and AI IDEs

The lesson recommends assigning different responsibilities to different tools.

- **Claude Code / Codex / Gemini CLI:** Repository analysis, planning and specification writing.
- **Cursor:** Incremental implementation and reviewing code diffs.
- **Windsurf:** Exploration, prototyping and terminal-based workflows.

Avoid using multiple tools randomly for the same task, as this can cause duplicated work and conflicting changes.

## 4. Example Workflow

1. **Plan:** Use a reasoning model to analyze the codebase and create a specification.
2. **Execute:** Use an AI IDE to implement smaller tasks.
3. **Review:** Inspect code diffs and check for unintended changes.
4. **Validate:** Run tests and CI.

## 5. Make the Workflow Repeatable

Follow:

**Prototype → Benchmark → Refine**

Track:
- Tokens: Model usage.
- Cost: Expense of the workflow.
- Wall-time: Total task completion time.
- Revert rate: Frequency of changes that need reverting.

Use these measurements to improve model selection and workflow efficiency.

## 6. Staff+ Engineering Mindset

Don't just use AI tools individually. Design a repeatable workflow that the entire team can follow.

**Key Takeaway:** Use reasoning models as architects, faster models as builders, and developers plus CI as reviewers. Assign each tool the work it handles best.
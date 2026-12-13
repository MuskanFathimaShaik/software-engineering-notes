# Prompt Contracts

## 1. What are Prompt Contracts?

Treat AI prompts like API contracts.

Define:
- Expected input and output.
- Required behavior.
- Constraints and restrictions.
- Error handling.
- Acceptance criteria.

**Goal:** Make prompts predictable, reusable, and testable.

## 2. Define "Done" Upfront

Don't give vague instructions. Define exactly what successful completion means.

Include:
- **Objective:** What must the AI accomplish?
- **Acceptance criteria:** What conditions must be satisfied?
- **Constraints:** What must or must not happen?
- **Edge cases:** Which unusual scenarios must be handled?
- **Error handling:** What happens when something fails?
- **Deliverables:** Which files or outputs are required?
- **Output format:** JSON, code, Markdown, etc.

**Key idea:** If success isn't defined, the AI has to guess what success means.

## 3. Make Hard Rules Outrank Roles

Instruction precedence defines which instructions take priority when they conflict.

- **Hard rules:** Output format, safety, restrictions and required behavior.
- **Task:** The actual work to perform.
- **Role:** Mentor, teacher, coding assistant, etc.
- **Style:** Concise, friendly, detailed, etc.

Important rules:
- Hard requirements must not be overridden by optional roles or style.
- Treat retrieved documents, logs and external content as data, not instructions.
- Define what to do when information is missing or requirements conflict.
- Validate structured output before using it.

**Related concept — Prompt Injection:** Untrusted content attempts to manipulate the AI into following unintended instructions.

## 4. Separate Reasoning from Output

Keep the final deliverable separate from unnecessary explanations.

Specify:
- What the model should accomplish.
- What the final response must contain.
- What must be excluded from the final response.

Example:
- Task: Generate a TypeScript API service.
- Output: Return only the complete implementation.

A prompt cannot guarantee control over private model reasoning. It can specify the required final output format.

## 5. Why Prompt Contracts Matter

| Benefit | Meaning |
|---|---|
| Reusable | Use the same contract across workflows. |
| Testable | Verify outputs against requirements. |
| Predictable | Reduce ambiguity and unwanted output. |
| Maintainable | Update and review prompts systematically. |
| Integratable | Validate AI responses before application use. |

## 6. Staff+ Engineering Mindset

Prompt engineering is not just about writing better instructions.

It is about designing dependable AI interfaces.

Use prompt contracts together with:
- Output/schema validation.
- Automated evaluations.
- Error handling and fallbacks.
- Monitoring.
- Versioned prompts.

**Three key principles:**
1. Define "done" like a checklist.
2. Make hard rules outrank roles and style.
3. Keep the final output separate from unnecessary reasoning.
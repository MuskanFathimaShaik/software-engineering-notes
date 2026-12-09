# Legacy Code Whisperer - Introduction

## 1. What is Legacy Code?

An existing software system that has accumulated implementation decisions, dependencies, business logic, and technical constraints over time, making it difficult to understand, maintain, or modify safely.

**Important:** Old technology does not automatically mean bad software.

## 2. Why rewriting is risky

- Hidden business rules may be lost.
- Existing integrations and dependencies may break.
- New bugs and regressions can be introduced.
- Rewriting consumes time that could be spent on existing features and fixes.
- Existing behavior may not be fully documented.

## 3. Three principles for handling legacy systems

### Triage First
Understand the existing system before changing it. Identify critical functionality, dependencies, risks, and priorities.

### Safe Changes
Make small, controlled changes. Preserve existing behavior and validate changes through testing and monitoring.

### Migration Plan
Modernize incrementally rather than replacing the entire system at once. Maintain compatibility and have a rollback strategy.

## 4. Key Engineering Terms

- **Business Logic:** Rules that define how the application behaves according to business requirements.
- **Technical Debt:** Future maintenance cost created by shortcuts or design decisions.
- **Regression:** A previously working feature stops working after a change.
- **Dependency:** Another module, service, library, or system that your code relies on.
- **Tight Coupling:** Components are highly dependent on each other's internal implementation.

## 5. Core Principle

Understand before changing. Preserve existing behavior. Modernize incrementally.
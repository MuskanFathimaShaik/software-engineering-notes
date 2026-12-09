# Safe Changes - Legacy Code Refactoring

## 1. Safe Changes

The practice of modifying existing software while minimizing the risk of breaking existing functionality or dependent systems.

## 2. Characterization Tests

Tests that capture the current behavior of existing code before refactoring.

**Purpose:**
- Preserve existing behavior during refactoring.
- Understand undocumented business logic.
- Catch unexpected behavior changes (regressions).
- Provide confidence when modifying legacy code.

**Important:** Existing behavior is not necessarily correct. Investigate whether it represents an intentional business rule or an existing bug.

## 3. Consumer-Driven Contracts (CDC)

A testing approach that verifies whether an API provider satisfies the expectations of its consumers.

**Key roles:**
- Consumer: Application that calls an API.
- Provider: Application that exposes an API.
- Contract: Defines the expected request and response behavior.

**Purpose:**
- Detect breaking API changes before deployment.
- Protect dependent services.
- Improve coordination between teams.

Tools: Pact, Spring Cloud Contract, Hoverfly.

## 4. Characterization Tests vs CDC

- Characterization tests protect existing behavior inside code.
- CDC protects expected interactions between services.

## 5. Important Terms

- Regression: Previously working functionality breaks after a change.
- Refactoring: Improving code structure without intentionally changing its externally observable behavior.
- Breaking Change: A modification that makes existing consumers incompatible.
- API Contract: An agreement describing expected API interactions.
- CI/CD: Automated processes for building, testing, and delivering software.
- Backward Compatibility: New changes continue supporting existing consumers or integrations.

## Core Principle

Understand existing behavior, capture it with tests, protect service interactions with contracts, and refactor incrementally.
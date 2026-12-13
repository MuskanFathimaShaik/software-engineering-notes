# The Migration Plan

## 1. Module-by-module migration

**Definition:** Gradually replacing parts of a legacy system instead of rewriting the entire system at once.

- Break the monolith into business-focused modules.
- Start with low-risk, loosely coupled modules.
- Extract modules behind clear API boundaries.
- Each module should own its data, business logic, and APIs.
- Keep the old monolith running until migration is complete.

**Why?** Reduces migration risk and allows incremental delivery.

**Avoid:** Big-bang rewrites.

## 2. Anti-corruption layer (ACL)

**Definition:** A translation layer between legacy and new systems that prevents legacy complexity from spreading into the new architecture.

**Responsibilities:**

- Translate legacy field names into clean names.
- Normalize inconsistent data formats.
- Convert legacy status codes into meaningful values.
- Centralize legacy-system dependencies.
- Handle translation in read and write operations when needed.

**Example:**

```javascript
// Legacy response
{
  usr_nm: "John",
  stat: "A",
  bal: "1500.50"
}

// Normalized response
{
  username: "John",
  status: "active",
  balance: 1500.50
}
```

**Why?** When the legacy API changes or gets retired, translation logic can be updated centrally instead of changing multiple modules.

## 3. De-risking cutovers

**Definition:** Safely switching production traffic from an old system to a new system.

**Four important techniques:**

| Technique | Purpose |
|---|---|
| Dark launch | Send production traffic to the new system but discard its responses. |
| Shadow testing | Send equivalent requests to old and new systems and compare outputs. |
| Gradual rollout | Shift traffic incrementally (1%, 10%, 25%, 50%, 100%). |
| Rollback | Return traffic to the previous system if the new one fails. |

**Monitor during cutover:**

- Error rates
- Response latency
- Failed requests
- Database performance
- Response mismatches

## 4. Important terminology

| Term | Meaning |
|---|---|
| Legacy monolith | Existing application with tightly connected functionality |
| Modular decomposition | Splitting a system into business-focused modules |
| Loose coupling | Modules have fewer direct dependencies on each other |
| API boundary | Defined interface for communication between modules |
| ACL | Translation layer between legacy and new systems |
| Cutover | Switching production traffic to the new implementation |
| Canary release | Releasing to a small percentage of production traffic first |
| Feature flag | Controls whether a feature or implementation is enabled |
| Rollback | Returning to a previous working implementation |
| Big-bang rewrite | Replacing the entire system in one major release |

## 5. Key distinctions

- **Module migration ≠ Big-bang rewrite:** Move functionality incrementally instead of replacing everything together.
- **ACL ≠ API gateway:** ACL translates and protects data/contracts; an API gateway manages API traffic and routing.
- **Dark launch ≠ Shadow testing:** Dark launch focuses on safely exposing the new system to traffic; shadow testing focuses on comparing outputs.
- **Migration ≠ Rewriting:** Migration can involve refactoring, rewriting, or moving existing functionality without rewriting it.

## 6. Core principles to remember

1. Understand and decompose before migrating.
2. Start with low-risk modules.
3. Keep legacy complexity behind clear boundaries.
4. Validate new behavior against existing production behavior.
5. Shift traffic gradually.
6. Always prepare monitoring and rollback strategies.

## One-line takeaway

> Migrate incrementally, isolate legacy complexity, validate production behavior, and always maintain a safe rollback path.

## What not to write down

The full e-commerce example, every traffic percentage explanation, and the complete code implementation are not necessary for revision. Focus on the concepts, responsibilities, and distinctions above.
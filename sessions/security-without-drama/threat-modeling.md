# Threat Modeling

## What is Threat Modeling?

Threat modeling is the process of identifying possible security risks in a system before releasing a feature and deciding how to prevent them.

**Purpose:** Prevent unauthorized access, data leaks, misuse, and system downtime.

## The 20-Minute Process

### 1. Map the System (5 min)

- Understand how the feature works.
- Identify how data travels between components.
- Mark trust boundaries.
- Identify sensitive data, tokens, and permissions.

### 2. Identify Threats (7 min) — STRIDE

| Threat                 | Meaning                                             |
| ---------------------- | --------------------------------------------------- |
| Spoofing               | Pretending to be another user                       |
| Tampering              | Unauthorized modification of data                   |
| Repudiation            | Denying an action without sufficient audit evidence |
| Information Disclosure | Exposing sensitive information                      |
| Denial of Service      | Overloading or making a system unavailable          |
| Elevation of Privilege | Gaining unauthorized permissions                    |

### 3. Assess Risks (5 min)

Risk Score = Impact × Likelihood

- Impact: 1–3
- Likelihood: 1–3
- Prioritize the highest-scoring risks.
- Define one practical mitigation for each major risk.

### 4. Write the Security One-Pager (3 min)

Document:

- Data touched (especially PII).
- Trust boundaries.
- Top threats and security controls.
- Security tests and rollback/stop-switch steps.

## Important Security Controls

- Server-side authorization: Verify permissions on the backend.
- Pre-signed URL: Temporary access to a specific file.
- Rate limiting: Restrict excessive requests.
- Audit logging: Record important security-related actions.
- Kill switch: Quickly disable a risky feature.
- Misuse-case testing: Verify that unauthorized actions are rejected.

## Key Takeaways

- Identify risks before production.
- Never trust frontend-only permission checks.
- Prioritize risks by impact and likelihood.
- Add security controls and tests early.
- Document risks, owners, and recovery steps.

**Staff+ mindset:** Make security part of system design, not an afterthought.

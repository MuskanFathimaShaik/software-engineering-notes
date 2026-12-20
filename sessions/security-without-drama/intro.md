# Security Engineering — Introduction

## What is Security Engineering?

Security engineering is the practice of designing, building, and maintaining systems that protect user data, prevent unauthorized access, and reduce security risks.

**Staff+ responsibility:** Build secure systems, establish security standards, and help teams ship features safely without unnecessary delays.

## Topics Covered

### 1. Threat Modeling

- Identify possible security risks before releasing a feature.
- Understand how attackers could misuse the system.
- Use STRIDE to identify threats.
- Assess risks and implement appropriate security controls.

### 2. Authentication (AuthN) and Authorization (AuthZ)

- **Authentication (AuthN):** Verifies who the user is.
- **Authorization (AuthZ):** Determines what the authenticated user is allowed to do.
- **Least Privilege:** Give users and services only the permissions they need to perform their tasks.

### 3. Secure Code and Supply Chain

- Follow secure coding practices.
- Identify vulnerabilities early.
- Review dependencies and third-party packages.
- Protect API keys, tokens, and other secrets.
- Use automated security checks during development and CI/CD.

### 4. Privacy and PII

- **PII (Personally Identifiable Information):** Information that can identify an individual, such as names, email addresses, and phone numbers.
- Collect only the data required.
- Restrict access to sensitive information.
- Protect data during storage and transmission.
- Avoid exposing sensitive information in logs.

## Shift-Left Security

Shift-left means moving security checks and testing earlier in the software development lifecycle instead of waiting until production.

**Traditional approach:**
Development → Testing → Security Review → Fix vulnerabilities → Release

**Shift-left approach:**
Planning → Security Review → Development with security checks → Testing → Release

Benefits:

- Find vulnerabilities earlier.
- Reduce the cost of fixing security issues.
- Prevent production incidents.
- Reduce delays during release.
- Make security part of everyday development.

## Customer Data Export Example

Throughout this module, Customer Data Export will be used to understand security practices.

Important considerations:

- Who can export customer data?
- How are users authenticated and authorized?
- How are exported files protected?
- How is sensitive information handled?
- How can security risks be detected before release?

## Important Terminology

| Term                  | Meaning                                                     |
| --------------------- | ----------------------------------------------------------- |
| AuthN                 | Verifying user identity                                     |
| AuthZ                 | Checking user permissions                                   |
| Least Privilege       | Granting only necessary access                              |
| PII                   | Personally Identifiable Information                         |
| Shift-Left            | Finding and fixing issues earlier                           |
| Supply Chain Security | Protecting dependencies, build tools, and software delivery |
| Security Guardrails   | Rules and automated checks that prevent unsafe actions      |

## Key Takeaway

**Staff+ mindset:** Make the secure path the easiest path for developers by providing reusable security practices, automated checks, clear permissions, and reliable processes.

The goal is to build systems that are secure by design rather than depending on individuals to fix security problems after they happen.

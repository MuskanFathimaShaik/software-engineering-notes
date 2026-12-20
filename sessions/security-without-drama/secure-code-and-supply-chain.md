# Secure Code and Supply Chain

## What is Secure Code and Supply Chain Security?

Security engineering focuses on protecting:

1. Application code — the features and logic we develop.
2. Software supply chain — external libraries, dependencies, packages, and build tools we use.

**Pareto Principle (80/20):** Focus on a small number of recurring, high-impact security risks and automate checks to prevent them.

## 1. Application-Level Security

### 1. Broken Access Control

- Users must only access resources they are authorized to use.
- Enforce permissions on the backend, never rely only on frontend checks.
- Log authorization decisions (allow/deny).

### 2. SQL Injection

- Happens when malicious input changes the meaning of a database query.
- Never build SQL queries using string concatenation.
- Use parameterized queries to separate SQL commands from user input.

### 3. Misconfiguration

- Incorrect application or server configuration can expose sensitive information.
- Disable debug mode in production.
- Avoid exposing stack traces, internal errors, and admin endpoints.
- Add automated configuration checks.

### 4. Secrets Leaks

- Secrets include API keys, database passwords, and access tokens.
- Never hardcode secrets.
- Store credentials in a secure secret manager or KMS.
- Use secret scanning in Git hooks and CI/CD.
- Rotate or revoke exposed credentials.

### 5. XSS and CSRF

**XSS (Cross-Site Scripting):**

- Attackers inject malicious scripts into webpages.
- Prevent using safe output rendering, escaping, and CSP.

**CSRF (Cross-Site Request Forgery):**

- Tricks an authenticated user's browser into sending unwanted requests.
- Use CSRF tokens, appropriate SameSite cookies, and origin protections.

Important security headers:

- CSP: Restricts permitted content sources.
- HSTS: Enforces HTTPS.
- X-Content-Type-Options: Prevents MIME-type sniffing.

### 6. SSRF (Server-Side Request Forgery)

- Tricks a backend server into making unauthorized requests.
- Validate user-provided URLs.
- Allowlist trusted destinations.
- Restrict access to internal services and cloud metadata endpoints.

## 2. Software Supply Chain Security

### 1. Vulnerable Dependencies

- External packages may contain known vulnerabilities.
- CVE = Common Vulnerabilities and Exposures.
- Scan dependencies and update vulnerable versions.
- Block critical vulnerabilities according to security policy.

Useful commands:

- `npm audit` — checks known dependency vulnerabilities.
- `npm audit fix` — attempts compatible dependency updates.

### 2. SAST (Static Application Security Testing)

- Scans source code without running the application.
- Identifies potentially insecure code patterns.
- Example: Unsafe SQL construction or hardcoded secrets.

### 3. DAST (Dynamic Application Security Testing)

- Tests a running application for vulnerabilities.
- Example: Testing authentication, XSS, and access-control weaknesses.

Remember:

- SAST = Scan source code.
- DAST = Test running application.

### 4. Secrets Scanning

- Automatically detects exposed credentials in source code and commits.
- Blocks commits or builds containing detected secrets.

### 5. SBOM (Software Bill of Materials)

- Inventory of software components and dependencies used in an application.
- Helps identify whether an application is affected when a dependency vulnerability is discovered.
- Generate and store an SBOM for each build.

## 3. Shift-Left Security in CI/CD

Shift-left means moving security checks earlier into development rather than waiting until production.

Example CI/CD security checks:

1. Developer creates a Pull Request.
2. SAST scans source code.
3. Dependency scanning checks package vulnerabilities.
4. Secret scanning detects exposed credentials.
5. SBOM is generated.
6. Build and tests run.
7. Merge/deployment proceeds if required checks pass.

## 4. Pull Request Security Checklist

For a Customer Data Export feature:

- Server-side authorization checks are implemented.
- Admin allow and non-admin deny tests are included.
- SQL queries are parameterized.
- CSP and HSTS are configured.
- CSRF protection is handled where required.
- No secrets are committed.
- Dependency and security scans pass.

## Key Takeaways

- Application security protects the code we build.
- Supply chain security protects the dependencies we use.
- Parameterized queries prevent SQL injection.
- Server-side authorization prevents unauthorized access.
- SAST scans code; DAST tests running applications.
- SBOM records software components and dependencies.
- Secret and dependency scanning catch common risks.
- CI/CD automation prevents insecure changes from progressing unnoticed.

**Staff+ mindset:** Make secure development the default by providing reusable security practices, automated checks, and consistent CI/CD guardrails.

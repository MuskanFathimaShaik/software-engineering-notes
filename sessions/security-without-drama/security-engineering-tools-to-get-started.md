# Security Engineering — Tools to Get Started

## 1. Threat Modeling

Tools that help identify security risks and protect sensitive credentials.

- **GitHub Secret Scanning:** Automatically detects exposed API keys, tokens, and credentials in code repositories.
- **AWS Secrets Manager:** Securely stores and manages sensitive information such as API keys, database passwords, and access tokens. Integrates with IAM and KMS.

## 2. Authentication, Authorization, and Least Privilege

Tools that manage user identity, access permissions, and security policies.

- **Auth0:** Identity and authentication platform supporting OAuth 2.0, OIDC, Single Sign-On (SSO), MFA, and role-based access control.
- **Open Policy Agent (OPA):** Policy-as-code engine that centralizes authorization decisions across applications and services using the Rego language.

## 3. Secure Code and Supply Chain

Tools that identify vulnerabilities in application code and third-party dependencies.

- **Semgrep:** Static Application Security Testing (SAST) tool that scans source code for security vulnerabilities and unsafe coding patterns.
- **Dependabot:** Automatically detects vulnerable dependencies and creates pull requests to update them.

## 4. Privacy and Personally Identifiable Information (PII)

Tools that help protect sensitive data and monitor application activity.

- **Google Tink:** Open-source cryptographic library that provides safer, opinionated APIs for encryption and other cryptographic operations.
- **OpenTelemetry:** Framework for collecting traces, metrics, and logs. Supports trace correlation across services using identifiers such as `trace_id`.

## Quick Reference

| Principle                     | Tools                                       | Main Purpose                               |
| ----------------------------- | ------------------------------------------- | ------------------------------------------ |
| Threat modeling               | GitHub Secret Scanning, AWS Secrets Manager | Detect and securely store secrets          |
| AuthN, AuthZ, least privilege | Auth0, OPA                                  | Manage identity and access policies        |
| Secure code and supply chain  | Semgrep, Dependabot                         | Detect code and dependency vulnerabilities |
| Privacy and PII               | Google Tink, OpenTelemetry                  | Protect data and observe system activity   |

## Key Takeaways

- **Secret Scanning** detects accidentally exposed credentials.
- **Secrets Manager** stores credentials securely.
- **Auth0** manages authentication and identity.
- **OPA** centralizes authorization policies.
- **Semgrep** scans application code for security issues.
- **Dependabot** identifies vulnerable dependencies.
- **Google Tink** provides cryptographic building blocks.
- **OpenTelemetry** collects observability data.

**Staff+ mindset:** Automate security checks wherever possible, reduce manual errors, and integrate security tools into the development and CI/CD workflow.

_Note: OpenTelemetry supports privacy-aware observability, but it does not encrypt or automatically redact PII. Google Tink provides cryptographic tools; it does not automatically secure every application data flow._

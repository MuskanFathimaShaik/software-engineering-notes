# Privacy and PII

## What is PII?

PII (Personally Identifiable Information) is information that can identify an individual directly or when combined with other information.

Examples:

- Full name
- Email address
- Phone number
- Home address
- Government ID

**Goal:** Protect personal information throughout its lifecycle.

## Six Best Practices

### 1. Create a PII Data Map

Document:

- What personal information is collected.
- Why the information is needed.
- Where it is stored.
- Which services receive it.
- Who can access it.
- How long it is retained.

### 2. Minimize, Tokenize, and Encrypt

**Data Minimization:**

- Collect and use only the information required.
- Avoid unnecessary personal information in exports.

**Tokenization / Pseudonymization:**

- Replace sensitive values with tokens or identifiers.
- Example: Use `customer_id` instead of an email address in logs.

**Encryption:**

- Protect sensitive information during storage and transmission.
- Use secure key management solutions such as KMS.

### 3. Set Retention Policies with TTL

**Retention:** Defines how long data should be stored.

**TTL (Time to Live):** Automatically expires data after a defined period.

Example:

- Generate customer export file.
- Store it for seven days.
- Automatically delete it after seven days.

**Legal Hold:** An exception that requires certain data to be preserved for legal or regulatory reasons.

### 4. Redact Logs and Traces

- Logs should provide debugging information without exposing PII.
- Remove or mask sensitive information before logging.
- Use safe identifiers such as `user_id`, `resource_id`, and `trace_id`.
- Add automated tests to detect PII in logs.

### 5. Build Security-Aware Observability

Monitor suspicious activity without exposing personal information.

Examples:

- Sudden increases in export requests.
- Repeated denied access attempts.
- Failed MFA attempts.
- Unusually large downloads.
- Suspicious download-link usage.

Use dashboards and alerts to detect unusual behavior.

### 6. Prepare for Incident Response

Follow five steps:

1. **Detect:** Identify suspicious activity.
2. **Contain:** Stop further exposure.
3. **Eradicate:** Remove the cause of the incident.
4. **Recover:** Restore the system safely.
5. **Learn:** Document the incident and improve controls.

Important incident roles:

- IC: Incident Commander, coordinates response.
- Comms Lead: Communicates updates.
- Scribe: Records timeline and decisions.

## Shift-Left Privacy

Consider privacy requirements during planning and design.

Include:

- PII data map.
- Purpose of data collection.
- Storage and access controls.
- Retention and deletion policies.
- Privacy tests and log redaction.
- Incident response and stop-switch plan.

## Key Takeaways

- Know what personal information your application handles.
- Collect only necessary information.
- Encrypt and protect sensitive fields.
- Delete data when its retention period expires.
- Never expose PII unnecessarily in logs or traces.
- Monitor suspicious activity using privacy-safe data.
- Prepare an incident response process.

**Staff+ mindset:** Build privacy into the architecture so that protecting user data becomes the default behavior, not an afterthought.

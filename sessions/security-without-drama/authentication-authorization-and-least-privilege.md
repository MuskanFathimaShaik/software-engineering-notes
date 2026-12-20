# Authentication, Authorization, and Least Privilege

## 1. Authentication vs Authorization

**Authentication (AuthN):**

- Verifies who the user is.
- Example: Logging in with email/password or Google.

**Authorization (AuthZ):**

- Determines what an authenticated user is allowed to do.
- Example: Only admins can export all customer records.

Remember:

- AuthN = Who are you?
- AuthZ = What can you access?

## 2. Authentication Standards

**OAuth 2.0**

- Authorization framework.
- Allows applications to obtain limited access to protected resources.

**OIDC (OpenID Connect)**

- Identity layer built on OAuth 2.0.
- Used to authenticate users and obtain standardized identity information.

**Cookies**

- Used to maintain web sessions.
- HttpOnly prevents JavaScript access.
- SameSite helps protect against CSRF.

**JWT (JSON Web Token)**

- Token format containing signed claims.
- Commonly used to communicate identity and other claims between services.

## 3. Access and Refresh Tokens

- Access token: Short-lived credential used to access protected APIs.
- Refresh token: Used to obtain a new access token.
- Short-lived access tokens limit the time a stolen token remains useful.
- Refresh-token rotation replaces tokens after use and helps detect reuse.

## 4. Step-up MFA

MFA = Multi-Factor Authentication.

Step-up MFA requests additional verification for sensitive actions rather than every interaction.

Examples:

- Export all customers.
- Export large datasets.
- Change admin roles.
- Modify sensitive settings.

WebAuthn supports strong authentication using passkeys and security keys.

## 5. Server-side Authorization

Never rely only on frontend permission checks.

- Frontend checks improve the user experience.
- Backend checks enforce actual permissions.
- Sensitive API endpoints must independently verify authorization.
- Deny unauthorized requests with HTTP 403.
- Use HTTP 401 when authentication is missing or invalid.
- Log important authorization decisions for auditing.

## 6. Database Security

**RLS (Row-Level Security):**

- Controls which database rows a user can access.
- Example: Prevents one ERP tenant from accessing another tenant's customers.

**CLS (Column-Level Security):**

- Restricts access to particular database columns.
- Example: Protects sensitive customer information.

**Encryption:**

- Protects sensitive data at rest or in transit.
- Different from authorization controls.

## 7. Least Privilege

Give each user, application, and service only the permissions needed for its tasks.

Example: An export worker can read authorized customer records and write files to a specific storage bucket, but cannot modify billing records.

IAM (Identity and Access Management) manages permissions for users and services.

## 8. Security Testing

Important tests:

- Admin can export all customers.
- Regular user cannot export all customers.
- Cross-tenant access is blocked.
- Expired download links are rejected.
- Sensitive exports require step-up MFA.

## 9. Shift-Left Security

Move security checks earlier into planning and development.

Include in the feature design:

- Identity and token strategy.
- Step-up MFA requirements.
- Permission model.
- Database protections.
- Abuse prevention.
- Security tests and audit logging.

## Key Takeaways

- Authentication verifies identity.
- Authorization verifies permissions.
- Least privilege limits unnecessary access.
- Enforce permissions on the server, not just the UI.
- Protect data at both API and database levels.
- Test security controls before production.

**Staff+ mindset:** Make secure implementation the default through reusable policies, automated checks, and clear security standards.

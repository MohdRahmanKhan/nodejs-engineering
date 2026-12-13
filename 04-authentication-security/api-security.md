
# Backend API Security

## Overview

API security protects application resources,
user identities and sensitive information.

## Common Security Risks

### Broken Object-Level Authorization

Occurs when an API allows access to resources
without validating the caller's permissions.

Prevention:
Enforce authorization for each protected resource.

### Injection

Untrusted input may alter database queries
or command execution.

Prevention:
- Validate input.
- Construct queries safely.
- Allowlist supported operators and fields.

### Broken Authentication

Weak credential management can expose accounts.

Prevention:
- Secure password hashing
- Token validation
- Appropriate session expiration
- Authentication rate limits

### Unrestricted Resource Consumption

Expensive requests can exhaust server resources.

Prevention:
- Request size limits
- Rate limiting
- Query limits
- Timeouts
- Controlled concurrency

### Mass Assignment

Occurs when untrusted input can modify fields
that should not be client-controlled.

Prevention:
Explicitly allowlist writable properties.

### Server-Side Request Forgery

Occurs when a server makes unintended requests
based on untrusted destination input.

Prevention:
Restrict outbound destinations and validate
network access according to application needs.

## Security Middleware

Helmet can configure useful HTTP security headers.

CORS controls browser cross-origin response access.

Neither replaces authentication or authorization.

## OTP Security

- Use cryptographically secure random values.
- Apply short expiration periods.
- Limit verification attempts.
- Prevent OTP reuse.
- Rate-limit generation and delivery.
- Avoid logging OTP values.

## Secrets Management

- Store secrets outside source control.
- Use managed secret storage where appropriate.
- Rotate compromised credentials.
- Restrict secret access.

## Logging Security

Never log passwords, access tokens, OTP values
or unnecessary personal information.

## References

- https://owasp.org/API-Security/
- https://cheatsheetseries.owasp.org/

[Back to Handbook](../README.md)

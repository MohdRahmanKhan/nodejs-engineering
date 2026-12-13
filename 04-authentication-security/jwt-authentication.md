
# JWT Authentication

## Overview

JSON Web Token is a compact format for representing
claims between parties.

JWT is a token format, not a complete authentication
or session management architecture.

## JWT Structure

A typical signed JWT contains:

1. Header
2. Payload
3. Signature

The payload is generally encoded, not encrypted.

Sensitive information should not be placed in
an ordinary signed JWT.

## Common Claims

- sub: Subject
- iss: Issuer
- aud: Audience
- exp: Expiration
- iat: Issued at
- nbf: Not before
- jti: Token identifier

## Access Token

A credential used to access protected resources.

Access tokens should have appropriate expiration
and narrowly defined permissions.

## Refresh Token

A credential used to obtain new access tokens.

Refresh tokens require secure storage, revocation
and lifecycle management.

They do not have to be JWTs.

## Authentication Flow

1. User submits credentials over HTTPS.
2. Server validates credentials.
3. Server issues appropriate tokens or session.
4. Client requests a protected resource.
5. Server verifies the credential.
6. Server independently checks authorization.

## Token Validation

Validate:
- Signature
- Allowed signing algorithm
- Expiration
- Issuer
- Audience
- Required claims

Decoding a token is not equivalent to verifying it.

## Refresh Token Rotation

Replace refresh tokens during eligible refresh
operations.

Track token families and detect unexpected reuse
according to the authentication design.

## Logout and Revocation

JWT access tokens may remain valid until expiration
unless the system supports revocation checks.

Consider short-lived access tokens and revocable
refresh sessions.

## Password Security

Use appropriate password hashing algorithms,
such as Argon2id or bcrypt with suitable parameters.

Never store plaintext passwords.

## References

- https://www.rfc-editor.org/rfc/rfc7519
- https://www.rfc-editor.org/rfc/rfc8725
- https://cheatsheetseries.owasp.org/

[Back to Handbook](../README.md)

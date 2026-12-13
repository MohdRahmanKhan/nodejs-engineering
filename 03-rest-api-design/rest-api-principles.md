
# REST API Design Principles

## Overview

REST is an architectural style for distributed
systems based on resources and standardized interactions.

## REST Constraints

- Client-server separation
- Stateless communication
- Cacheability
- Uniform interface
- Layered system
- Optional code on demand

Many practical HTTP APIs implement only a subset
of these constraints.

## Resource-Oriented Design

Prefer resource-oriented endpoints.

Examples:
- GET /users
- GET /users/:id
- POST /users
- PATCH /users/:id
- DELETE /users/:id

## HTTP Methods

GET:
Retrieves a resource.

POST:
Submits data or creates a resource.

PUT:
Replaces or creates a resource at a known URI
according to the API contract.

PATCH:
Applies partial modifications.

DELETE:
Removes the association with a resource.

## HTTP Semantics

Safe methods are intended for read-only operations.

Idempotent methods have the same intended effect
when identical requests are repeated.

GET, PUT and DELETE are defined as idempotent.

POST and PATCH are not inherently idempotent.

## Response Design

- Use appropriate HTTP status codes.
- Return consistent resource representations.
- Document validation errors.
- Avoid exposing internal implementation details.

## API Documentation

OpenAPI can describe:
- Endpoints
- Request parameters
- Request bodies
- Response schemas
- Authentication requirements
- Error responses

## Best Practices

- Validate all external input.
- Use HTTPS.
- Enforce resource-level authorization.
- Support pagination for large collections.
- Document compatibility guarantees.

## References

- https://developer.mozilla.org/en-US/docs/Web/HTTP
- https://spec.openapis.org/

[Back to Handbook](../README.md)

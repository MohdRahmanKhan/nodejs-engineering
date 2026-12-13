
# Express.js Middleware

## Overview

Middleware functions participate in the Express
request-response lifecycle.

Middleware can inspect requests, modify context,
terminate responses or pass control to another handler.

## Middleware Types

### Application-Level Middleware

Applies to the application or selected paths.

### Router-Level Middleware

Applies to an Express Router.

### Built-In Middleware

Examples:
- express.json
- express.urlencoded
- express.static

### Third-Party Middleware

Examples:
- Helmet
- CORS
- Rate-limiting middleware

### Error-Handling Middleware

Receives error, request, response and next arguments.

## Common Middleware Responsibilities

- Request identification
- Authentication
- Authorization
- Input validation
- Request logging
- Rate limiting
- Security headers
- Error handling

## Middleware Execution Order

Middleware generally executes in registration order
when its route or path matches.

A typical request pipeline:

1. Request ID
2. Security headers
3. Request logging
4. Appropriate body parsing
5. Authentication
6. Authorization
7. Input validation
8. Route handler
9. Error handling

Actual ordering depends on application requirements.

## Common Mistakes

- Forgetting to call next or send a response.
- Sending multiple responses.
- Incorrect middleware ordering.
- Performing expensive synchronous work.
- Trusting unvalidated request properties.
- Applying authentication without resource authorization.

## Best Practices

- Keep middleware responsibilities focused.
- Avoid unnecessary global middleware.
- Configure request body size limits.
- Do not log sensitive request values.
- Test middleware independently.

## References

- https://expressjs.com/en/guide/using-middleware.html

[Back to Handbook](../README.md)

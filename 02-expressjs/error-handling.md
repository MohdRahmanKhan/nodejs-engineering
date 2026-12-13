
# Centralized Error Handling

## Overview

Centralized error handling provides consistent API
responses and simplifies application maintenance.

## Error Categories

### Operational Errors

Expected failures during normal operation.

Examples:
- Invalid input
- Resource not found
- Authentication failure
- Database timeout
- External service unavailable

### Programming Errors

Unexpected defects in application logic.

Examples:
- Undefined variable access
- Invalid assumptions
- Incorrect state transitions

## HTTP Error Responses

| Status | Meaning |
|---|---|
| 400 | Invalid request |
| 401 | Missing or invalid authentication |
| 403 | Insufficient permission |
| 404 | Resource not found |
| 409 | Resource conflict |
| 422 | Semantically invalid content |
| 429 | Too many requests |
| 500 | Unexpected server error |
| 503 | Service unavailable |

## Standard Error Structure

A consistent error response may include:

- Error code
- Safe user-facing message
- Request identifier
- Appropriate validation details

Internal stack traces should not be exposed
to production clients.

## Express Async Error Handling

Express 5 automatically forwards rejected Promises
from supported asynchronous route handlers.

Express 4 generally requires explicit forwarding
or an appropriate async wrapper.

## Process-Level Failures

Unhandled exceptions may leave application state
unreliable.

Use controlled shutdown and process supervision
rather than blindly continuing execution.

## Graceful Shutdown

- Stop accepting new requests.
- Allow suitable in-flight work to complete.
- Close database connections.
- Stop background consumers.
- Enforce a shutdown deadline.

## References

- https://expressjs.com/en/guide/error-handling.html
- https://nodejs.org/api/process.html

[Back to Handbook](../README.md)

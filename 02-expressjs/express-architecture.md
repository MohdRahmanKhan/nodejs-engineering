
# Express.js Application Architecture

## Overview

Express.js is a minimal web framework for Node.js.

It provides routing, middleware and HTTP request
and response abstractions.

## Request Lifecycle

Client Request
    -> HTTP Server
    -> Express Middleware
    -> Router
    -> Controller
    -> Service
    -> Data Access Layer
    -> HTTP Response

## Routing Layer

Responsibilities:
- Define HTTP endpoints.
- Associate endpoints with handlers.
- Apply route-specific middleware.

## Controller Layer

Responsibilities:
- Read validated request information.
- Invoke business services.
- Return appropriate HTTP responses.

Controllers should remain focused on HTTP concerns.

## Service Layer

Responsibilities:
- Business logic
- Workflow coordination
- Business validation
- Transaction boundaries
- External service integration

## Data Access Layer

Responsibilities:
- Database queries
- Persistence operations
- Data retrieval
- Query abstraction where useful

## MVC Architecture

Model:
Represents data and related domain behavior.

View:
Represents the presentation layer.

Controller:
Coordinates incoming requests and application responses.

REST API applications commonly adapt MVC without
traditional server-rendered views.

## Dependency Injection

Providing dependencies explicitly improves
testability and reduces tight coupling.

## Engineering Principles

- Keep controllers focused.
- Separate business logic from transport logic.
- Validate input at application boundaries.
- Centralize error handling.
- Organize modules according to business capabilities.

## References

- https://expressjs.com/en/guide/routing.html

[Back to Handbook](../README.md)

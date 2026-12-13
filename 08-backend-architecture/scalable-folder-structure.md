
# Scalable Node.js Application Structure

## Overview

Backend architecture should support maintainability,
testability, security and independent feature development.

## Feature-Based Directory Structure

src/
    app.js
    server.js
    config/
    modules/
        auth/
            auth.routes.js
            auth.controller.js
            auth.service.js
            auth.model.js
            auth.validation.js
        users/
        products/
        orders/
    shared/
        middleware/
        errors/
        utils/
        constants/
    infrastructure/
        database/
        cache/
        messaging/
        external-services/
    tests/

## Application Layer

Responsible for application initialization,
middleware registration and routing.

## Feature Modules

Organize related business functionality together.

A module may contain:
- Routes
- Controllers
- Services
- Models
- Validation
- Tests

## Infrastructure Layer

Manages external technical dependencies.

Examples:
- Database connections
- Cache clients
- Message brokers
- External service clients

## Shared Layer

Contains genuinely reusable functionality.

Avoid moving feature-specific logic into
generic shared utilities.

## Dependency Direction

Business logic should avoid unnecessary dependence
on HTTP transport or infrastructure details.

Explicit dependencies improve testability.

## Configuration Management

- Validate configuration during startup.
- Separate environment-specific settings.
- Keep secrets outside source control.
- Fail clearly when required configuration is missing.

## Best Practices

- Prefer cohesive feature modules.
- Avoid circular dependencies.
- Keep controllers focused.
- Separate business and persistence concerns.
- Add abstraction only when it provides value.

[Back to Handbook](../README.md)


# Monolith vs Microservices

## Monolithic Architecture

Application capabilities are deployed together
as one application unit.

Advantages:
- Simpler deployment
- Easier local development
- Straightforward transactions
- Reduced operational complexity

Limitations:
- Larger deployment scope
- Potential module coupling
- Less granular independent scaling

## Modular Monolith

A monolith with explicit internal module boundaries.

It provides many organizational benefits without
requiring distributed service infrastructure.

## Microservices

Application capabilities are divided into independently
deployable services with defined interfaces.

Advantages:
- Independent deployment
- Service-specific scaling
- Clear ownership boundaries
- Technology flexibility where justified

Limitations:
- Network failures
- Distributed data consistency
- Operational complexity
- Increased monitoring requirements

## Communication

Synchronous:
HTTP or gRPC.

Asynchronous:
Events and message queues.

## Distributed Data Management

Services should have clear ownership of their data.

Cross-service operations may require:
- Event-driven coordination
- Saga patterns
- Transactional outbox
- Compensating actions

## Saga Pattern

Coordinates a business workflow through local
transactions and appropriate compensating actions.

Compensation does not always perfectly reverse
an external business effect.

## Resilience Patterns

- Timeouts
- Circuit breakers
- Bounded retries
- Bulkheads
- Load shedding

## Decision Strategy

Choose architecture based on:
- Business boundaries
- Team structure
- Deployment requirements
- Scaling requirements
- Operational maturity
- Consistency requirements

A modular monolith is often a practical starting
point for a new application.

[Back to Handbook](../README.md)

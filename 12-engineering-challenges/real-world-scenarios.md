
# Real-World Backend Engineering Scenarios

## Overview

This document presents independent backend engineering
scenarios and general solution approaches.

These examples do not represent proprietary employer
implementations or verified production achievements.

---

## Scenario 1: Prevent Duplicate Reservations

### Problem

Multiple users attempt to reserve the same
limited resource simultaneously.

### Solution Approach

- Define the resource availability invariant.
- Validate requests on the server.
- Use atomic conditional updates or suitable
  transactional allocation.
- Apply unique constraints where appropriate.
- Support idempotent retries.
- Return conflict responses for unavailable resources.

### Important Consideration

A separate availability check followed by an
unprotected insert can introduce race conditions.

---

## Scenario 2: Prevent Duplicate Payments

### Problem

Network retries or repeated submissions may
create duplicate payment operations.

### Solution Approach

- Generate a stable operation identifier.
- Store an idempotency record durably.
- Use payment-provider idempotency support.
- Verify webhook authenticity.
- Deduplicate webhook events.
- Reconcile uncertain payment outcomes.

### Important Consideration

Frontend button disabling is not sufficient
to guarantee payment correctness.

---

## Scenario 3: Optimize a Slow API

### Problem

An API endpoint has increasing response latency.

### Solution Approach

- Measure P50, P95 and P99 latency.
- Inspect distributed traces.
- Analyze database query plans.
- Identify blocking JavaScript.
- Review external dependency latency.
- Apply targeted indexing or caching.
- Repeat load testing.

### Trade-off

Caching may improve latency while introducing
data freshness and invalidation complexity.

---

## Scenario 4: Process One Million Records

### Problem

A large data processing task exceeds memory
or HTTP request timeout limits.

### Solution Approach

- Move processing to background workers.
- Retrieve records incrementally.
- Use cursor-based traversal.
- Process controlled batches.
- Apply bounded concurrency.
- Persist progress checkpoints.
- Support safe retries.

### Important Consideration

Avoid loading all records into application memory.

---

## Scenario 5: Handle Authentication Expiration

### Problem

Multiple requests fail because an access token
has expired.

### Solution Approach

- Validate token expiration.
- Coordinate refresh operations.
- Rotate refresh credentials where appropriate.
- Prevent unsafe token reuse.
- Retry eligible requests.
- Revoke invalid sessions.

---

## Scenario 6: Design a Real-Time Tracking Service

### Problem

Connected clients require frequent location updates.

### Solution Approach

- Authenticate real-time connections.
- Authorize subscription membership.
- Validate incoming location updates.
- Control update frequency.
- Store suitable recent state.
- Broadcast updates to authorized clients.
- Reconcile missed events after reconnection.

### Privacy Consideration

Restrict access to location information and
apply appropriate retention policies.

---

## Scenario 7: Handle External API Failure

### Problem

An external dependency becomes slow or unavailable.

### Solution Approach

- Configure request deadlines.
- Retry eligible transient failures.
- Apply exponential backoff and jitter.
- Use circuit breakers where justified.
- Isolate dependency resource usage.
- Provide appropriate fallback behavior.
- Monitor failure rates.

### Important Consideration

Uncontrolled retries can amplify an outage.

---

## Scenario 8: Scale a High-Traffic API

### Problem

Application traffic exceeds current capacity.

### Solution Approach

- Establish workload measurements.
- Identify application and database bottlenecks.
- Optimize expensive operations.
- Introduce appropriate caching.
- Scale application instances horizontally.
- Configure load balancing.
- Monitor shared infrastructure limits.

---

## Scenario 9: Design Multi-Tenant Authorization

### Problem

Multiple organizations use a shared application.

### Solution Approach

- Define tenant ownership boundaries.
- Authenticate every protected request.
- Resolve authorized tenant membership.
- Scope database queries to the tenant.
- Enforce resource-level permissions.
- Audit sensitive operations.
- Test cross-tenant access attempts.

---

## Scenario 10: Handle Background Job Failures

### Problem

A worker crashes after partially processing a job.

### Solution Approach

- Use durable job storage.
- Define idempotent processing behavior.
- Persist business operation state.
- Acknowledge jobs after appropriate completion.
- Retry transient failures.
- Route exhausted jobs to a dead-letter destination.
- Provide reconciliation mechanisms.

---

## Scenario 11: Deploy Without Service Interruption

### Problem

A backend release must minimize user disruption.

### Solution Approach

- Use automated validation.
- Configure readiness checks.
- Apply rolling or blue-green deployment.
- Support graceful shutdown.
- Maintain schema compatibility.
- Monitor error and latency metrics.
- Define rollback conditions.

---

## Scenario 12: Maintain Database Consistency Across Services

### Problem

A business workflow spans multiple independent services.

### Solution Approach

- Define service data ownership.
- Use local transactions.
- Publish durable business events.
- Apply transactional outbox where suitable.
- Design idempotent consumers.
- Coordinate workflows using saga patterns.
- Handle compensation and reconciliation.

---

## Engineering Principles

- Correctness before optimization
- Security at trusted boundaries
- Explicit business invariants
- Controlled concurrency
- Measured performance
- Durable failure recovery
- Observable application behavior
- Maintainable architecture
- Meaningful automated testing

[Back to Handbook](../README.md)

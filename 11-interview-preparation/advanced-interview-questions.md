
# Advanced Node.js Interview Questions

## 1. What is Node.js?

Node.js is a JavaScript runtime built on V8.
It provides event-driven and asynchronous capabilities
for server-side and other applications.

## 2. Is Node.js single-threaded?

JavaScript normally executes on one main thread
per isolate, while the runtime also uses OS I/O,
worker threads and internal background threads.

## 3. What is Libuv?

Libuv provides event loop functionality,
asynchronous I/O and a worker thread pool.

## 4. Explain the event loop.

The event loop coordinates timers, I/O callbacks
and other asynchronous work through defined phases.

## 5. What is the difference between nextTick and setImmediate?

nextTick schedules work in a special Node.js queue.

setImmediate schedules work for the check phase
of the event loop.

## 6. What are Worker Threads?

Worker Threads enable JavaScript execution on
additional threads and are useful for suitable
CPU-intensive workloads.

## 7. Worker Threads vs Cluster?

Worker Threads execute within the same process
and can explicitly share memory.

Cluster uses separate processes with separate
memory and JavaScript isolates.

## 8. What is a Buffer?

A Buffer represents a sequence of bytes used
for binary data processing.

## 9. What are streams?

Streams process data incrementally rather than
loading entire data sets into memory.

## 10. What is backpressure?

Backpressure occurs when data production exceeds
the consumer's processing capacity.

## 11. What is Express middleware?

Middleware participates in the request-response
lifecycle and can process, reject or forward requests.

## 12. How do you handle errors in Express?

Use centralized error-handling middleware and
appropriate asynchronous error propagation.

## 13. What is REST?

REST is a resource-oriented architectural style
with constraints including stateless communication,
cacheability and a uniform interface.

## 14. What is idempotency?

Repeating an identical operation produces no
additional intended effects.

## 15. PUT vs PATCH?

PUT represents replacement or creation at a known URI.

PATCH applies partial modifications according
to the API contract.

## 16. What is JWT?

JWT is a compact token format representing claims.

A signed JWT provides integrity but does not
automatically provide confidentiality.

## 17. Authentication vs Authorization?

Authentication establishes identity.

Authorization determines permitted actions.

## 18. How do you secure passwords?

Use suitable password hashing algorithms such
as Argon2id or bcrypt with appropriate parameters.

## 19. What is RBAC?

RBAC associates permissions with roles and
assigns roles to users.

Resource-level checks may also be required.

## 20. What is rate limiting?

Rate limiting controls the number of permitted
operations within a defined policy or time window.

## 21. How do MongoDB indexes work?

Indexes maintain searchable structures that help
MongoDB locate and sort matching documents efficiently.

## 22. What is a compound index?

An index containing multiple fields whose order
affects supported query patterns.

## 23. What is aggregation?

Aggregation processes documents through stages
for filtering, transformation, grouping and analysis.

## 24. What is the N+1 query problem?

An initial query triggers additional queries
for individual returned records.

Batching, suitable joins or data modeling
can reduce unnecessary database requests.

## 25. What is a database transaction?

A transaction coordinates operations according
to the database's atomicity and isolation guarantees.

## 26. What is a race condition?

A race condition occurs when an operation's
outcome depends on concurrent execution timing.

## 27. How do you prevent duplicate reservations?

Enforce business invariants using appropriate
atomic updates, unique constraints, transactions
and idempotency mechanisms.

## 28. What is Redis?

Redis is an in-memory data store commonly used
for caching, counters and coordination.

## 29. What is cache invalidation?

Removing or refreshing cached data when its
authoritative source changes.

## 30. What is a cache stampede?

Many requests simultaneously regenerate the same
expired or missing cache entry.

## 31. What is Socket.IO?

A real-time communication library providing
event-based communication and additional
connection management capabilities.

## 32. What is a message queue?

A mechanism for asynchronous communication
between producers and consumers.

## 33. What is a dead-letter queue?

A destination for messages that cannot be
processed successfully under the configured policy.

## 34. Monolith vs Microservices?

A monolith is deployed as one application unit.

Microservices are independently deployable
services with explicit communication boundaries.

## 35. What is a circuit breaker?

A resilience pattern that temporarily prevents
calls to a failing dependency.

## 36. How do you scale Node.js applications?

Use efficient application logic, database
optimization, caching and horizontal scaling
according to measured bottlenecks.

## 37. What is Docker?

A platform for packaging and running applications
using container images.

## 38. What is CI/CD?

CI automates integration and validation.

Continuous delivery or deployment automates
appropriate release processes.

## 39. How do you debug a slow production API?

Inspect latency metrics, traces, logs, query plans,
resource utilization and external dependencies.

Apply targeted improvements and measure again.

## 40. How do you handle millions of records?

Use appropriate indexes, cursor pagination,
streaming, controlled batching, background jobs
and workload-specific storage strategies.

[Back to Handbook](../README.md)

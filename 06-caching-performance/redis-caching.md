
# Redis Caching Strategies

## Overview

Redis is an in-memory data store commonly used
for caching, counters, coordination and messaging.

## Common Data Structures

- Strings
- Hashes
- Lists
- Sets
- Sorted sets
- Streams

## Cache-Aside Pattern

1. Application checks the cache.
2. On a cache hit, return cached data.
3. On a cache miss, query the database.
4. Store the result with an appropriate TTL.
5. Return the result.

## Write-Through Pattern

Writes update the authoritative data store and
cache through a coordinated write path.

## Write-Behind Pattern

Writes are initially accepted into an intermediate
layer and persisted asynchronously.

This requires careful durability and failure handling.

## Cache Invalidation

Cached data must be refreshed or removed when
the authoritative data changes.

Strategies:
- TTL expiration
- Explicit invalidation
- Versioned keys
- Event-driven invalidation

## Cache Stampede

Many requests attempt to regenerate the same
expired cache entry simultaneously.

Mitigation:
- Request coalescing
- Controlled locking
- Staggered expiration
- Stale-while-revalidate where appropriate

## Cache Penetration

Repeated requests for nonexistent resources
can bypass the cache.

Mitigation:
- Short-lived negative caching
- Input validation
- Rate limiting

## Redis Use Cases

- Frequently accessed public data
- Session storage
- Rate-limit counters
- Temporary verification state
- Background job infrastructure

## Distributed Locks

Distributed locking requires careful consideration
of expiration, ownership, failures and consistency.

Do not use a simple Redis lock as the sole guarantee
for critical financial or inventory correctness.

## Best Practices

- Define cache freshness requirements.
- Use appropriate TTL values.
- Monitor hit ratio and memory usage.
- Handle Redis failures.
- Prevent sensitive data leakage.

## References

- https://redis.io/docs/

[Back to Handbook](../README.md)

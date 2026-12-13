
# Asynchronous Programming in Node.js

## Overview

Asynchronous programming allows an application to
continue handling work while waiting for external
operations to complete.

## Callbacks

Callbacks are functions invoked when an operation
completes.

Node.js commonly uses error-first callbacks.

Limitations:
- Deep nesting
- Complex error propagation
- Reduced readability

## Promises

A Promise represents the eventual completion
or failure of an asynchronous operation.

Promise states:
- Pending
- Fulfilled
- Rejected

## Async and Await

Async functions return Promises.

Await pauses the current async function until
the awaited value settles.

It does not block the entire JavaScript thread
while waiting for asynchronous I/O.

## Promise Combinators

### Promise.all

Waits for all input Promises to fulfill.

Rejects when an input rejects.

It does not automatically cancel remaining operations.

### Promise.allSettled

Returns the outcome of every input Promise.

Useful when partial failures are acceptable.

### Promise.race

Settles according to the first settled input.

### Promise.any

Fulfills when the first input fulfills.

Rejects with AggregateError when all inputs reject.

## Sequential vs Concurrent Execution

Sequential execution is appropriate when operations
depend on previous results.

Concurrent execution is appropriate when independent
operations can safely overlap.

## Concurrency Limiting

Unbounded concurrent requests can overload databases,
external services and memory.

Use bounded concurrency and appropriate batching.

## Cancellation

AbortController can signal cancellation to APIs
that support AbortSignal.

Not every asynchronous operation supports cancellation.

## Error Handling

- Handle rejected Promises.
- Use try/catch with awaited operations.
- Define timeout behavior.
- Avoid silently swallowing failures.
- Retry only suitable transient errors.

## Engineering Considerations

Concurrency improves throughput for independent
I/O operations but does not guarantee faster
execution for CPU-intensive tasks.

## References

- https://nodejs.org/en/learn/asynchronous-work
- https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise

[Back to Handbook](../README.md)


# Node.js Event Loop

## Overview

The event loop enables Node.js to coordinate asynchronous
operations while JavaScript normally executes on a
single main thread.

## Event Loop Phases

### Timers

Executes eligible callbacks scheduled using
setTimeout and setInterval.

Timer delays represent minimum thresholds,
not guaranteed execution times.

### Pending Callbacks

Executes certain deferred system-level I/O callbacks.

### Idle and Prepare

Internal phases used by Node.js and Libuv.

### Poll

Retrieves new I/O events and executes relevant
I/O callbacks.

### Check

Executes callbacks scheduled through setImmediate.

### Close Callbacks

Executes certain close-related callbacks.

## Microtasks

Promise callbacks and queueMicrotask use
the JavaScript microtask queue.

process.nextTick uses a separate Node.js queue.

In ordinary CommonJS execution, nextTick callbacks
are generally processed before Promise microtasks.

Execution context, including ES module evaluation,
can affect the observed ordering.

## setTimeout vs setImmediate

setTimeout schedules a callback after a minimum delay.

setImmediate schedules a callback for the check phase.

Their relative execution order depends on context.

Inside many I/O callbacks, setImmediate executes
before a newly scheduled zero-delay timer.

## Event Loop Blocking

Long-running synchronous JavaScript prevents the
event loop from processing other callbacks.

Common causes:
- Large synchronous loops
- Expensive JSON processing
- Synchronous file operations
- CPU-intensive calculations

## Event Loop Starvation

Excessive recursive nextTick or microtask scheduling
can delay other asynchronous operations.

## Optimization Strategies

- Prefer asynchronous I/O.
- Limit synchronous processing.
- Use Worker Threads for suitable CPU-intensive work.
- Process large workloads in controlled batches.
- Monitor event loop delay.

## Monitoring

Node.js perf_hooks provides tools such as
monitorEventLoopDelay and eventLoopUtilization.

## Version Considerations

Event loop implementation details can change between
Node.js and Libuv versions.

## References

- https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick
- https://nodejs.org/api/perf_hooks.html

[Back to Handbook](../README.md)

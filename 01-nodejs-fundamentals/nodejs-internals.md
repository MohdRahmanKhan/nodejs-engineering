
# Node.js Internals

## Overview

Node.js is an open-source, cross-platform JavaScript
runtime built on the V8 JavaScript engine.

It enables JavaScript execution outside the browser
and is widely used for backend services, REST APIs,
real-time applications and command-line tools.

## Core Architecture

### V8 Engine

V8 compiles and executes JavaScript.

Responsibilities:
- JavaScript parsing
- Machine code generation
- Runtime optimization
- Memory allocation
- Garbage collection

### Libuv

Libuv provides asynchronous I/O capabilities,
event loop management and a worker thread pool.

It handles operations such as:
- File system operations
- Network event notification
- Selected DNS operations
- Timers
- Selected cryptographic operations

### Event Loop

The event loop coordinates asynchronous callbacks
and allows Node.js to handle multiple concurrent
operations without creating a JavaScript thread
for every request.

### Thread Pool

Libuv uses a thread pool for operations that cannot
be efficiently handled through non-blocking OS facilities.

The default thread pool size is four.

UV_THREADPOOL_SIZE can configure the pool size
before the runtime initializes it.

## Is Node.js Single-Threaded?

JavaScript normally executes on one main thread
per Node.js isolate.

However, Node.js also uses:
- Operating system asynchronous I/O
- Libuv worker threads
- Worker Threads
- Multiple processes

Therefore, the entire Node.js runtime is not
strictly single-threaded.

## Worker Threads

Worker Threads allow JavaScript execution on
additional threads.

Suitable for:
- CPU-intensive calculations
- Data processing
- Complex transformations

They are generally unnecessary for ordinary
asynchronous network I/O.

## Process and Cluster

Multiple Node.js processes can distribute application
work across CPU cores.

Each process normally has its own memory and V8 isolate.

Shared application state should be managed through
appropriate external storage or communication.

## Memory Management

V8 manages JavaScript memory through garbage collection.

Common memory leak causes:
- Unremoved event listeners
- Unbounded caches
- Retained object references
- Unmanaged timers
- Large in-memory collections

## Engineering Considerations

Node.js is particularly suitable for I/O-intensive
applications.

CPU-intensive workloads should be isolated when
they would otherwise block the event loop.

## References

- https://nodejs.org/en/learn
- https://nodejs.org/api/worker_threads.html
- https://docs.libuv.org/

[Back to Handbook](../README.md)

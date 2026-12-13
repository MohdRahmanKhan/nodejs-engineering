
# Streams and Buffers

## Buffer

A Buffer represents a sequence of bytes.

Common applications:
- Binary data processing
- File handling
- Network communication
- Encoding and decoding

Prefer Buffer.alloc when zero-initialized memory
is required.

Buffer.allocUnsafe requires careful initialization
before its contents are exposed.

## Streams

Streams process data incrementally rather than
requiring an entire data set in memory.

## Stream Types

### Readable

Produces data.

Examples:
- File read stream
- Incoming HTTP request

### Writable

Consumes data.

Examples:
- File write stream
- HTTP response

### Duplex

Supports both reading and writing.

Example:
- Network socket

### Transform

Processes input and produces transformed output.

Examples:
- Compression
- Encryption
- Data transformation

## Backpressure

Backpressure occurs when a producer generates data
faster than a consumer can process it.

Ignoring backpressure can increase memory usage
and reduce application reliability.

## Pipeline

The stream pipeline API connects streams and
coordinates completion and error handling.

## Practical Applications

- Large file uploads
- Video delivery
- CSV processing
- Data export
- Compression
- Large HTTP responses

## Best Practices

- Avoid loading large files entirely into memory.
- Handle stream errors.
- Respect backpressure.
- Validate uploaded file size and type.
- Clean up resources after failures.

## References

- https://nodejs.org/api/stream.html
- https://nodejs.org/api/buffer.html

[Back to Handbook](../README.md)

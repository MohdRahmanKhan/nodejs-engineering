
# Message Queues and Background Jobs

## Overview

Message queues decouple producers from consumers
and support asynchronous processing.

## Core Components

Producer:
Publishes a message or job.

Broker:
Stores or routes messages.

Consumer:
Processes messages.

Acknowledgement:
Indicates a processing outcome.

## Common Technologies

- BullMQ
- RabbitMQ
- Apache Kafka
- Amazon SQS

These technologies have different messaging,
persistence and delivery models.

## Common Applications

- Email delivery
- Notification processing
- Report generation
- Image processing
- Webhook processing
- Data synchronization

## Delivery Semantics

### At Most Once

Messages may be lost but are not intentionally retried.

### At Least Once

Messages may be delivered more than once.

Consumers should be idempotent.

### Exactly Once

Requires carefully defined guarantees and scope.

Broker-level guarantees do not automatically
provide exactly-once external business effects.

## Retry Strategy

- Retry transient failures.
- Use exponential backoff.
- Add jitter.
- Limit retry attempts.
- Avoid retrying permanent validation failures.

## Dead-Letter Queue

Stores messages that cannot be successfully
processed within the configured retry policy.

## Transactional Outbox

Store a business update and an outgoing event
record in the same database transaction.

A separate process publishes the event.

Consumers must still handle possible duplicates.

## Best Practices

- Design idempotent consumers.
- Monitor queue depth and processing latency.
- Control consumer concurrency.
- Handle poison messages.
- Protect sensitive message content.

## References

- https://docs.bullmq.io/
- https://www.rabbitmq.com/docs/
- https://kafka.apache.org/documentation/

[Back to Handbook](../README.md)

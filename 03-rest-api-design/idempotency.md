
# API Idempotency

## Overview

Idempotency ensures that repeating an identical
operation does not create additional intended effects.

It is especially important when network failures
leave clients uncertain about request completion.

## Common Applications

- Payment processing
- Order creation
- Reservation creation
- Webhook processing
- Background job execution

## Idempotency Keys

A client can send a unique identifier associated
with a logical operation.

The server associates the key with the request
and its processing outcome.

## General Processing Flow

1. Authenticate the caller.
2. Validate the request and idempotency key.
3. Atomically claim or retrieve the operation record.
4. Verify that repeated requests match the original.
5. Execute the business operation.
6. Persist the outcome consistently.
7. Return the existing outcome for valid retries.

## Concurrent Requests

Two requests may arrive with the same key
at approximately the same time.

A simple check followed by an insert is insufficient.

Use atomic claims, unique constraints or appropriate
transactional coordination.

## Request Fingerprinting

Associate the key with relevant request parameters.

Reject conflicting reuse of the same key.

## External Side Effects

Database transactions alone cannot guarantee
exactly-once effects in external systems.

Use provider-supported idempotency, durable state
transitions and reconciliation where appropriate.

## Key Expiration

Retention should reflect expected retry windows
and business requirements.

## Best Practices

- Scope keys to the caller and operation.
- Define in-progress behavior.
- Store results durably.
- Handle uncertain outcomes.
- Test concurrent retries.

[Back to Handbook](../README.md)

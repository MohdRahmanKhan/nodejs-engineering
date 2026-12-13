
# WebSocket and Socket.IO

## WebSocket

WebSocket provides persistent, bidirectional
communication between a client and server.

## Socket.IO

Socket.IO is a real-time communication library
with its own protocol and additional capabilities.

It is not directly compatible with a plain
WebSocket client.

## Socket.IO Features

- Event-based communication
- Automatic reconnection
- Rooms
- Namespaces
- Acknowledgements
- Transport fallback

## Common Applications

- Chat applications
- Live tracking
- Real-time dashboards
- Collaborative applications
- Status notifications

## Rooms

Rooms group connected sockets for targeted
event broadcasting.

Room membership must be authorized by the server.

## Connection Authentication

Validate credentials during connection establishment.

Sensitive events must also enforce appropriate
authorization.

## Delivery Guarantees

Socket.IO preserves message ordering.

Default arrival guarantees are generally at most once.

Reliable delivery may require:
- Event identifiers
- Acknowledgements
- Persistence
- Retry handling
- Deduplication

## Horizontal Scaling

Multiple Socket.IO instances may require a
compatible adapter for cross-instance broadcasting.

Redis adapters can support this coordination.

Sticky sessions are typically required when
HTTP long-polling is enabled across instances.

## Reliability Considerations

- Handle disconnections.
- Reconcile missed events.
- Prevent duplicate processing.
- Limit event payload sizes.
- Monitor connection counts.

## References

- https://socket.io/docs/v4/
- https://developer.mozilla.org/en-US/docs/Web/API/WebSocket

[Back to Handbook](../README.md)

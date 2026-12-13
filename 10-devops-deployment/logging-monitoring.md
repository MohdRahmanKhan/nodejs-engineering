
# Backend Logging and Observability

## Overview

Observability helps engineers understand application
behavior through logs, metrics and traces.

## Structured Logging

Structured logs use consistent fields.

Useful fields:
- Timestamp
- Log level
- Service name
- Request identifier
- Operation name
- Duration
- Safe error code

## Log Levels

- Debug
- Info
- Warn
- Error
- Fatal

## Logging Libraries

- Pino
- Winston

## Metrics

Important backend metrics:
- Request rate
- Error rate
- Response latency
- CPU usage
- Memory usage
- Event loop delay
- Database connection usage
- Queue depth

## Distributed Tracing

Traces represent the path of an operation
across application components.

Useful for:
- Identifying slow dependencies
- Understanding service interactions
- Diagnosing distributed failures

## OpenTelemetry

Provides standardized instrumentation and
telemetry collection capabilities.

## Health Checks

Liveness:
Indicates whether a process should continue running.

Readiness:
Indicates whether an instance can accept traffic.

## SLI, SLO and SLA

SLI:
A measured service-level indicator.

SLO:
A target for a service-level indicator.

SLA:
A formal service-level agreement.

## Alerting

Alerts should identify actionable conditions
rather than every minor metric fluctuation.

## Incident Response

1. Detect the issue.
2. Assess user impact.
3. Stabilize the service.
4. Identify the cause.
5. Implement corrective actions.
6. Document lessons learned.

## Security and Privacy

Avoid logging credentials, tokens, OTP values
or unnecessary personal information.

## References

- https://opentelemetry.io/docs/
- https://prometheus.io/docs/

[Back to Handbook](../README.md)

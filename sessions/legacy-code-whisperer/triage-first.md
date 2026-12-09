# Triage First - Observability & Resilience

## 1. Triage

Triage is the process of assessing incidents, identifying their impact and likely cause, prioritizing issues, and coordinating investigation and recovery.

## 2. Logs

Logs are timestamped records of events occurring inside an application.

Good logs should be:
- Structured (preferably JSON).
- Context-rich.
- Consistently formatted.
- Searchable using fields such as timestamp, level, service, trace ID, and error code.

Log levels:
- INFO: Normal activity.
- WARN: Potential problem.
- ERROR: Failed operation.

Avoid excessive logging and never expose sensitive information.

## 3. Distributed Tracing

Distributed tracing follows a request across multiple services.

- Trace: Complete journey of a request.
- Span: Individual operation within a trace.
- Trace ID: Connects related spans and logs.
- Latency: Time taken to complete an operation.

Useful for identifying service failures and performance bottlenecks.

Tools: OpenTelemetry, Jaeger, Datadog.

## 4. Circuit Breaker

A resilience pattern that temporarily blocks requests to an unhealthy dependency to prevent cascading failures.

Three states:
- Closed: Requests allowed.
- Open: Requests blocked.
- Half-open: Limited trial requests check recovery.

Important: Circuit breakers protect the caller; they do not fix the failing dependency. Use timeouts as well.

## 5. Bulkheads

A resilience pattern that isolates resources so one failing or overloaded component cannot affect the entire application.

Techniques:
- Separate thread pools.
- Rate limiting.
- Resource quotas.

Important: Bulkheads reduce the blast radius of failures.

## 6. Important Concepts

- Cascading Failure: One failure causes other parts of the system to fail.
- Fallback: Alternative response when the primary operation fails.
- Graceful Degradation: Essential functionality remains available despite partial failures.
- Blast Radius: How much of the system a failure affects.
- Observability: Ability to understand a system's internal state from its outputs, such as logs, metrics, and traces.

## Core Principle

Observe failures using logs and traces. Contain failures using circuit breakers and bulkheads. Design systems so that failures remain isolated and recover safely.
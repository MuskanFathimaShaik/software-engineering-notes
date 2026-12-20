# Observability

## 1. What is Observability?

Observability helps engineers understand what is happening inside an application by analyzing its metrics, logs and traces.

**Goal:** Detect production issues, identify their causes and resolve them quickly.

## 2. Three Golden Signals

1. **Latency:** How long requests take.
   - p95: 95% of requests complete within this duration.
   - p99: 99% of requests complete within this duration.

2. **Errors:** How many requests fail.
   - Monitor error percentage and common error reasons.

3. **Saturation:** How busy system resources are.
   - Monitor CPU, memory, database load and queue delays.

## 3. Distributed Tracing

Tracks a request across multiple services.

- **Trace ID:** Unique identifier for tracking one request.
- **Spans:** Individual operations within a request, such as API calls and database queries.
- **Attributes:** Additional context such as endpoint, tenant ID, operation name and error reason.

## 4. Structured Logs

Logs record application events.

Use structured JSON logs containing:

- trace_id
- user_id
- resource_id
- action
- result
- duration_ms

Avoid logging personally identifiable information (PII).

## 5. Link Metrics to Traces

Connect dashboard metrics to relevant traces.

This allows engineers to click a latency spike and directly investigate the slow requests.

## 6. Service Dashboard

Create one dashboard per important service.

Include:

- Request rate.
- Error rate.
- p95 latency.
- Dependency latency and errors.
- Top slow traces.

Add a short explanation of what each dashboard panel answers.

## 7. Observability in Action

When checkout becomes slow:

1. Check the dashboard.
2. Identify increased latency.
3. Open distributed traces.
4. Find the slow database query.
5. Check database resource usage.
6. Apply a temporary fix using a feature flag.
7. Create a follow-up task for the permanent fix.

## 8. John Quest

- Add middleware to generate or propagate trace IDs.
- Emit one structured log per request.
- Measure request duration.
- Build a dashboard with six widgets.
- Link slow traces to the tracing system.
- Add the dashboard to the service README and team channel.
- Write a one-page dashboard usage guide.

**Tool:** Datadog provides metrics, logs, traces, dashboards and alerts in one platform.

## Key Takeaway

Observability helps engineers understand system health, detect problems and find root causes quickly using latency, errors, saturation, distributed tracing and structured logs.

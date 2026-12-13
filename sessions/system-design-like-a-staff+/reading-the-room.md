# Reading the Room

## 1. Core Concept

A Staff+ engineer translates vague product expectations into measurable engineering targets and uses them to make architecture decisions.

Example:

- Vague requirement: "Search results should be fast."
- Measurable target: "99% of search requests should complete within 500 ms over a rolling 30-day period."

## 2. SLI, SLO and Error Budget

| Term | Meaning | Example |
|---|---|---|
| SLI (Service Level Indicator) | What we measure | Search response time |
| SLO (Service Level Objective) | The target we want to achieve | 99% of searches complete within 500 ms |
| Error Budget | Acceptable amount of failure under the SLO | Remaining failure allowance |

**Measurement window:** The period over which an SLO is evaluated, such as 30 days.

## 3. Error Budget Management

An error budget helps teams balance feature development and system reliability.

- Healthy budget: Continue normal development and releases.
- Budget burning quickly: Investigate reliability issues.
- Budget exhausted: Prioritize reliability improvements and consider pausing risky releases.

**Burn Rate:** How quickly the error budget is being consumed.

- Fast burn: Rapidly consuming the budget; requires immediate attention.
- Slow burn: Gradual consumption; investigate and address the issue.

## 4. Writing a Good SLO

A useful SLO should define:

1. SLI: What is being measured?
2. SLO target: What percentage or threshold must be achieved?
3. Measurement window: Over what period?
4. Measurement method: Where does the data come from?
5. Alerting: When should the team be notified?
6. Dashboard: Where can the team monitor performance?

Example:

"99% of search requests should return successfully within 500 ms over a rolling 30-day period."

In production, availability and latency are often defined as separate SLOs.

## 5. SLOs and Architecture Trade-offs

Architecture should match business requirements.

| Concept | When it is useful |
|---|---|
| Strong consistency | Payments, account balances, authentication |
| Eventual consistency | Likes, follower counts, analytics |
| Replication | Improves durability and availability, but can introduce write latency |
| Caching | Serves frequently accessed data closer to users |
| Queues | Background processing, retries, reliable task delivery |
| Streams | Ordered events, event replay, analytics |

### Latency and Percentiles

- p50: Median response time.
- p95: 95% of requests complete within this time.
- p99: 99% of requests complete within this time.

Tail latency (p99/p999) matters because a small percentage of very slow requests can affect many users at scale.

## 6. Practical Example: Payment System

Product expectation: "Payments should be fast and reliable."

Engineering approach:

1. Define payment success rate and response-time SLIs.
2. Set measurable SLO targets.
3. Monitor actual performance.
4. Alert when the error budget burns too quickly.
5. Investigate failures and improve reliability.
6. Make architecture decisions based on payment correctness and performance requirements.

## 7. Key Takeaways

- Convert vague business expectations into measurable targets.
- SLOs help teams understand and manage reliability.
- Error budgets balance feature releases with reliability work.
- Architecture decisions should be driven by business requirements.
- Monitor actual performance instead of relying on assumptions.

**Core Principle:**

Understand what users expect, define how to measure it, and choose the architecture that meets those expectations.
# Goldilocks Designs

## 1. Core Concept

The Goldilocks principle in system design means finding the right balance between under-engineering and over-engineering.

- **Under-engineering:** Building a system that is too simple to handle actual requirements.
- **Over-engineering:** Adding unnecessary complexity, infrastructure, and maintenance costs.

**Goal:** Build what the business needs today and introduce complexity only when real requirements justify it.

## 2. Notification Platform - Four Stages of Evolution

Example: An application sends notifications through Email, SMS, and Push.

### V1 - Keep It Simple

**Architecture:** Database + Background Worker

- Store notification jobs in a database table.
- A background worker periodically checks for pending notifications.
- Worker sends notifications and marks jobs as completed.

**Advantages:**
- Easy to build.
- Low infrastructure cost.
- Quick to launch.

**Limitations:**
- Failed notifications may be lost without retries.
- Frequent database polling creates additional load.
- Limited visibility into failures.

**When to use:** Prototypes, MVPs, and low-volume applications.

### V2 - Add Reliability

**Architecture:** Message Queue + Workers + Retries

- Application pushes notification jobs into a message queue.
- Workers consume and process jobs.
- Failed jobs can be retried.
- Add more workers to handle increased traffic.

**Advantages:**
- Better reliability.
- Handles traffic spikes.
- Separates job creation from job processing.

**Limitations:**
- Additional infrastructure.
- Queue monitoring and maintenance.
- Requires retry and dead-letter queue handling.

**When to use:** When reliability becomes important or the V1 approach struggles with traffic and failures.

### V3 - Optimize Performance

**Architecture:** Message Queue + Workers + Redis + CDN

- Redis caches frequently accessed metadata, such as user preferences and templates.
- CDN serves static assets closer to users.
- Reduces repeated database queries and improves performance.

**Advantages:**
- Faster data access.
- Reduced database load.
- Better performance under high traffic.

**Limitations:**
- Cache invalidation complexity.
- Cached data can become stale.
- Additional infrastructure and monitoring.

**When to use:** When reliability is established but actual performance or database-load problems appear.

### V4 - Global Scale

**Architecture:** Multi-region infrastructure + Replication + Regional Workers

- Deploy infrastructure across multiple geographical regions.
- Replicate databases and queues.
- Run workers closer to users.
- Route traffic to suitable regions.
- Configure failover for regional outages.

**Advantages:**
- Better regional availability.
- Lower geographical latency.
- Protection against regional failures.

**Limitations:**
- High infrastructure costs.
- Complex replication and consistency management.
- More operational overhead.

**When to use:** Large global products with strict availability and performance requirements.

## 3. Comparison of Four Versions

| Version | Focus | Key Additions |
|---|---|---|
| V1 | Simplicity | Database + Worker |
| V2 | Reliability | Queue + Retries |
| V3 | Performance | Redis + CDN |
| V4 | Global Scale | Multi-region + Replication |

Each stage solves a different problem. The next stage should be introduced only when the current architecture cannot adequately meet the requirements.

## 4. Important Terminology

- **Message Queue:** Stores jobs until workers process them.
- **Retry:** Attempts a failed operation again.
- **Exponential Backoff:** Gradually increases the delay between retry attempts.
- **Dead-Letter Queue (DLQ):** Stores messages that could not be processed successfully after configured attempts.
- **Redis:** An in-memory data store commonly used for caching.
- **CDN:** Delivers static content through geographically distributed servers.
- **Replication:** Maintains copies of data across multiple systems or locations.
- **Failover:** Switches to another system when the primary system fails.

## 5. Staff+ Engineering Mindset

A Staff+ engineer should consider:

- Current business requirements.
- Expected traffic and growth.
- Reliability and performance needs.
- Infrastructure and maintenance costs.
- Development speed and operational complexity.

Example:

Instead of introducing multiple regions and complex infrastructure immediately, start with a simpler architecture. Introduce queues when reliability requires them, caching when performance requires it, and multi-region infrastructure when global availability justifies it.

Architecture decisions should be documented with their reasoning and trade-offs.

## 6. Key Takeaways

- Avoid both under-engineering and over-engineering.
- Start with the simplest architecture that meets current requirements.
- Introduce new infrastructure to solve actual problems, not hypothetical ones.
- Every additional architectural component adds complexity and maintenance cost.
- Design for sensible future growth without implementing everything upfront.

**Core Principle:**

Build just enough for today's needs. Let the system earn its complexity as the business grows.
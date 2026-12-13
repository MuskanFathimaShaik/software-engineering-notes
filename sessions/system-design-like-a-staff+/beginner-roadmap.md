# System Design - Beginner Roadmap

System Design can be learned in five stages, progressing from basic application architecture to scalable, distributed, and reliable systems.

## Stage 1: Core Building Blocks

Understand the fundamental components of an application and how they communicate.

- **Client–Server Architecture:** Client sends requests; server processes them and returns responses.
- **HTTP:** Protocol used for communication between clients and servers.
- **APIs:** Interfaces that allow software components to communicate.
- **Databases:** Persist and retrieve application data.
- **Request Lifecycle:** Understand the journey from browser → backend → database → backend → browser.

Important concepts:
- HTTP methods and status codes.
- Request and response headers/bodies.
- REST APIs.
- CRUD operations.
- Primary keys, foreign keys, indexes, and transactions.

## Stage 2: Data and Performance

Learn how to improve application performance and handle increasing workloads.

- **Caching:** Temporarily store frequently accessed data to reduce repeated work.
- **Redis:** In-memory data store commonly used for caching.
- **CDN:** Distributes and serves content closer to users.
- **Message Queues:** Handle asynchronous background jobs.
- **Consistency:** Understand how and when data updates become visible across systems.

Important concepts:
- Strong consistency vs eventual consistency.
- Latency and throughput.
- Data durability.
- Performance vs correctness vs cost.

Technologies: Redis, RabbitMQ, Amazon SQS.

## Stage 3: Distributed Systems

Understand how multiple computers or services work together.

- **Partitioning:** Dividing data into smaller parts.
- **Sharding:** Distributing partitions across database instances.
- **Replication:** Maintaining copies of data across multiple instances.
- **Multi-region architecture:** Running infrastructure across geographical regions.
- **Failover:** Switching to a healthy alternative when the primary system fails.

Important concepts:
- Network failures.
- Replication lag.
- Data consistency.
- Service communication.
- Distributed system trade-offs.

## Stage 4: Reliability and Scale

Design systems that remain reliable and handle failures gracefully.

- **Monitoring:** Track system health and performance.
- **Observability:** Understand internal system behavior using logs, metrics, and traces.
- **SLO (Service Level Objective):** Measurable reliability target.
- **Error Budget:** Permitted unreliability within an SLO.
- **CAP Theorem:** Explains consistency and availability trade-offs during network partitions.
- **Graceful Degradation:** Maintain essential functionality when some components fail.

Related concepts:
- Timeouts.
- Retries and backoff.
- Circuit breakers.
- Bulkheads.
- Fallback mechanisms.

Tools: Prometheus, Grafana, Datadog, OpenTelemetry.

## Stage 5: Beyond the Basics

Develop skills for building secure, resilient, and adaptable systems.

### Observability and Resilience
- Distributed tracing.
- Failure detection.
- Fault tolerance.
- Recovery strategies.

### Security
- Authentication.
- Authorization.
- Encryption.
- Secrets management.
- Identity management.
- RBAC.

### Infrastructure Optimization
- Autoscaling.
- Right-sizing.
- Load balancing.
- Infrastructure cost optimization.

### Designing for Change
- **Feature Flags:** Enable or disable functionality through configuration.
- **A/B Testing:** Compare different feature versions with user groups.
- **Strangler Fig Pattern:** Gradually replace legacy functionality while the old system continues operating.

## Important Terminology

| Term | Meaning |
|---|---|
| Latency | Time taken to complete a request |
| Throughput | Number of requests or operations handled per unit of time |
| Caching | Temporarily storing data for faster access |
| Message Queue | Mechanism for asynchronous communication and job processing |
| Sharding | Distributing data across multiple database instances |
| Replication | Maintaining copies of data |
| Failover | Switching to an alternative when a component fails |
| SLO | Measurable reliability target |
| Error Budget | Permitted unreliability under an SLO |
| Graceful Degradation | Preserving essential functionality during partial failure |
| Autoscaling | Automatically adjusting infrastructure capacity |
| Strangler Fig Pattern | Incrementally replacing legacy functionality |

## Learning Progression

1. Understand how applications work.
2. Learn how to optimize data and performance.
3. Understand distributed architecture.
4. Engineer for reliability and scale.
5. Design secure, resilient, and adaptable systems.

## One-line Takeaway

> First understand how systems work, then learn how to make them faster, distribute their workloads, handle failures, and adapt as they grow.
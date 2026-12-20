# Streaming vs. Batch Processing

## 1. What are they?

Both are approaches for processing application data.

The main difference is when data gets processed.

- **Batch:** Collect data over a period and process it together.
- **Streaming:** Process data continuously as events arrive.

## 2. Batch Processing

Batch processing collects data and processes it in groups at scheduled intervals.

### Workflow

1. Collect events.
2. Wait for a scheduled time or batch threshold.
3. Process all collected data.
4. Generate results or reports.

### Example

An ERP application collects sales transactions throughout the day and calculates total sales at midnight.

### Advantages

- Simpler to build and maintain.
- Usually lower operational cost.
- Efficient for large volumes of historical data.
- Suitable for reports and analytics.

### Limitations

- Results are delayed.
- Cannot immediately react to new events through the batch result.

### Use cases

- Daily sales reports.
- Monthly revenue reports.
- Weekly engagement reports.
- Historical inventory analysis.
- Churn analysis.

## 3. Streaming Processing

Streaming processes data continuously as events arrive.

### Workflow

1. An event arrives.
2. The system processes it immediately.
3. The system generates a result or takes action.

### Example

When a customer makes a payment, the system immediately checks for suspicious activity and processes the payment event.

### Advantages

- Near-real-time processing.
- Immediate alerts and actions.
- Useful for detecting problems as they happen.
- Supports live dashboards and personalization.

### Limitations

- More complex to design and maintain.
- Requires continuous processing infrastructure.
- Needs safeguards for duplicate events, ordering, failures, and recovery.
- Usually higher operational cost.

### Use cases

- Fraud detection.
- Payment alerts.
- Live inventory updates.
- Real-time notifications.
- Suspicious login detection.

## 4. Batch vs. Streaming

| Dimension      | Batch                 | Streaming                    |
| -------------- | --------------------- | ---------------------------- |
| Processing     | Groups of data        | Events as they arrive        |
| Speed          | Delayed               | Near real-time               |
| Complexity     | Lower                 | Higher                       |
| Cost           | Usually lower         | Usually higher               |
| Infrastructure | Scheduled jobs        | Continuous processing        |
| Best for       | Reports and analytics | Immediate actions and alerts |

## 5. When to Choose

### Batch

Choose when:

- A delay is acceptable.
- Data is mainly used for reporting.
- Processing can happen on a schedule.
- Simpler infrastructure is preferred.

### Streaming

Choose when:

- Immediate action is important.
- Delays can cause financial loss.
- The system must react to events as they happen.
- Real-time alerts or monitoring are required.

## 6. Example: Payments

A payment system can use both approaches.

**Streaming:**

- Detect suspicious payments.
- Check for duplicate processing.
- Process payment status events.
- Send immediate notifications.

**Batch:**

- Reconcile transactions with payment providers.
- Generate daily payment summaries.
- Produce financial reports.

Payment correctness also requires idempotency, transaction-state management, and reconciliation.

## 7. ETL/ELT vs. Batch/Streaming

These are separate decisions.

- **ETL vs. ELT:** When should data be transformed?
- **Batch vs. Streaming:** When should data be processed?

They can be combined in the same architecture.

## Key Terminology

- **Batch processing:** Processing collected data in groups.
- **Streaming processing:** Continuously processing incoming events.
- **Latency:** Time taken for processing or receiving a result.
- **Idempotency:** Repeating the same operation does not create duplicate effects.
- **Reconciliation:** Comparing records between systems to identify mismatches.

## Staff+ Engineering Mindset

Choose the simplest processing approach that meets the business requirement.

Use batch when delayed results are acceptable. Use streaming when immediate decisions provide real business value.

**Key takeaway:** Batch prioritizes simplicity and cost efficiency. Streaming prioritizes speed and immediate action.

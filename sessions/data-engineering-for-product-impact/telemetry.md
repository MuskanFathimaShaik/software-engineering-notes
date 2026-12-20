# Telemetry

## 1. What is Telemetry?

Telemetry is the automatic collection of data about application behavior.

It helps answer:

- What happened?
- Who performed the action?
- Did it succeed or fail?
- How often does it happen?

### Three forms of telemetry

| Type    | Purpose                            | Example                           |
| ------- | ---------------------------------- | --------------------------------- |
| Logs    | Record events                      | Notification sent                 |
| Metrics | Measure quantities and performance | DAUs, latency, error rate         |
| Traces  | Follow requests across services    | API → Database → External service |

## 2. Telemetry Design Process

### Step 1: Define the business questions

Decide what the business needs to measure before adding instrumentation.

Example:

- Do smart notifications increase DAUs?
- What percentage of notifications are opened within five minutes?

Telemetry should measure business outcomes, not just technical activity.

### Step 2: Instrument meaningful events

Instrumentation means adding code that records events when important actions occur.

Example:

- `notification.sent` — notification dispatched.
- `notification.opened` — user opens notification.

Possible properties:

- `user_id`
- `type`
- `timestamp`

Record events where the actual outcome happens.

### Step 3: Validate telemetry

Verify that events are correctly collected.

**Staging:**

- Trigger test events.
- Check event names and properties.
- Confirm events reach the observability platform.

**Production:**

- Monitor expected event volume.
- Detect missing or null properties.
- Identify dropped events and unexpected volume changes.

Telemetry itself must be tested and monitored.

### Step 4: Maintain an event dictionary

A shared document describing application events.

It contains:

- Event name
- Properties
- When the event fires
- Owner
- Schema version and changes

Purpose:

- Prevent inconsistent event names.
- Establish ownership.
- Help teams build reliable dashboards and analytics.

## 3. Example: Smart Notifications

| Event                 | When it fires           | Owner    |
| --------------------- | ----------------------- | -------- |
| `notification.sent`   | Notification dispatched | Backend  |
| `notification.opened` | User opens notification | Frontend |

Important: Dispatching a notification does not necessarily mean it was successfully delivered.

## 4. Important Distinction

Counting notification opens does not prove that notifications increased DAUs.

To measure business impact, we need:

- A clear definition of an active user.
- Reliable user activity events.
- A comparison period or control group.
- Analysis of whether notifications caused meaningful engagement.

## 5. Key Terminology

- **Telemetry:** Automatically collected application data.
- **Instrumentation:** Adding code to capture events and measurements.
- **Event:** A recorded occurrence of an action.
- **Event dictionary:** Shared documentation of tracked events.
- **Event schema:** Defines an event's structure and properties.
- **Event validation:** Verifies event accuracy, structure, and delivery.
- **DAU:** Daily Active Users.

## Staff+ Engineering Mindset

Telemetry should be designed alongside the feature, not added after problems appear.

The objective is to turn application activity into reliable evidence that helps engineering and product teams make decisions.

**Key takeaway:** Don't just prove that a feature runs. Prove that it delivers its intended outcome.

# Incident Command

## 1. What is Incident Command?

Incident Command is a structured approach to managing production incidents.

**Goal:** Coordinate people, reduce customer impact, restore services and prevent similar incidents in the future.

A Staff+ engineer is expected to:

- Establish clear roles.
- Apply fast mitigation.
- Communicate with stakeholders.
- Capture learnings and improve system reliability.

## 2. Four Steps of Incident Response

### Step 1: Contain the Chaos

Create a dedicated incident channel and assign responsibilities.

**Roles:**

- Incident Commander (IC): Leads and coordinates the incident.
- Comms Lead: Communicates with customers and stakeholders.
- Scribe: Records the timeline, decisions and actions.
- Ops Lead: Handles technical mitigation.
- SMEs: Subject Matter Experts who provide specialized knowledge.

**Severity levels:**

- SEV-1: Critical impact; immediate response.
- SEV-2: Service degraded but usable; on-call response and communication.
- SEV-3: Low impact; usually handled during working hours.

Maintain:

- Incident channel for real-time communication.
- Incident document as the official record of decisions, roles, impact and timeline.

### Step 2: Stop the Bleeding

Reduce customer impact before investigating the complete root cause.

Common mitigation actions:

- Rollback: Return to the previous working version.
- Feature flag: Disable a problematic feature.
- Failover: Switch to a backup system.
- Throttle traffic: Limit incoming requests.
- Circuit breaker: Stop calls to an unhealthy dependency.

### Step 3: Communicate Like a Pro

Send short, timestamped updates every 15–30 minutes.

Every update should include:

- Impact: Who is affected?
- Scope: How much of the system is affected?
- Action: What has been tried?
- ETA: When is mitigation or resolution expected?

Use threads for technical discussions and keep the main channel clear.

### Step 4: Close and Capture

Once the incident is stable:

1. Announce resolution.
2. Thank participants.
3. Schedule a blameless postmortem within five business days.
4. Document findings.
5. Create action items with owners and deadlines.

**Blameless postmortem:** Focuses on understanding system failures and improving processes rather than blaming individuals.

## 3. Incident Channel Practices

- Start messages with timestamps and status.
- Keep updates short and clear.
- Use threads for technical discussions.
- Use reusable templates or commands:
  - `/declare`: Announce an incident.
  - `/update`: Share the latest status.
  - `/resolve`: Announce resolution.

## 4. John Quest

### Incident Runbook

A one-page guide containing:

- Role definitions.
- Severity levels.
- First five mitigation actions.
- Update schedule.
- Closeout checklist.

### Slack/Teams Templates

- Declare: Impact, scope and assigned roles.
- Update: Status, actions and ETA.
- Resolve: Resolution summary.

### Postmortem Template

- Timeline.
- Impact.
- Contributing factors.
- What worked and what didn't.
- Action items and DRIs.
- Revisit trigger.

**DRI:** Directly Responsible Individual who owns an action item.

### Tabletop Exercise

A short simulated incident used to practice assigning roles, communicating updates and improving incident procedures without affecting production.

## Key Takeaway

Incident Command is not just about fixing production problems. It is about bringing order, reducing impact, communicating clearly and learning from incidents to make systems more resilient.

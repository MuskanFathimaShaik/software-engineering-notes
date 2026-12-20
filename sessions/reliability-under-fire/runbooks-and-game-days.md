# Runbooks and Game Days

## 1. Runbooks

A runbook is a short, step-by-step guide that explains how to identify, mitigate and recover from a specific system failure.

**Goal:** Help on-call engineers recover quickly without figuring everything out from scratch.

### What a Good Runbook Contains

1. **Title and scope:** System and failure scenario.
2. **Symptoms → Impact:** Technical symptoms and user impact.
3. **Quick checks:** Dashboards, logs, queries and feature flags to investigate.
4. **Mitigations:** Ordered recovery actions.
5. **Verification:** Confirm that SLOs, error rates and queue depth have returned to healthy levels.
6. **Communication:** Internal and customer update templates.
7. **After recovery:** Record the timeline and create follow-up tasks.
8. **Links:** Dashboards, traces, design documents, ADRs and previous incidents.
9. **Owner and last reviewed:** Person responsible and last review date.

A useful runbook should be clear enough for an on-call engineer to follow in under 10 minutes.

## 2. Game Days

A Game Day is a controlled simulation of a production incident.

**Goal:** Practise detection, diagnosis and recovery before a real outage happens.

### Seven Steps for an Effective Game Day

1. **Choose a realistic scenario:** Database timeout, queue overload or failed deployment.
2. **Define success:** Set recovery goals using MTTD, MTTR and SLO burn.
3. **Assign roles:** IC, Ops Lead, Scribe and Observer.
4. **Simulate safely:** Use staging or a production-like sandbox and follow the runbook.
5. **Recover and observe:** Monitor SLO burn, error rate, p95 latency, queue depth and saturation.
6. **Debrief:** Identify delays, missing instructions and improvements.
7. **Schedule the next one:** Monthly for critical systems and quarterly for others.

Keep exercises short (45 minutes or less) and blameless.

## 3. Important Terminology

- **MTTD:** Mean Time to Detect an incident.
- **MTTR:** Mean Time to Recover from an incident.
- **SLO burn:** Rate at which the system consumes its error budget.
- **Observer:** Person who watches the exercise and identifies problems.
- **Runbook freshness:** Ensuring recovery instructions are reviewed and up to date.

## 4. Runbooks + Game Days

- Runbook documents how to recover.
- Game Day tests whether the recovery process works.
- Debrief identifies weaknesses.
- Runbook is updated based on lessons learned.

This creates a continuous reliability improvement cycle.

## 5. John Quest

1. Write a one-page runbook for the riskiest failure scenario.
2. Schedule a 30-minute Game Day.
3. Test the runbook during the exercise.
4. Update the runbook based on findings.
5. Link it in the service README and incident channel.

## Key Takeaway

Runbooks make recovery repeatable. Game Days build team readiness by practising recovery before real incidents occur.

**Staff+ mindset:** Build processes and team knowledge so reliability does not depend on one individual.

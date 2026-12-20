# Experiments

## 1. What is Experimentation?

Experimentation is a structured way of testing whether a feature or change produces a better outcome.

Its purpose is to replace opinion-based decisions with measurable evidence.

## 2. Control vs. Variant

- **Control:** Group that receives the existing experience.
- **Variant:** Group that receives the new experience.

Example: Testing a new ERP onboarding flow.

- Control: Existing five-step onboarding.
- Variant: New three-step onboarding.

Users are usually randomly assigned to comparable groups, and their outcomes are measured.

## 3. Guardrail Metrics

Guardrails are additional metrics that detect unwanted side effects of an experiment.

Example:

| Metric          | Purpose                    |
| --------------- | -------------------------- |
| Activation rate | Primary success metric     |
| Churn           | Check whether users leave  |
| Page load time  | Monitor performance        |
| Support tickets | Identify user difficulties |

The primary metric measures success. Guardrails protect other important product outcomes.

## 4. Understanding Experiment Results

Example:

- Control activation: 20%.
- Variant activation: 25%.

**Absolute improvement:**

25% − 20% = 5 percentage points.

**Relative improvement:**

(5 ÷ 20) × 100 = 25%.

### Statistical confidence

A 95% confidence level indicates that the observed result is unlikely to be explained by random variation alone under the test's assumptions.

A credible experiment also needs:

- Sufficient sample size.
- Proper random assignment.
- Reliable event tracking.
- A predefined measurement period.
- Correct statistical analysis.

## 5. Define Event Schemas

Before running an experiment, define which events and properties will be tracked.

Example events:

- `onboarding.started`
- `onboarding.step_completed`
- `onboarding.completed`

Useful properties:

- `user_id`
- `experiment_id`
- `variant`
- `timestamp`

Keep user assignments consistent throughout the experiment.

## 6. When to Experiment

### Run experiments when:

- Decisions have significant business impact.
- Leadership is debating alternatives.
- User behavior can be measured.
- Results could change product direction.

Examples: Onboarding redesign, pricing changes, payment experience.

### Skip experiments when:

- Changes are low-risk and reversible.
- Existing telemetry already answers the question.
- The improvement is obvious.
- Experimentation costs more than the decision deserves.

## 7. Important Distinctions

- **Software testing:** Does the feature work correctly?
- **Telemetry:** What is happening in the application?
- **Experimentation:** Does the new approach produce a better outcome?

## Key Terminology

- **A/B testing:** Comparing two experiences, usually control and variant.
- **Control group:** Group receiving the existing experience.
- **Variant group:** Group receiving the new experience.
- **Primary metric:** Main measurement used to evaluate success.
- **Guardrail metric:** Measurement used to detect negative side effects.
- **Statistical significance:** Evidence that an observed result is unlikely to be due to random variation under a statistical model.
- **Percentage point:** Absolute difference between two percentages.

## Staff+ Engineering Mindset

Use experiments when evidence can meaningfully improve product decisions.

Define success before starting, measure the right events, monitor guardrails, and communicate results transparently.

**Key takeaway:** Don't just say a feature is better. Design an experiment that provides credible evidence.

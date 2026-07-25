<p align="center">
  <img src="../assets/diagrams/lifecycle/event-lifecycle.png" width="100%">
</p>


# Event Flow

## Overview

The event flow describes how an operational signal moves through the AI Operations Platform.

The key idea is that not every event should follow the same path.

Some events match deterministic Operational Reflexes.

Some events match Long-Term Memory but still require validation.

Some events are unknown and require LLM Cognitive Reasoning.

The platform selects the cheapest reliable path for each event.

---

# High-Level Flow

```text
Operational Event
        │
        ▼
AI Event Processor
Normalize • Validate • Enrich
        │
        ▼
AI Operations Engine
        │
        ▼
Decision Path Selection
        │
        ├── Operational Reflex
        │       ▼
        │   Deterministic Response
        │
        ├── Long-Term Memory
        │       ▼
        │   Candidate Response
        │
        └── LLM Cognitive Layer
                ▼
            New Reasoning
```

---

# Step-by-Step Flow

## 1. Event Generation

An observability or monitoring platform detects an operational condition.

Examples:

- Disk failure
- Switch port link down
- GPU temperature alert
- Node unavailable
- Service degradation
- Automation failure

The event may come from:

- Grafana
- Datadog
- Zabbix
- Prometheus Alertmanager
- ServiceNow
- Cloud monitoring platforms
- Custom webhooks

---

## 2. Event Reception

The AI Event Processor receives the event.

At this point, the event is usually vendor-specific and may contain inconsistent fields.

---

## 3. Normalization

The event is converted into a common operational format.

Normalization includes:

- Event type
- Severity
- Source system
- Affected resource
- Environment
- Timestamp
- Labels
- Raw payload reference

The objective is to make events comparable regardless of their original source.

---

## 4. Enrichment

The event may be enriched with additional metadata.

Examples:

- Device name
- Interface name
- Cluster
- Rack
- Service impact
- Infrastructure role
- Ownership
- Maintenance window
- Related resources

Enrichment improves the ability of the engine to choose the correct decision path.

---

# Decision Path Selection

After normalization and enrichment, the AI Operations Engine selects the appropriate decision path.

The selection follows a strict hierarchy.

```text
1. Operational Reflex
2. Long-Term Memory
3. LLM Cognitive Layer
```

---

# Path 1 — Operational Reflex

## When this path is used

This path is used when the event matches a highly known problem with a proven deterministic solution.

A reflex exists when:

- The problem pattern is known
- The context matches
- The solution has succeeded repeatedly
- Risk is acceptable
- Automation is safe

## Flow

```text
Normalized Event
        │
        ▼
Reflex Match
        │
        ▼
Deterministic Decision
        │
        ▼
Execution Plan
        │
        ▼
Automation
        │
        ▼
Result
```

## Characteristics

- No LLM call
- Low latency
- Low cost
- High predictability
- High explainability

---

# Path 2 — Long-Term Memory

## When this path is used

This path is used when the platform has seen similar problems before, but no deterministic reflex exists yet.

The problem is known statistically, but the solution is still ambiguous.

This may happen when:

- Several solutions were attempted
- Outcomes were inconsistent
- Context varies between cases
- Confidence is below the reflex threshold
- Human validation is still required

## Flow

```text
Normalized Event
        │
        ▼
No Reflex Found
        │
        ▼
Long-Term Memory Lookup
        │
        ▼
Similar Cases Found
        │
        ▼
Candidate Decision
        │
        ▼
Validate / Approve / Execute
        │
        ▼
Store Outcome
        │
        ▼
Promote to Reflex if threshold is reached
```

## Characteristics

- Uses historical knowledge
- May require approval
- Produces candidate actions
- Updates confidence
- Can lead to reflex promotion

---

# Path 3 — LLM Cognitive Layer

## When this path is used

This path is used when the problem is unknown or Long-Term Memory does not provide enough confidence.

This is the most expensive decision path.

It should be used only when cognitive reasoning is required.

## Flow

```text
Normalized Event
        │
        ▼
No Reflex Found
        │
        ▼
No Useful Memory Found
        │
        ▼
LLM Cognitive Reasoning
        │
        ▼
Suggested Diagnosis / Action
        │
        ▼
Human Approval if Required
        │
        ▼
Execution
        │
        ▼
Store Result in Long-Term Memory
```

## Characteristics

- High reasoning capability
- Higher cost
- Higher latency
- Requires stronger validation
- Creates new operational memory

---

# Feedback and Learning

Every execution produces a result.

The result is evaluated and stored.

```text
Execution Result
        │
        ▼
Success / Failure Evaluation
        │
        ▼
Update Long-Term Memory
        │
        ▼
Increase or decrease confidence
        │
        ▼
Promote to Operational Reflex when validated
```

This feedback loop allows the platform to improve over time.

---

# Promotion to Reflex

A solution is promoted to an Operational Reflex only when there is enough evidence.

Possible promotion criteria:

- The same solution succeeded N times
- Context was sufficiently similar
- No negative side effects were detected
- Risk level is acceptable
- Operator feedback is positive
- Infrastructure conditions remain valid

Promotion means that future similar events can be handled deterministically.

---

# Cost-Aware Event Flow

The platform is designed to avoid unnecessary cognitive reasoning.

```text
Reflex          → cheapest and fastest
Memory          → reusable historical knowledge
LLM reasoning   → expensive cognitive effort
```

The ideal maturity direction is:

```text
LLM Reasoning
      ↓
Long-Term Memory
      ↓
Operational Reflex
```

The more the platform learns, the less it needs to reason from scratch.

---

# Example

A switch port link-down event is received.

```text
Event:
Ethernet1/17 link down
```

The engine checks for an existing reflex.

If a reflex exists:

```text
Known pattern
      ↓
Known context
      ↓
Proven solution
      ↓
Deterministic response
```

If no reflex exists, the engine checks Long-Term Memory.

If similar cases exist but outcomes were inconsistent:

```text
Known pattern
      ↓
Ambiguous historical solutions
      ↓
Candidate action
      ↓
Validation or approval
      ↓
Outcome stored
```

If no useful memory exists:

```text
Unknown pattern
      ↓
LLM reasoning
      ↓
Suggested diagnosis
      ↓
Execution or approval
      ↓
Store result in memory
```

---

# Summary

The event flow is not a simple pipeline from alert to automation.

It is a maturity-based decision process.

The platform first tries to solve events through deterministic Operational Reflexes.

If no reflex exists, it uses Long-Term Memory.

If memory is not enough, it calls the LLM Cognitive Layer.

Every result feeds the learning loop, allowing the system to convert expensive reasoning into memory and eventually into deterministic reflexes.
<p align="center">
  <img src="../assets/diagrams/engines/reactive-engine.png" width="100%">
</p>

# Reactive Engine

## Overview

The AI Operations Engine is the core decision system of the AI Operations Platform.

Its purpose is not to call an LLM for every operational event.

Its purpose is to decide which level of intelligence is required for each problem.

The engine follows a hierarchical model:

flowchart TD

A[Operational Event]

B{Operational Reflex?}

C[Execute]

D{Long-Term Memory?}

E[Recommend]

F[LLM]

A --> B

B -->|Yes| C
B -->|No| D

D -->|Yes| E
D -->|No| F

The objective is to use the cheapest reliable decision path available.

---

# Core Principle

The engine follows one main principle:

> Never use cognitive reasoning when a deterministic operational reflex is available.

This principle reduces:

- LLM inference cost
- Latency
- Decision variability
- Operational risk
- Human workload

The platform becomes more efficient as repeated successful solutions are promoted into deterministic reflexes.

---

# Position in the Architecture

```text
              AI Event Processor
                      │
                      ▼
              Normalized Event
                      │
                      ▼
            AI Operations Engine
                      │
        ┌─────────────┼─────────────┐
        ▼             ▼             ▼
Operational      Long-Term       LLM Cognitive
 Reflexes         Memory            Layer
        │             │             │
        └─────────────┼─────────────┘
                      ▼
             Operational Decision
                      │
                      ▼
          Execution Plan Generator
                      │
                      ▼
          Rundeck Execution Layer
```

---

# Decision Hierarchy

Every event is evaluated through a strict hierarchy.

## 1. Check Operational Reflexes

The first step is to determine whether the event matches a known deterministic reflex.

A reflex exists only when:

- The problem is highly known
- The context is predictable
- The solution has succeeded repeatedly
- The risk is acceptable
- The expected outcome is clear

If a reflex exists, the engine produces a deterministic decision.

No LLM is required.

---

## 2. Check Long-Term Memory

If no reflex exists, the engine queries Long-Term Memory.

Long-Term Memory contains historical operational cases that are known but not yet deterministic.

This includes:

- Repeated problems with ambiguous solutions
- Incidents with inconsistent outcomes
- Human-approved remediation attempts
- Failed or partially successful actions
- Similar patterns that require validation

Memory is used to identify candidate actions, compare context and estimate confidence.

---

## 3. Call the LLM Cognitive Layer

If the problem is unknown, or memory does not provide enough confidence, the engine calls the LLM Cognitive Layer.

This layer is used for cognitive effort.

Examples:

- Unknown incident analysis
- New root cause hypotheses
- Documentation interpretation
- Recommendation generation
- Execution plan creation
- Natural language reasoning

The result is not immediately treated as a reflex.

It is stored as new operational experience.

---

# Decision Flow

```text
Incoming Event
      │
      ▼
Normalize and enrich
      │
      ▼
Reflex match?
      │
      ├── Yes
      │     ▼
      │  Deterministic decision
      │
      └── No
            │
            ▼
      Memory match?
            │
            ├── Yes
            │     ▼
            │  Candidate decision
            │     ▼
            │  Validate / approve / execute
            │
            └── No
                  │
                  ▼
            LLM reasoning
                  │
                  ▼
            Proposed decision
                  │
                  ▼
            Store in Long-Term Memory
```

---

# Operational Reflexes

Operational Reflexes are the most mature form of operational knowledge.

They represent problems whose solutions are known, validated and repeatable.

A reflex can drive automatic action because the platform has enough evidence to trust the response.

Example:

```text
IF
  event_type = switch_port_link_down
  AND interface_role = unused
  AND device_type = access_switch
  AND solution = disable_alert_noise
  AND success_count >= threshold
THEN
  apply deterministic response
```

Reflexes are:

- Fast
- Cheap
- Predictable
- Explainable
- Suitable for automation

---

# Long-Term Memory

Long-Term Memory stores operational experience that has not yet become deterministic.

It is not the final decision layer.

It is a statistical and historical knowledge base.

A case remains in Long-Term Memory when:

- It has happened before
- Several solutions were attempted
- Success was not consistent
- Context changed between incidents
- Human judgement was required
- Confidence is below the reflex threshold

Memory helps the engine avoid starting from zero.

However, memory does not automatically equal action.

---

# LLM Cognitive Layer

The LLM Cognitive Layer is used when the engine lacks sufficient deterministic or historical knowledge.

It is the most expensive decision path and should be used intentionally.

The LLM may:

- Analyse unfamiliar events
- Interpret complex context
- Search documentation
- Suggest root causes
- Generate candidate actions
- Produce an initial execution plan

The output of the LLM becomes new operational experience.

If the suggested solution works repeatedly, it can eventually move from memory into reflex.

---

# Promotion Model

The engine continuously promotes knowledge through maturity stages.

```text
Unknown Problem
      │
      ▼
LLM Cognitive Reasoning
      │
      ▼
Long-Term Memory
      │
      ▼
Repeated Successful Outcomes
      │
      ▼
Operational Reflex
      │
      ▼
Deterministic Response
```

Promotion is based on evidence.

A solution must succeed enough times before becoming a reflex.

Possible promotion signals:

- Success count
- Failure count
- Context similarity
- Operator approval
- Risk level
- Execution result
- Time since last success
- Infrastructure changes

---

# Decision Outcomes

The engine may produce different outcomes depending on confidence and risk.

Possible outcomes include:

- Ignore event
- Continue monitoring
- Notify operator
- Request additional data
- Recommend action
- Generate execution plan
- Execute low-risk reflex
- Request approval
- Escalate incident
- Store new memory
- Promote solution to reflex

---

# Cost Model

The engine is designed to reduce the operational cost of AI.

Not every event deserves LLM inference.

Decision cost increases as the engine moves down the hierarchy:

```text
Operational Reflex     Low cost / high speed / high predictability
Long-Term Memory       Medium cost / contextual validation
LLM Cognitive Layer    High cost / cognitive reasoning
```

The ideal direction of maturity is upward:

```text
LLM → Memory → Reflex
```

The more mature the platform becomes, the less it needs expensive cognitive reasoning.

---

# Human Role

Humans are not removed from the platform.

Their role changes.

Instead of manually handling every operational event, engineers supervise and govern the intelligence system.

They help define:

- Promotion thresholds
- Safety policies
- Approval requirements
- Risk boundaries
- Feedback rules
- Reflex validation criteria

The human role moves from direct operation to operational governance.

---

# Summary

The AI Operations Engine decides how an operational event should be handled by selecting the correct intelligence layer.

Known and proven problems are handled by Operational Reflexes.

Known but ambiguous problems are handled through Long-Term Memory.

Unknown problems require LLM Cognitive Reasoning.

The long-term value of the engine comes from converting expensive reasoning into reusable memory, and eventually into deterministic reflexes.

This is how the platform becomes faster, cheaper and more autonomous over time.
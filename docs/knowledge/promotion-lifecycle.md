<p align="center">
  <img src="../assets/diagrams/knowledge/promotion-engine.png" width="100%">
</p>


# Knowledge Promotion Lifecycle

## Overview

The Promotion Engine is responsible for transforming operational experience into deterministic Operational Reflexes.

It represents the learning mechanism of the AI Operations Platform.

The platform does not automatically trust new knowledge.

Trust is earned through operational evidence.

Only when a solution repeatedly demonstrates that it is reliable does it become an Operational Reflex.

---

# Position in the Architecture

```text
Operational Event

        │

        ▼

Decision Engine

        │

        ▼

Execution

        │

        ▼

Execution Result

        │

        ▼

Promotion Engine

        │

        ├──────────────┐
        ▼              ▼

Long-Term Memory   Operational Reflex
```

The Promotion Engine continuously evaluates execution results and determines whether operational knowledge has matured enough to become deterministic.

---

# Purpose

The objective of the Promotion Engine is to reduce future cognitive effort.

Every successful promotion permanently reduces:

- LLM usage
- Decision latency
- Operational uncertainty
- Human intervention

The platform therefore becomes faster and cheaper as knowledge matures.

---

# Promotion Lifecycle

Every new solution follows the same lifecycle.

```text
Unknown Problem

        │

        ▼

LLM Cognitive Reasoning

        │

        ▼

Execution

        │

        ▼

Long-Term Memory

        │

Repeated Successful Executions

        │

        ▼

Promotion Engine

        │

        ▼

Operational Reflex
```

Promotion is based on operational evidence rather than assumptions.

---

# Promotion Criteria

A solution may be promoted when multiple conditions are satisfied.

Examples include:

## Successful Executions

The proposed solution consistently resolves the problem.

---

## Context Consistency

The operational environment remains sufficiently similar across executions.

Examples:

- Same hardware family
- Same firmware version
- Same topology
- Same software version

---

## Low Operational Risk

The action does not introduce unacceptable operational risk.

---

## Stable Behaviour

The solution produces predictable outcomes.

---

## Governance Compliance

The solution satisfies all Operational AI Governance policies.

---

## Human Validation

Where required, engineers have approved the operational behaviour.

---

# Confidence Model

Every solution stored in Long-Term Memory has an associated confidence score.

Confidence increases when:

- Executions succeed
- Operators approve the outcome
- Similar contexts produce identical results

Confidence decreases when:

- Executions fail
- Rollbacks occur
- Operators override recommendations
- Infrastructure changes invalidate previous assumptions

Confidence determines promotion eligibility.

---

# Promotion Threshold

Promotion occurs when confidence reaches a configurable threshold.

Example:

```text
Confidence

0%

↓

25%

↓

60%

↓

85%

↓

Promotion Threshold

↓

Operational Reflex
```

The threshold is intentionally configurable.

Different organisations may require different levels of operational confidence.

---

# Promotion Is Not Permanent

Operational Reflexes are continuously monitored.

Infrastructure evolves.

Operational knowledge must evolve with it.

If a reflex begins producing inconsistent results, it may be demoted.

```text
Operational Reflex

        │

Repeated Failures

        │

Confidence Reduction

        │

        ▼

Long-Term Memory
```

The platform therefore maintains a living knowledge base.

---

# Continuous Validation

Promotion is not a one-time event.

Every execution continues validating existing Operational Reflexes.

Each execution may:

- Increase confidence
- Reduce confidence
- Trigger review
- Trigger demotion

Knowledge remains dynamic throughout the lifetime of the platform.

---

# Promotion Metrics

The Promotion Engine exposes metrics describing how operational knowledge evolves.

Examples include:

- Promotion rate
- Average promotion time
- Successful promotions
- Failed promotions
- Reflex confidence
- Demotions
- Promotion backlog
- Knowledge growth rate

These metrics provide visibility into the learning process.

---

# Example

A switch port repeatedly loses link.

Initially:

```text
Switch Port Link Down

↓

LLM Reasoning

↓

Long-Term Memory
```

Over the following weeks:

- 8 successful executions
- 0 failures
- No human overrides
- Identical operational context

The Promotion Engine determines that sufficient operational evidence exists.

The solution is promoted.

Future incidents follow a different path.

```text
Switch Port Link Down

↓

Operational Reflex

↓

Execution
```

The platform no longer needs cognitive reasoning for this operational pattern.

---

# Design Principles

## Evidence Over Assumptions

Knowledge is promoted only after operational success has been demonstrated.

---

## Confidence Is Dynamic

Confidence changes over time.

Operational knowledge is continuously validated.

---

## Governance Before Promotion

No solution becomes an Operational Reflex without satisfying governance policies.

---

## Learning Never Stops

Every execution contributes new evidence.

Operational knowledge continuously evolves.

---

# Summary

The Promotion Engine is the mechanism that transforms operational experience into deterministic knowledge.

By continuously evaluating execution outcomes, confidence and operational context, it determines when a solution has become reliable enough to be executed without cognitive reasoning.

This process enables the AI Operations Platform to gradually replace expensive reasoning with reusable Operational Reflexes, reducing operational cost while increasing consistency, explainability and automation maturity.
<p align="center">
  <img src="../assets/diagrams/engines/predictive-engine.png" width="100%">
</p>

# Predictive Engine

## Overview

The Predictive Engine extends the AI Operations Platform from incident response into proactive operational intelligence.

Its purpose is not to predict every possible failure. It identifies the early stages of **validated operational scenarios** whose causal sequence, impact, preventive options, and recovery conditions are already represented in Operational Knowledge.

The engine complements the [Reactive Engine](reactive-engine.md):

- the Reactive Engine resolves conditions that have already occurred;
- the Predictive Engine detects and contains conditions that are still evolving;
- both engines share governance, operational knowledge, execution planning, feedback, and observability.

---

## Position in the Platform

```text
Operational Signals
        │
        ▼
Event Intake and Normalization
        │
        ├─────────────────────────────┐
        │                             │
        ▼                             ▼
Reactive Engine               Predictive Engine
Resolve current incidents     Detect emerging scenarios
        │                             │
        └──────────────┬──────────────┘
                       ▼
              Governed Decision Layer
                       │
                       ▼
             Execution Plan Generator
                       │
                       ▼
            External Orchestration
                       │
                       ▼
              Execution Feedback
                       │
                       ▼
        Operational Knowledge and Learning
```

---

## Predictive Pipeline

```text
Operational Signals
        ↓
Scenario Trigger Detector
        ↓
Investigation Engine
        ↓
Scenario Evolution Engine
        ↓
Impact Analyzer
        ↓
Preventive Decision Engine
        ↓
Recovery Target Generator
        ↓
Verification Engine
```

The stages are intentionally separated. A trigger does not immediately become an action. Each stage increases or decreases confidence and creates an auditable evidence trail.

---

## 1. Scenario Trigger Detector

The Scenario Trigger Detector identifies early indicators that match the entry conditions of a known predictive scenario.

Typical inputs include:

- metric thresholds and trends;
- correlated alerts;
- repeated transient failures;
- topology changes;
- capacity degradation;
- abnormal execution patterns;
- historical precursors stored in Operational Knowledge.

Its output is a **scenario hypothesis**, not a confirmed prediction.

```text
Signal Pattern + Scenario Definition → Investigation Request
```

A trigger should include:

- scenario identifier;
- matched indicators;
- observation window;
- initial confidence;
- affected resource or domain;
- evidence references.

---

## 2. Investigation Engine

The Investigation Engine collects the additional evidence required to confirm or reject the scenario hypothesis.

It may retrieve:

- recent and historical metrics;
- related events and logs;
- CMDB and topology relationships;
- infrastructure state;
- workload distribution;
- previous incidents;
- vendor and operational documentation;
- active changes and maintenance context.

The investigation remains evidence-based. Missing evidence lowers confidence; it must not be silently replaced by assumptions.

Possible outcomes are:

```text
Confirmed
Rejected
Inconclusive
More Evidence Required
```

---

## 3. Scenario Evolution Engine

The Scenario Evolution Engine estimates how a confirmed scenario may progress if no preventive action is taken.

It evaluates:

- causal sequence;
- propagation path;
- expected next states;
- time horizon;
- escalation conditions;
- uncertainty;
- points where intervention remains effective.

Example:

```text
Cooling flow degradation
        ↓
Supply temperature increase
        ↓
GPU temperature increase
        ↓
Thermal throttling
        ↓
Capacity loss
        ↓
Workload or customer impact
```

The engine reasons over known causal models. It does not treat correlation alone as proof of causation.

---

## 4. Impact Analyzer

The Impact Analyzer determines the potential blast radius of the evolving scenario.

It uses topology and service relationships to identify:

- affected physical devices;
- clusters and workloads;
- upstream and downstream dependencies;
- customer-facing services;
- redundancy loss;
- capacity at risk;
- business and SLA impact.

Its output should include both current impact and projected impact.

```text
Scenario State + Topology + Service Context → Impact Assessment
```

---

## 5. Preventive Decision Engine

The Preventive Decision Engine selects the safest available action capable of reducing the probability or impact of the predicted failure.

Preventive decisions are evaluated against:

- confidence level;
- action risk;
- reversibility;
- expected impact reduction;
- operational policies;
- approval requirements;
- maintenance constraints;
- available capacity;
- alternative actions;
- cost of acting versus not acting.

Possible decisions include:

```text
Observe
Collect More Evidence
Notify Operations
Recommend Preventive Action
Request Human Approval
Generate Execution Plan
Block Unsafe Action
```

A high-confidence prediction does not automatically authorize a high-risk action.

---

## 6. Recovery Target Generator

The Recovery Target Generator defines measurable conditions that indicate the scenario is contained or the system has returned to an acceptable state.

Examples include:

- temperature below a defined threshold for a sustained period;
- cooling flow restored above a safe value;
- packet loss returned to baseline;
- latency reduced within SLA;
- workload capacity recovered;
- no new correlated events during the verification window.

Recovery targets must be:

- explicit;
- measurable;
- time-bounded;
- linked to the predicted scenario;
- suitable for automated or human verification.

---

## 7. Verification Engine

The Verification Engine evaluates whether the preventive action produced the expected outcome.

It compares observed post-action state against:

- recovery targets;
- expected metrics;
- scenario progression;
- residual impact;
- new or contradictory evidence.

Possible results include:

```text
Recovered
Stabilizing
Partially Recovered
No Improvement
Scenario Escalating
Rollback Required
Human Review Required
```

Verification closes the predictive loop and provides the evidence required for learning.

---

## Predictive Scenario Model

A predictive scenario should be machine-readable and auditable.

```yaml
id: cooling-capacity-degradation
version: 1
status: validated

domain: gpu-infrastructure

triggers:
  - metric: coolant_flow_rate
    condition: decreasing_trend
    window: 10m

required_evidence:
  - metric: supply_temperature
    condition: increasing_trend
  - topology_relation: cdu_to_rack

causal_chain:
  - cooling_degradation
  - thermal_propagation
  - gpu_throttling
  - capacity_loss

impact_model:
  resources:
    - rack
    - gpu_node
    - workload

preventive_actions:
  - action: reduce_new_workload_allocation
    risk: low
    approval_required: false

recovery_targets:
  - coolant_flow_rate_above: 85
  - gpu_temperature_below: 75
  - sustained_for: 10m
```

The exact schema may evolve, but the conceptual contract should remain stable.

---

## Relationship with Operational Knowledge

The Predictive Engine depends on validated Operational Knowledge produced through real operational outcomes.

```text
Operational Incident
        ↓
Reactive Resolution
        ↓
Execution Feedback
        ↓
Validated Causal Knowledge
        ↓
Predictive Scenario Candidate
        ↓
Governance and Human Review
        ↓
Active Predictive Scenario
```

Not every reactive solution becomes predictive knowledge. Promotion requires evidence that:

- early indicators are observable;
- the causal sequence is repeatable;
- intervention is possible before final impact;
- preventive actions are known;
- recovery can be measured;
- false-positive risk is acceptable.

---

## Governance and Safety

Predictive operations introduce a specific risk: acting on something that has not yet failed.

For that reason, predictive governance must evaluate:

- evidence completeness;
- scenario confidence;
- false-positive history;
- action reversibility;
- preventive action risk;
- customer and service impact;
- approval policy;
- rollback availability;
- observation and verification windows.

The platform must distinguish:

```text
Confidence that a scenario is evolving
                    ≠
Authorization to execute an action
```

---

## Observability

The Predictive Engine must expose its own behavior through the Control Plane.

Recommended metrics include:

- scenario triggers detected;
- investigations started;
- scenarios confirmed and rejected;
- inconclusive investigations;
- average investigation duration;
- preventive decisions by type;
- human approval rate;
- preventive execution success rate;
- recovery verification rate;
- false-positive rate;
- missed-scenario rate;
- impact avoided;
- time gained before service degradation.

Every scenario trace should preserve the evidence and decisions generated by each pipeline stage.

---

## End-to-End Example: Cooling Degradation

```text
Coolant flow begins to decline
        ↓
Trigger matches cooling degradation scenario
        ↓
Investigation retrieves temperature, topology and workload data
        ↓
Evidence confirms rising supply temperature
        ↓
Evolution model predicts GPU thermal propagation
        ↓
Impact analysis identifies the affected rack and workloads
        ↓
Preventive decision recommends reducing new workload placement
        ↓
Governance approves the low-risk reversible action
        ↓
Execution plan is sent to the external orchestrator
        ↓
Verification confirms flow and temperature stabilization
        ↓
Outcome updates Operational Knowledge and analytics
```

---

## Boundaries

The Predictive Engine is not:

- a generic forecasting service;
- an anomaly detector acting without scenario knowledge;
- a replacement for monitoring;
- proof that correlation equals causation;
- an unrestricted autonomous remediation agent;
- a mechanism for bypassing operational approval.

It is a governed scenario-evaluation and preventive-decision system.

---

## Implementation Maturity

### Level 1 — Scenario Simulation

- static scenario definitions;
- synthetic metrics;
- deterministic trigger detection;
- simulated impact and verification.

### Level 2 — Observational Prediction

- real metrics ingestion;
- real topology context;
- scenario confirmation;
- recommendations without automatic execution.

### Level 3 — Governed Preventive Automation

- execution plan generation;
- approval workflows;
- reversible low-risk preventive actions;
- automated verification.

### Level 4 — Learning Predictive Operations

- scenario quality scoring;
- false-positive analysis;
- causal pattern promotion;
- recovery-target optimization.

### Level 5 — Adaptive Predictive Operations

- cross-domain causal scenarios;
- policy-aware action optimization;
- dynamic impact modeling;
- controlled autonomous execution for validated low-risk scenarios.

---

## Current Direction

The initial implementation focuses on a deterministic cooling degradation scenario for GPU infrastructure.

This provides a safe foundation for validating:

- scenario triggers;
- evidence collection;
- causal evolution;
- topology-based impact;
- preventive decisions;
- recovery targets;
- post-action verification.

The implementation details, package structure, tests, and scenario schemas belong in the `ai-operations-engine` repository. This document defines how the Predictive Engine fits into the platform architecture.

---

## Summary

The Predictive Engine transforms validated causal knowledge into proactive operational capability.

It does not attempt to guess the future. It detects known early conditions, investigates them, estimates their evolution, evaluates impact, selects governed preventive actions, defines recovery targets, and verifies the outcome.

Its long-term value comes from converting real operational experience into safer and earlier intervention.

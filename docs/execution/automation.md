<p align="center">
  <img src="../assets/diagrams/execution/automation.png" width="100%">
</p>

# Automation

## Overview

The Automation Layer is responsible for executing operational actions approved by the AI Operations Engine.

In this architecture, automation is not the intelligence of the platform.

Automation is the execution capability.

The intelligence lives in the decision hierarchy:

```text
Operational Reflex
      ↓
Long-Term Memory
      ↓
LLM Cognitive Layer
```

The Automation Layer only acts once the platform has decided that an action is appropriate, safe and justified.

---

# Position in the Architecture

```text
              AI Operations Engine
                       │
                       ▼
              Operational Decision
                       │
                       ▼
            Execution Plan Generator
                       │
                       ▼
            Rundeck Execution Layer
                       │
                       ▼
              Infrastructure Action
                       │
                       ▼
              Execution Result
                       │
                       ▼
          Long-Term Memory / Reflex Promotion
```

---

# Purpose

The purpose of the Automation Layer is to convert operational decisions into controlled infrastructure actions.

It provides:

- Workflow execution
- Operational runbooks
- Auditability
- Permission control
- Execution history
- Result collection

It does not decide what should happen.

It executes what the AI Operations Engine has already approved.

---

# Automation Sources

Automation may be triggered from different levels of operational maturity.

## 1. Reflex-Based Automation

This is the most mature and efficient automation path.

A known problem has a proven deterministic solution.

```text
Known event pattern
      ↓
Operational Reflex matched
      ↓
Execution plan selected
      ↓
Automation executed
```

This path is:

- Fast
- Predictable
- Low cost
- Explainable
- Suitable for autonomous execution

No LLM call is required.

---

## 2. Memory-Based Automation

This path is used when the platform has seen similar problems before, but the solution is not yet deterministic.

```text
Known historical pattern
      ↓
Long-Term Memory lookup
      ↓
Candidate action selected
      ↓
Approval or validation required
      ↓
Automation executed
      ↓
Outcome stored
```

If the same action succeeds repeatedly, it may eventually be promoted into an Operational Reflex.

---

## 3. LLM-Assisted Automation

This path is used when the problem is unknown or insufficiently understood.

```text
Unknown problem
      ↓
LLM Cognitive Layer
      ↓
Suggested execution plan
      ↓
Human approval
      ↓
Automation executed
      ↓
Outcome stored in Long-Term Memory
```

This is the most expensive and least deterministic path.

For that reason, it should be used only when necessary.

---

# Execution Plan

Automation should never be triggered as a raw command.

Every action should be represented as an execution plan.

An execution plan defines:

- Target system
- Workflow to execute
- Input parameters
- Expected outcome
- Risk level
- Approval requirement
- Rollback or fallback strategy
- Result collection method

Example:

```text
Action: collect_switch_port_diagnostics
Target: switch-01 / Ethernet1/17
Risk: low
Approval required: false
Expected result: interface status, logs, neighbour state
```

---

# Rundeck Execution Layer

The current execution implementation is based on Rundeck.

Rundeck provides:

- Job execution
- Runbook automation
- API-driven workflows
- Execution logs
- Access control
- Operational auditability

However, the architecture is not dependent on Rundeck.

The execution layer could be replaced by:

- AWX
- Ansible Automation Platform
- Kubernetes Jobs
- Prefect
- Airflow
- Custom execution services

The key principle is that execution technology is replaceable.

The decision model remains independent.

---

# Safety Model

Automation must be controlled according to risk and confidence.

## Low-Risk Reflex

A deterministic reflex with a low-risk action may execute automatically.

Example:

```text
Collect diagnostics from a failed interface.
```

## Medium-Risk Memory-Based Action

A candidate solution from Long-Term Memory may require validation or approval.

Example:

```text
Bounce a switch port after previous similar cases succeeded, but confidence is not yet high enough.
```

## High-Risk LLM-Generated Action

An action proposed by the LLM should require human approval.

Example:

```text
Apply a configuration change suggested after analysing an unknown incident.
```

---

# Feedback Loop

The execution result is critical.

Automation is not complete when a workflow finishes.

The platform must evaluate the outcome.

```text
Execution Result
      ↓
Success / Failure Analysis
      ↓
Update Long-Term Memory
      ↓
Increase or decrease confidence
      ↓
Promote to Reflex if success threshold is reached
```

This feedback loop is what allows the platform to evolve.

Successful repeated actions become deterministic reflexes.

Failed or inconsistent actions remain in Long-Term Memory.

Unknown actions may require further LLM reasoning.

---

# Why This Matters

The goal is not to automate everything with AI.

The goal is to reduce the amount of expensive reasoning required to operate infrastructure.

Automation becomes more valuable when it is connected to learning.

A repeated successful solution should not require repeated human reasoning or repeated LLM inference.

It should become a reflex.

---

# Design Principles

## Execution Is Separate From Decision

The AI Operations Engine decides.

The Automation Layer executes.

---

## Deterministic When Possible

Known and proven actions should be executed through deterministic workflows.

---

## Approval When Required

Risky, ambiguous or LLM-generated actions should require human approval.

---

## Learn From Every Execution

Every execution result should improve future decisions.

---

## Replaceable Execution Backend

Rundeck is an implementation choice, not an architectural dependency.

---

# Summary

The Automation Layer is the execution arm of the AI Operations Platform.

It transforms decisions into controlled actions, collects results and feeds those results back into Long-Term Memory.

Over time, repeated successful actions can be promoted into Operational Reflexes, reducing the need for human intervention and expensive LLM reasoning.

This is how the platform moves from automation to operational intelligence.
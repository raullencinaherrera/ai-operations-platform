<p align="center">
  <img src="../assets/diagrams/execution/execution-plans.png" width="100%">
</p>


# Execution Plans

## Overview

An Execution Plan is the contract between operational intelligence and infrastructure automation.

The AI Operations Engine never executes actions directly.

Instead, it produces an Execution Plan describing **what** should be done, **why** it should be done and **under which conditions** it may be executed.

This separation allows decision making and execution to evolve independently.

---

# Position in the Architecture

```text
Operational Event

        │

        ▼

AI Operations Engine

        │

        ▼

Execution Plan

        │

        ▼

Execution Layer
(Rundeck, Kubernetes, Ansible...)

        │

        ▼

Infrastructure
```

The Execution Plan is independent of the execution technology.

---

# Purpose

The Execution Plan standardises operational decisions.

Rather than sending platform-specific commands, the AI Operations Engine produces a structured description of the intended operation.

This provides:

- Technology independence
- Auditability
- Explainability
- Risk assessment
- Approval workflows
- Repeatable execution

---

# Execution Plan Structure

An Execution Plan typically contains the following sections.

## Metadata

General information describing the plan.

Examples:

- Plan identifier
- Creation time
- Decision source
- Incident reference
- Engine version

---

## Target

The infrastructure affected.

Examples:

- Host
- Cluster
- Storage array
- Switch
- Kubernetes namespace
- GPU node

---

## Objective

The operational goal.

Examples:

- Collect diagnostics
- Restart a service
- Replace failed hardware
- Verify configuration
- Gather logs
- Execute remediation

The objective describes the desired outcome rather than the implementation.

---

## Workflow

The workflow to be executed.

The Execution Plan does not contain implementation details.

Instead, it references a reusable operational workflow.

Example:

```text
Workflow:
collect_switch_port_diagnostics
```

The execution layer determines how that workflow is implemented.

---

## Parameters

Parameters required by the workflow.

Examples:

```yaml
device: switch-core-01
interface: Ethernet1/17
timeout: 30
```

---

## Risk Assessment

Every plan includes an assessment of operational risk.

Typical levels include:

- Low
- Medium
- High
- Critical

Risk influences approval requirements and execution policies.

---

## Approval Requirements

The plan defines whether execution may proceed automatically.

Examples:

```text
Automatic

Operator Approval

Change Management Approval
```

Approval policies are determined by Operational AI Governance.

---

## Expected Outcome

The expected operational result.

Examples:

- Interface diagnostics collected
- Service restarted
- Incident created
- Hardware information retrieved
- Configuration validated

Expected outcomes allow post-execution validation.

---

## Rollback Strategy

Whenever applicable, the plan includes rollback information.

Examples:

- Restore previous configuration
- Restart original service
- Cancel workflow
- Notify operator

Not every workflow requires rollback, but high-risk plans should define one.

---

# Plan Generation

Execution Plans may originate from different decision layers.

## Operational Reflex

The workflow is already known.

The plan is generated deterministically.

---

## Long-Term Memory

The workflow is selected from historical operational experience.

Confidence may require validation before execution.

---

## LLM Cognitive Layer

The workflow is proposed through cognitive reasoning.

Human approval is normally required before execution.

---

# Execution Independence

Execution Plans deliberately avoid implementation details.

The AI Operations Engine should never generate:

- Shell commands
- Python scripts
- API calls
- Vendor-specific syntax

Instead, it generates operational intent.

This allows the same plan to be executed by different execution technologies.

---

# Example

```yaml
execution_plan:

  objective:
    Collect switch diagnostics

  target:
    device: switch-core-01
    interface: Ethernet1/17

  workflow:
    collect_switch_port_diagnostics

  risk:
    Low

  approval:
    Automatic

  expected_result:
    Diagnostic bundle collected

  generated_by:
    Operational Reflex
```

---

# Execution Results

Every execution produces structured feedback.

Typical results include:

- Success
- Failure
- Partial success
- Execution duration
- Output artifacts
- Error messages

These results are returned to the AI Operations Engine.

---

# Learning

Execution Plans contribute directly to operational learning.

Successful executions strengthen confidence.

Failed executions reduce confidence.

Repeated successful outcomes may promote Long-Term Memory into an Operational Reflex.

The Execution Plan therefore becomes part of the platform's learning lifecycle.

---

# Design Principles

## Technology Independent

Execution Plans describe intent, not implementation.

---

## Explainable

Every action should have a clear operational objective.

---

## Auditable

Every execution should be traceable from decision to result.

---

## Reusable

The same workflow may be reused across multiple operational scenarios.

---

## Governed

Execution is always subject to Operational AI Governance policies.

---

# Summary

Execution Plans provide the bridge between operational intelligence and infrastructure automation.

They transform decisions into structured, governed and technology-independent operational intent.

This separation ensures that the AI Operations Engine focuses on deciding **what** should happen, while specialised execution platforms remain responsible for **how** those actions are carried out.
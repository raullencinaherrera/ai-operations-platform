<p align="center">
  <img src="../assets/diagrams/platform/architecture.png" width="100%">
</p>

# AI Operations Platform

## Overview

The AI Operations Platform is a governed operational intelligence architecture designed to combine deterministic automation, operational memory, AI-assisted reasoning, predictive analysis, execution control, and continuous learning.

The platform is not designed to replace operational teams or allow an LLM to act directly on infrastructure.

Its purpose is to:

- reduce operational noise
- accelerate incident resolution
- detect emerging failure scenarios
- recommend safe operational actions
- execute only through controlled orchestration layers
- learn from validated execution outcomes
- progressively convert proven solutions into deterministic behavior

The architecture separates reactive operations, predictive intelligence, execution, governance, and observability into independent but connected layers.

---

## Platform Vision

```text
Operational Signals
        │
        ▼
Event Intake and Normalization
        │
        ├───────────────────────────────┐
        │                               │
        ▼                               ▼
Reactive Engine                 Predictive Engine
        │                               │
        ├───────────────┬───────────────┤
                        ▼
               Governed Decision Layer
                        │
                        ▼
              Execution Plan Generator
                        │
                        ▼
            External Orchestration Layer
                        │
                        ▼
               Execution Feedback
                        │
                        ▼
          Operational Knowledge and Learning
                        │
                        ▼
             Analytics and Control Plane
```

---

## Core Architectural Principles

### 1. Deterministic Before Probabilistic

Known operational conditions should be handled through deterministic rules and validated reflexes before invoking AI reasoning.

### 2. AI Only With Context

The platform never sends raw operational errors directly to an LLM.

Before reasoning, it builds an enriched context using:

- normalized event data
- operational documentation
- historical memory
- topology and dependency information
- previous execution outcomes
- applicable policies and constraints

### 3. Decision and Execution Are Separated

The platform may recommend or generate an execution plan, but infrastructure changes are performed only through controlled external orchestrators such as Rundeck, Prefect, Ansible, or equivalent systems.

### 4. Learning Must Be Validated

The platform does not convert an AI recommendation directly into permanent automation.

Knowledge and automation evolve through:

```text
Recommendation
    ↓
Execution
    ↓
Observed Outcome
    ↓
Validation
    ↓
Knowledge Candidate
    ↓
Governance
    ↓
Human Approval
    ↓
Deterministic Behavior
```

### 5. Predictive Intelligence Must Be Evidence-Based

Predictive decisions are only generated when a known scenario is supported by observable evidence, validated causal relationships, and a measurable preventive objective.

### 6. Every Decision Must Be Auditable

Each decision must preserve:

- input signals
- matched rules
- memory references
- retrieved documentation
- reasoning result
- confidence level
- proposed action
- governance result
- execution outcome
- verification result

---

## Main Platform Domains

## 1. Signal and Event Layer

This layer receives operational signals from infrastructure, applications, automation platforms, monitoring systems, and business workflows.

Typical sources include:

- Prometheus
- Grafana alerts
- Zabbix
- Prefect
- Rundeck
- ServiceNow
- NVIDIA UFM
- NVIDIA BCM
- storage platforms
- network systems
- onboarding workflows
- customer and platform APIs

Responsibilities:

- ingest events
- normalize heterogeneous payloads
- assign event identifiers
- classify event type and severity
- attach source metadata
- preserve the original payload for auditability

---

## 2. Reactive Engine

The Reactive Engine handles operational events that have already occurred.

Its objective is to determine the safest and most effective response using the least complex decision mechanism available.

### Reactive Flow

```text
Operational Event
        ↓
Normalization
        ↓
Deterministic Rules
        ↓
Operational Memory
        ↓
Context Retrieval
        ↓
AI Reasoning, if required
        ↓
Reactive Decision
        ↓
Execution Plan
```

### Main Capabilities

- deterministic operational reflexes
- historical solution reuse
- documentation retrieval
- AI-assisted troubleshooting
- confidence scoring
- execution plan generation
- outcome-based learning
- controlled rule promotion

---

## 3. Predictive Engine

The Predictive Engine detects the early stages of validated operational failure scenarios before the final service impact occurs.

It does not attempt to predict every possible failure.

It works with known causal scenarios represented as structured operational knowledge.

### Predictive Flow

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

### Predictive Components

#### Scenario Trigger Detector

Detects early indicators associated with a known predictive scenario.

It determines whether an investigation should begin.

#### Investigation Engine

Collects additional evidence from metrics, topology, recent events, operational history, and system context.

Its purpose is to confirm or reject the initial hypothesis.

#### Scenario Evolution Engine

Estimates how the scenario may progress if no action is taken.

It evaluates the expected causal sequence, propagation path, and time horizon.

#### Impact Analyzer

Determines the potential blast radius across services, infrastructure, customers, clusters, dependencies, or business processes.

#### Preventive Decision Engine

Selects the safest available action to reduce the probability or impact of the predicted failure.

#### Recovery Target Generator

Defines measurable conditions that indicate the system has returned to an acceptable operational state.

#### Verification Engine

Validates whether the preventive action produced the intended result and whether the scenario remains active.

---

## 4. Operational Knowledge Layer

Operational Knowledge is the shared intelligence layer between the Reactive Engine and the Predictive Engine.

It contains validated operational understanding, including:

- known symptoms
- root causes
- successful remediations
- failure patterns
- dependencies
- causal relationships
- propagation paths
- preventive actions
- recovery conditions
- execution constraints
- governance requirements

### Knowledge Lifecycle

```text
Operational Incident
        ↓
Reactive Resolution
        ↓
Execution Feedback
        ↓
Validated Outcome
        ↓
Knowledge Candidate
        ↓
Governance and Human Review
        ↓
Operational Knowledge
        ├──────────────► Reactive Engine
        └──────────────► Predictive Engine
```

### Knowledge Types

The platform may distinguish between:

```text
Runbook Knowledge
Troubleshooting Knowledge
Deterministic Reflexes
Historical Incident Memory
Causal Patterns
Predictive Scenarios
Recovery Conditions
Operational Policies
Topology Relationships
```

---

## 5. Governed Decision Layer

The Governed Decision Layer evaluates whether a proposed reactive or preventive action is safe, authorized, and appropriate.

Typical checks include:

- action risk level
- required approval
- target environment
- affected systems
- maintenance window
- rollback availability
- customer impact
- confidence threshold
- rule conflicts
- policy violations
- execution permissions

### Decision Outcomes

```text
Approve Recommendation
Request Human Validation
Block Action
Request More Evidence
Generate Execution Plan
Escalate to Operations
```

---

## 6. Execution Plan Generator

The Execution Plan Generator converts a decision into an explicit operational plan.

An execution plan should include:

- selected action
- target system
- required parameters
- preconditions
- validation checks
- execution sequence
- rollback procedure
- timeout
- expected result
- recovery targets
- post-execution verification

The plan remains independent from the execution technology.

---

## 7. External Orchestration Layer

Infrastructure actions are executed outside the intelligence engine.

Possible orchestrators include:

- Rundeck
- Prefect
- Ansible Automation Platform
- Windmill
- Kubernetes Jobs
- cloud-native workflow engines
- internal automation APIs

### Key Principle

```text
The AI Operations Platform decides and plans.
The orchestration layer executes.
```

This separation improves:

- safety
- traceability
- access control
- rollback capability
- technology independence

---

## 8. Execution Feedback and Learning

Every executed action produces structured feedback.

### Feedback Flow

```text
Execution Plan
        ↓
External Orchestrator
        ↓
Execution Result
        ↓
Feedback Classification
        ↓
Memory Update
        ↓
Knowledge Candidate
        ↓
Rule or Scenario Promotion
```

### Feedback Data

Typical feedback includes:

- execution status
- start and end time
- logs
- changed resources
- observed metrics
- validation checks
- rollback status
- recovery target status
- human assessment

Learning is based on real execution outcomes, not on AI confidence alone.

---

## 9. Analytics and Control Plane

The Control Plane provides visibility into how the platform behaves.

It does not execute operational actions.

It measures:

- total processed events
- reactive resolution rate
- predictive scenario activation rate
- rule match rate
- memory reuse rate
- documentation coverage
- LLM usage rate
- execution success rate
- preventive action success rate
- recovery verification rate
- rule promotion rate
- unresolved event rate
- false predictive trigger rate
- human approval rate

### Control Plane Flow

```text
Reactive and Predictive Traces
        ↓
Analytics Store
        ↓
Metrics and Reports
        ↓
Dashboard
        ↓
Governance and Continuous Improvement
```

---

## End-to-End Reactive Scenario

```text
Prefect flow returns 401 Unauthorized
        ↓
Event normalized
        ↓
Authentication rule matched
        ↓
Operational documentation retrieved
        ↓
Token refresh action recommended
        ↓
Governance approves low-risk plan
        ↓
Rundeck executes credential refresh workflow
        ↓
Flow retried
        ↓
Execution succeeds
        ↓
Memory and analytics updated
```

---

## End-to-End Predictive Scenario

```text
Cooling flow rate starts decreasing
        ↓
Scenario Trigger Detector activates investigation
        ↓
Investigation confirms rising supply temperature
        ↓
Scenario Evolution predicts GPU thermal propagation
        ↓
Impact Analyzer identifies affected rack and workloads
        ↓
Preventive Decision Engine recommends workload reduction
        ↓
Recovery targets are defined
        ↓
External orchestrator applies the action
        ↓
Verification confirms temperatures are stabilizing
        ↓
Operational knowledge and analytics are updated
```

---

## Platform Boundaries

The AI Operations Platform is not:

- a monitoring replacement
- a CMDB replacement
- an orchestration replacement
- an unrestricted autonomous agent
- a direct infrastructure execution engine
- a generic chatbot for operations

The platform connects these systems and provides a governed intelligence layer above them.

---

## Suggested Repository Structure

```text
ai-operations-platform/
├── docs/
│   ├── architecture/
│   ├── reactive-engine/
│   ├── predictive-engine/
│   ├── governance/
│   └── operational-knowledge/
├── engine/
│   ├── reactive/
│   ├── predictive/
│   ├── knowledge/
│   ├── governance/
│   ├── planning/
│   ├── feedback/
│   └── analytics/
├── integrations/
│   ├── monitoring/
│   ├── orchestrators/
│   ├── cmdb/
│   └── llm/
├── scenarios/
├── examples/
├── tests/
└── README.md
```

The current implementation may remain distributed across separate repositories while this document represents the target platform architecture.

---

## Implementation Maturity Model

### Level 1 — Assisted Operations

- event normalization
- deterministic rules
- operational documentation retrieval
- AI-assisted recommendations
- human execution

### Level 2 — Governed Automation

- execution plan generation
- external orchestrator integration
- execution feedback
- approval workflows
- audit traces

### Level 3 — Learning Operations

- validated memory reuse
- rule promotion
- knowledge lifecycle
- analytics and governance metrics

### Level 4 — Predictive Operations

- early scenario detection
- causal investigation
- impact analysis
- preventive actions
- recovery target verification

### Level 5 — Adaptive Operations

- scenario improvement from validated outcomes
- cross-domain causal reasoning
- policy-aware optimization
- controlled autonomous execution for approved low-risk actions

---

## Current Strategic Direction

The platform evolves through two complementary paths:

```text
Reactive Intelligence
        ↓
Resolve incidents safely
        ↓
Capture validated operational knowledge
        ↓
Build causal understanding
        ↓
Predictive Intelligence
        ↓
Prevent incidents or reduce their impact
```

The key differentiator is not the use of an LLM.

The differentiator is the controlled transformation of operational experience into reusable, auditable, and progressively more deterministic intelligence.

---

## Summary

The AI Operations Platform provides a common architecture for:

- reactive incident handling
- predictive scenario detection
- governed decision-making
- external automation execution
- validated operational learning
- continuous performance measurement

Its objective is to create a system that does not merely react to operational events, but progressively understands how systems fail, how impact propagates, and how validated actions can safely reduce that impact.

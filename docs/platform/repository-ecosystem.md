<p align="center">
  <img src="../assets/diagrams/platform/repository-ecosystem.png" width="100%">
</p>

# Repository Ecosystem

## Overview

The AI Operations Platform is intentionally designed as a collection of independent repositories rather than a single monolithic application.

Each repository represents a well-defined architectural responsibility.

This separation allows every component to evolve independently while maintaining a simple, loosely coupled architecture.

The complete platform represents the operational lifecycle from event detection to autonomous infrastructure execution.

---

# Platform Overview

```text
                    AI Operations Platform

                               │

    ┌──────────────────────────┼──────────────────────────┐

    ▼                          ▼                          ▼

Observability            Decision Making            Infrastructure

                               │

                               ▼

                     AI Event Processor

                               │

                               ▼

                     AI Operations Engine

                               │

                               ▼

                  Execution Plan Generator

                               │

                               ▼

                  Rundeck Execution Layer

                               │

                               ▼

                      Infrastructure
```

---

# Repository Responsibilities

## GPU AI Ops Lab

Repository

```text
gpu-ai-ops-lab
```

Purpose

Provides a complete demonstration environment for the platform.

Responsibilities

- NVIDIA infrastructure simulation
- Prometheus metrics
- Grafana dashboards
- Alert generation
- End-to-end platform demonstration

This repository represents the observability layer of the platform.

---

## AI Event Processor

Repository

```text
ai-event-processor
```

Purpose

Receives operational events from external systems and transforms them into a common internal representation.

Responsibilities

- Receive webhooks
- Validate payloads
- Normalize events
- Enrich operational context
- Forward events to the AI Operations Engine

The Event Processor never makes operational decisions.

---

## AI Operations Engine

Repository

```text
ai-operations-engine
```

Purpose

Core intelligence layer of the platform.

Responsibilities

- Evaluate Operational Reflexes
- Query Long-Term Memory
- Invoke the LLM Cognitive Layer when required
- Produce operational decisions
- Learn from execution outcomes
- Promote operational knowledge into Operational Reflexes

This repository represents the operational brain of the platform.

---

## Execution Plan Generator

Repository

```text
execution-plan-generator
```

Purpose

Transforms operational decisions into structured execution plans.

Responsibilities

- Generate execution plans
- Assess operational risk
- Define workflow parameters
- Determine approval requirements
- Produce technology-independent operational intent

Execution Plans separate decision making from infrastructure execution.

---

## Rundeck Execution Layer

Repository

```text
rundeck-execution-layer
```

Purpose

Executes approved operational workflows.

Responsibilities

- Execute automation
- Run operational procedures
- Collect execution results
- Return execution status
- Provide auditability

The execution layer never decides what should happen.

It only executes approved plans.

---

## AI Operations Platform

Repository

```text
ai-operations-platform
```

Purpose

Provides the architectural documentation for the complete platform.

Contents include:

- Architecture
- Philosophy
- Knowledge Model
- Decision Engine
- Operational AI Governance
- Event Flow
- Observability
- Roadmap
- Use Cases

This repository describes the platform independently from its implementation.

---

# End-to-End Flow

The repositories collaborate to execute the complete operational lifecycle.

```text
Infrastructure Event

        │

        ▼

GPU AI Ops Lab
(or any monitoring platform)

        │

        ▼

AI Event Processor

        │

        ▼

AI Operations Engine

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

Knowledge Model
(Long-Term Memory / Operational Reflexes)
```

Each repository contributes a single architectural capability.

---

# Design Philosophy

The platform deliberately avoids combining all functionality into a single application.

Instead, each repository has one responsibility.

This approach provides:

- Loose coupling
- Independent evolution
- Easier testing
- Replaceable components
- Technology independence
- Clear architectural boundaries

The platform architecture is therefore based on collaboration rather than integration.

---

# Repository Independence

Each repository can evolve independently.

Examples include:

- Replacing Rundeck with another execution engine.
- Supporting additional observability platforms.
- Introducing different LLM providers.
- Extending the Knowledge Model.
- Improving the Decision Engine.

These changes can be introduced without redesigning the overall architecture.

---

# Complete Operational Lifecycle

Together, the repositories implement the complete operational lifecycle.

```text
Observe

↓

Understand

↓

Decide

↓

Plan

↓

Execute

↓

Learn

↓

Improve
```

Every repository contributes to one stage of this lifecycle.

---

# Summary

The AI Operations Platform is intentionally composed of specialised repositories rather than a monolithic application.

Each repository performs a single responsibility within the operational lifecycle, allowing the platform to evolve incrementally while maintaining a clean, modular architecture.

Together, these repositories form a complete AI Operations Platform capable of transforming infrastructure events into continuously improving operational intelligence.
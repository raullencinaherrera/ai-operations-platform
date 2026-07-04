<p align="center">
  <img src="docs/diagrams/architecture.png" width="100%">
</p>

# Architecture

## Overview

The AI Operations Platform is designed to transform operational events into increasingly efficient operational responses.

The core architectural idea is simple:

> The platform should use the cheapest reliable form of intelligence available.

Not every problem requires an LLM.  
Not every event requires cognitive reasoning.  
Some problems are unknown. Some are statistically familiar. Others are so well understood that they should become deterministic reflexes.

The platform is built around this progression:

```text
Unknown Problem
        ↓
LLM Cognitive Reasoning
        ↓
Long-Term Memory
        ↓
Validated Solution Pattern
        ↓
Operational Reflex
        ↓
Deterministic Action
```

The long-term goal is to reduce operational cost, reduce human intervention and reduce unnecessary AI inference by converting repeated successful solutions into deterministic operational reflexes.

---

# High-Level Architecture

```text
                  Observability Platform
             Grafana • Datadog • Zabbix • Other
                            │
                            ▼
                    Operational Event
                            │
                            ▼
                    AI Event Processor
              Normalize • Validate • Enrich
                            │
                            ▼
                  AI Operations Engine
                            │
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
Operational Reflexes   Long-Term Memory   LLM Cognitive Layer
 Deterministic Rules   Historical Cases    Unknown Problems
        │                   │                   │
        └───────────────────┼───────────────────┘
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
                 Infrastructure Automation
                            │
                            ▼
                    Execution Result
                            │
                            ▼
                   Learning & Promotion
```

---

# Core Concept

The AI Operations Platform is not an LLM wrapper.

It is an operational intelligence system composed of three decision layers.

---

## 1. Operational Reflexes

Operational Reflexes are deterministic rules used when a problem is highly known and its solution has been validated repeatedly.

A reflex represents the most mature form of operational knowledge.

Characteristics:

- Deterministic
- Fast
- Low cost
- Explainable
- Repeatable
- Suitable for automation
- Does not require LLM reasoning

Example:

```text
If event pattern X appears
and context matches Y
and solution Z has succeeded N times
then execute action Z
```

A reflex is not created because a similar issue happened once.

A reflex is created only when a solution has been successfully applied enough times to become operationally reliable.

---

## 2. Long-Term Memory

Long-Term Memory stores historical operational experience.

It contains problems that have occurred before, but where the solution is not yet deterministic.

This may happen because:

- Several different actions were tried
- Outcomes were inconsistent
- Context varied between incidents
- Human approval was required
- Confidence is not high enough

Long-Term Memory is useful for comparison, recommendation and learning, but it is not enough to create an automatic deterministic response.

A problem remains in Long-Term Memory until one solution proves successful enough times to be promoted into an Operational Reflex.

---

## 3. LLM Cognitive Layer

The LLM Cognitive Layer is used when the platform faces a problem that is not known in the reflex layer and does not have enough useful historical knowledge in Long-Term Memory.

This is the most expensive form of reasoning.

It should be used only when cognitive effort is required.

Typical uses:

- Unknown incidents
- Ambiguous context
- Root cause exploration
- Natural language interpretation
- Documentation analysis
- Recommendation generation
- New execution plan creation

The objective is not to call the LLM for every event.

The objective is to use the LLM to solve unknown or ambiguous situations and then capture the result so that future events can be handled more efficiently.

---

# Decision Hierarchy

Every incoming event follows a hierarchical decision process.

```text
Incoming Event
      │
      ▼
Normalize and Enrich
      │
      ▼
Check Operational Reflexes
      │
      ├── Reflex found
      │       ▼
      │   Deterministic decision/action
      │
      ▼
Check Long-Term Memory
      │
      ├── Similar cases found
      │       ▼
      │   Recommend / validate / request approval
      │
      ▼
Call LLM Cognitive Layer
      │
      ▼
Generate new reasoning
      │
      ▼
Store result in Long-Term Memory
      │
      ▼
Promote to Reflex after repeated success
```

This hierarchy is central to the architecture.

The platform becomes more valuable as more problems move from LLM reasoning to memory, and from memory to reflexes.

---

# Knowledge Maturity Model

```text
Unknown
   │
   ▼
Reasoned by LLM
   │
   ▼
Stored in Long-Term Memory
   │
   ▼
Validated through repeated successful outcomes
   │
   ▼
Promoted to Operational Reflex
   │
   ▼
Executed deterministically
```

This model reduces:

- LLM usage
- Inference cost
- Latency
- Human operational workload
- Decision variability

and increases:

- Predictability
- Explainability
- Automation safety
- Operational consistency

---

# Component Responsibilities

## AI Event Processor

The AI Event Processor receives events from observability or monitoring platforms.

Responsibilities:

- Receive webhooks
- Validate payloads
- Normalize event structure
- Extract relevant metadata
- Remove vendor-specific noise
- Prepare the event for the AI Operations Engine

It does not decide what action should be taken.

---

## AI Operations Engine

The AI Operations Engine is the core decision system.

Responsibilities:

- Check for existing Operational Reflexes
- Query Long-Term Memory
- Call the LLM Cognitive Layer when required
- Produce operational decisions
- Generate or request execution plans
- Store outcomes
- Promote repeated successful solutions into reflexes

Its objective is to reduce the need for expensive reasoning over time.

---

## Execution Plan Generator

The Execution Plan Generator converts a decision into a structured plan.

Responsibilities:

- Define the workflow to execute
- Define parameters
- Define expected results
- Define risk level
- Define approval requirements

---

## Rundeck Execution Layer

The Rundeck Execution Layer executes approved operational workflows.

Responsibilities:

- Run diagnostics
- Execute remediation
- Return execution results
- Provide auditability
- Keep execution separated from decision logic

---

# Architectural Principle

The platform follows one key principle:

> Never use cognitive reasoning when a deterministic operational reflex is available.

This is what makes the platform economically sustainable.

AI is not used as a default execution path.

AI is used to create knowledge.

That knowledge becomes memory.

Repeatedly successful memory becomes reflex.

Reflex enables low-cost autonomous operation.

---

# Summary

The AI Operations Platform is built to evolve operational knowledge.

It starts with events, uses AI only when cognitive reasoning is required, stores experience in Long-Term Memory, and promotes repeatedly successful solutions into deterministic Operational Reflexes.

This architecture is designed to reduce operational cost, reduce dependence on direct human intervention, and create an increasingly autonomous operations platform where humans supervise the intelligence system rather than manually executing every operational process.
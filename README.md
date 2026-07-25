<p align="center">
  <img src="docs/assets/diagrams/platform/platform-overview.png" width="100%">
</p>

# AI Operations Platform

> A governed operational intelligence platform that combines reactive incident handling, predictive scenario detection, deterministic automation, operational knowledge, and AI-assisted reasoning.

## Purpose

The objective is not to maximize AI usage. The objective is to use the cheapest reliable form of intelligence available and convert validated operational experience into reusable, auditable behavior.

```text
Unknown Problem
        ↓
AI-Assisted Reasoning
        ↓
Validated Operational Experience
        ↓
Long-Term Memory and Causal Knowledge
        ↓
Operational Reflexes and Predictive Scenarios
        ↓
Safer, Faster and More Deterministic Operations
```

## Platform Architecture

```mermaid
flowchart TD
    S[Operational Signals] --> E[Event Intake and Normalization]
    E --> R[Reactive Engine]
    E --> P[Predictive Engine]
    R --> G[Governed Decision Layer]
    P --> G
    G --> EP[Execution Plan Generator]
    EP --> X[External Orchestration Layer]
    X --> I[Infrastructure Action]
    I --> F[Execution Feedback]
    F --> K[Operational Knowledge and Learning]
    K --> R
    K --> P
    R --> C[Analytics and Control Plane]
    P --> C
    F --> C
```

## Two Complementary Engines

### Reactive Engine

Resolves operational conditions that have already occurred through a hierarchy of:

1. Operational Reflexes
2. Long-Term Memory
3. Context Retrieval
4. AI-Assisted Reasoning, only when required

### Predictive Engine

Detects the early stages of validated causal scenarios through:

1. Scenario Trigger Detection
2. Investigation
3. Scenario Evolution
4. Impact Analysis
5. Preventive Decision
6. Recovery Target Generation
7. Verification

Both engines share governance, execution planning, operational knowledge, feedback, and observability.

## Repository Ecosystem

| Repository | Responsibility |
|---|---|
| **gpu-ai-ops-lab** | End-to-end laboratory and scenario simulation. |
| **ai-event-processor** | Vendor-independent event normalization and enrichment. |
| **ai-operations-engine** | Reactive and predictive decision intelligence. |
| **execution-plan-generator** | Converts governed decisions into technology-independent execution plans. |
| **rundeck-execution-layer** | Executes approved workflows and returns structured results. |
| **ai-operations-platform** | Platform architecture, principles, governance, and design documentation. |

## Core Principles

- Deterministic before probabilistic
- AI only with approved context
- Decision and execution are separated
- Learning is based on real outcomes
- Promotion requires governance and human validation
- Predictive decisions require evidence and measurable recovery targets
- Every decision and action must be auditable

## Documentation

Start with the [documentation index](docs/README.md).

Key documents:

- [Platform Architecture](docs/platform/architecture.md)
- [Reactive Engine](docs/engines/reactive-engine.md)
- [Predictive Engine](docs/engines/predictive-engine.md)
- [Operational AI Governance](docs/governance/ai-governance.md)
- [Knowledge Model](docs/knowledge/knowledge-model.md)
- [Execution Plans](docs/execution/execution-plans.md)
- [Operational Intelligence Observability](docs/observability/operational-intelligence.md)
- [Roadmap](docs/platform/roadmap.md)

## Repository Structure

```text
.
├── README.md
└── docs/
    ├── README.md
    ├── platform/
    ├── engines/
    ├── knowledge/
    ├── governance/
    ├── execution/
    ├── lifecycle/
    ├── observability/
    ├── use-cases/
    └── assets/diagrams/
```

## Final Thought

The platform should not reason forever.

Every successful decision should become knowledge. Every validated pattern should become either a deterministic Operational Reflex or a governed Predictive Scenario. The result is an operational system that becomes safer, faster, more explainable, and less dependent on expensive reasoning over time.

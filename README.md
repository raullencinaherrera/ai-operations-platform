<p align="center">
  <img src="docs/diagrams/platform-overview.png" width="100%">
</p>

# AI Operations Platform

> Building an operational intelligence platform that learns from experience, reduces AI costs and transforms successful operational reasoning into deterministic automation.

---

## Why?

Modern infrastructure is becoming increasingly autonomous.

However, most AI-powered operations platforms still rely on expensive reasoning for problems they have already solved hundreds of times.

Imagine asking an experienced engineer the same question every day.

Eventually, the answer becomes instinctive.

Humans develop reflexes.

Why shouldn't AI?

The purpose of this platform is not simply to apply AI to operations.

It is to continuously transform expensive cognitive reasoning into reusable operational knowledge, and eventually into deterministic Operational Reflexes.

As the platform learns, it should require **less AI**, not more.

---

## The Vision

The platform follows a simple philosophy.

```text
Unknown Problem

        │

        ▼

LLM Cognitive Reasoning

        │

        ▼

Long-Term Memory

        │

Repeated Successful Outcomes

        │

        ▼

Operational Reflex

        │

        ▼

Deterministic Automation
```

Every solved problem should become cheaper to solve next time.

Eventually, common operational incidents should no longer require an LLM at all.

---

## Platform Architecture

The platform is composed of independent components, each responsible for a specific stage of the operational lifecycle.

```mermaid
flowchart TD

    %% Entry point
    A[Infrastructure / Platform Events] --> B[AI Event Processor]

    %% Event processing
    B --> C[Normalize, validate and enrich event]
    C --> D[AI Operations Engine]

    %% Governance wrapper
    G[Operational AI Governance] -. governs .-> D

    %% Decision hierarchy
    D --> R{Operational Reflex available?}

    R -->|Yes| R1[Deterministic decision<br/>No LLM required]

    R -->|No| M{Long-Term Memory match?}

    M -->|Yes| M1[Candidate solution<br/>Confidence evaluation]

    M -->|No| L[LLM Cognitive Layer<br/>Unknown problem reasoning]

    %% Learning path
    L --> LM[Store new operational experience<br/>in Long-Term Memory]
    M1 --> P[Promotion Engine]
    LM --> P

    P --> T{Promotion threshold reached?}
    T -->|Yes| OR[Create / update Operational Reflex]
    T -->|No| KEEP[Keep as Long-Term Memory]

    %% Execution planning
    R1 --> EP[Execution Plan Generator]
    M1 --> EP
    L --> EP

    EP --> X[Rundeck Execution Layer]
    X --> I[Infrastructure Action]

    %% Results and learning
    I --> RES[Execution Result]
    RES --> P
    RES --> O[Operational Intelligence Observability]

    %% Observability
    O -. measures .-> D
    O -. tracks .-> P
    O -. tracks .-> X

    %% Final loop
    OR -. future events use reflex .-> R
```

Each component is developed as an independent repository.

Together they form a complete AI Operations Platform.

---

## Repository Ecosystem

| Repository | Responsibility |
|------------|----------------|
| **gpu-ai-ops-lab** | End-to-end laboratory demonstrating the complete platform. |
| **ai-event-processor** | Vendor-independent event normalization and enrichment. |
| **ai-operations-engine** | Decision engine combining Operational Reflexes, Long-Term Memory and LLM reasoning. |
| **execution-plan-generator** | Converts operational decisions into governed execution plans. |
| **rundeck-execution-layer** | Executes approved workflows through Rundeck. |
| **ai-operations-platform** | Architecture, philosophy and design documentation. |

---

## Key Concepts

Unlike traditional AIOps platforms, this architecture distinguishes three levels of operational intelligence.

### Operational Reflexes

Deterministic responses for highly validated operational situations.

No AI reasoning required.

---

### Long-Term Memory

Historical operational knowledge that has not yet become deterministic.

The platform learns from experience.

---

### LLM Cognitive Layer

Used only when operational knowledge is insufficient.

AI performs reasoning only when necessary.

---

## Governance

Artificial Intelligence is never allowed to operate without boundaries.

Operational decisions are governed through deterministic policies defining:

- when AI may be used
- what knowledge it may access
- when human approval is required
- how knowledge becomes trusted
- when a solution becomes an Operational Reflex

---

## Measuring Success

The objective is **not** to maximize AI usage.

Success is measured by metrics such as:

- increasing Operational Reflex usage
- decreasing LLM dependency
- reducing inference cost
- increasing successful knowledge promotion
- reducing Mean Time To Resolution (MTTR)

A mature platform should solve more problems with less AI.

---

## Documentation

The architecture is documented in detail.

- Architecture
- Decision Engine
- Operational AI Governance
- Event Flow
- Observability
- Philosophy
- Roadmap

The repository also includes practical use cases demonstrating how identical operational events can follow different decision paths depending on the maturity of the platform's operational knowledge.

---

## Final Thought

Most AI systems try to become more intelligent.

This platform tries to become less dependent on intelligence.

Every successful decision should become knowledge.

Every validated piece of knowledge should become a reflex.

Every new reflex permanently reduces the operational cost of AI.

That is the long-term vision behind the AI Operations Platform.
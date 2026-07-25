# AI Operations Platform Documentation

This repository contains the platform-level architecture and design documentation for the AI Operations ecosystem.

Implementation details remain in the specialized repositories. These documents define responsibilities, boundaries, contracts, flows, governance, and the relationship between components.

## Platform

- [Platform Architecture](platform/architecture.md)
- [Philosophy](platform/philosophy.md)
- [Repository Ecosystem](platform/repository-ecosystem.md)
- [Roadmap](platform/roadmap.md)

## Intelligence Engines

- [Reactive Engine](engines/reactive-engine.md)
- [Predictive Engine](engines/predictive-engine.md)

## Operational Knowledge

- [Knowledge Model](knowledge/knowledge-model.md)
- [Knowledge Promotion Lifecycle](knowledge/promotion-lifecycle.md)

## Governance

- [Operational AI Governance](governance/ai-governance.md)

## Execution

- [Automation](execution/automation.md)
- [Execution Plans](execution/execution-plans.md)

## Lifecycle

- [Operational Event Lifecycle](lifecycle/event-lifecycle.md)

## Observability and Economics

- [Operational Intelligence Observability](observability/operational-intelligence.md)
- [Cost Optimization](observability/cost-optimization.md)

## Use Cases

- [Disk Failure](use-cases/disk-failure.md)
- [NVIDIA Firmware Upgrade Error](use-cases/nvidia-firmware-upgrade-error.md)
- [Switch Port Link Down](use-cases/switch-port-link-down.md)

## Diagram Organization

Diagrams are stored under `docs/assets/diagrams/` and grouped by the same architectural domain as their documents:

```text
assets/diagrams/
├── platform/
├── engines/
├── knowledge/
├── governance/
├── execution/
├── observability/
└── lifecycle/
```

The Predictive Engine currently uses Mermaid and text diagrams in its document. A dedicated image can be added later at:

```text
docs/assets/diagrams/engines/predictive-engine.png
```

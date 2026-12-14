# Security-Aware Resource Management and Application Isolation in Programmable Quantum Networks

**Independent research | Status: In progress — research design phase**

## Abstract
Programmable quantum network nodes must coordinate classical application execution with scarce quantum resources, including quantum memories and entanglement generation opportunities. This project investigates whether application-level authorization and resource-aware admission control can improve service availability under unauthorized requests and resource exhaustion workloads. A QNodeOS-inspired architecture will be evaluated through discrete-event simulation, comparing an unsecured baseline with a policy-enforced controller.

## Research question
How do application authorization, per-application quotas and rate-aware admission control affect legitimate request completion, latency and quantum resource utilization under adversarial workloads?

## Proposed architecture
```mermaid
flowchart TD
 A[Legitimate applications] --> B[Classical request interface]
 C[Adversarial workload] --> B
 B --> D[Identity and authorization checks]
 D --> E[Admission control and quotas]
 E --> F[Resource scheduler]
 F --> G[Simulated quantum network nodes]
 G --> H[Entanglement service]
 E --> I[Audit and metrics]
 H --> I
```

## Experimental methodology
- Build a two-node entanglement-service baseline using Python and, subject to integration feasibility, SeQUeNCe.
- Compare identical workloads with and without security controls.
- Model unauthorized requests and resource exhaustion from an authorized but abusive application.
- Hold physical parameters and random seeds constant across paired runs; vary offered load and attack intensity.
- Measure unauthorized acceptance, legitimate completion, latency, resource occupancy and entanglement generation success separately.
- Report assumptions, reproducibility instructions and limitations.

## Scope and limitations
This is a simulation-based study, not an implementation or security audit of QNodeOS. Classical authorization is modeled at the application interface; quantum-state confidentiality and hardware side channels are outside the initial scope. A satellite-assisted intermittent-link scenario is a planned extension, not a completed experiment. Research novelty remains to be established through literature review.

## Research documentation
- [Research design and threat model](docs/research-design.md)
- [Seven-day implementation roadmap](docs/roadmap.md)

## Selected literature
- Delle Donne et al., *An operating system for executing applications on quantum network nodes*, Nature (2025). https://doi.org/10.1038/s41586-025-08704-w
- *Qoala: an Application Execution Environment for Quantum Internet Nodes* (2025). https://arxiv.org/abs/2502.17296
- Satoh et al., *Attacking the Quantum Internet* (2020). https://arxiv.org/abs/2005.04617
- *Layer-Wise Security Framework and Analysis for the Quantum Internet* (2025). https://arxiv.org/abs/2501.06989
- *SeQUeNCe: A Customizable Discrete-Event Simulator of Quantum Networks*. https://arxiv.org/abs/2009.12000
- Liao et al., *Satellite-to-ground quantum key distribution*, Nature (2017). https://doi.org/10.1038/nature23655

## Current status
Research question and initial experimental design documented. Simulator implementation, tests, experiments and results are pending. No experimental findings are claimed.

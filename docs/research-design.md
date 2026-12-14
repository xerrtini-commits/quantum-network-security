# Research design

## Hypotheses
H1: Authorization reduces unauthorized admission.
H2: Per-application quotas improve legitimate completion under resource exhaustion.
H3: Admission controls introduce measurable trade-offs in latency and utilization.

## Threat model
The controller and simulated physical devices are trusted. Applications may submit unauthorized requests or generate excessive requests using valid identities. Identity is modeled as a trusted input; cryptographic authentication is not yet implemented. Compromised controllers, physical tampering and quantum-state attacks are excluded.

## Experimental conditions
Compare baseline, authorization-only, and authorization-plus-quota policies. Use benign, unauthorized-request and authorized-flood workloads. Repeat paired trials with fixed seeds and matched network parameters. Document the resource capacity, arrival distributions, queue discipline, link success probability and quota parameters before running experiments.

## Metrics
- Unauthorized acceptance: accepted unauthorized requests / submitted unauthorized requests.
- Legitimate completion: completed legitimate requests / submitted legitimate requests.
- Latency: time from submission to completion for completed legitimate requests; report incomplete requests separately.
- Utilization: occupied resource-time / available resource-time.
- Entanglement success: successful generation attempts / total generation attempts.
- False rejection: rejected legitimate requests / submitted legitimate requests.

Report undefined ratios as not applicable. Report uncertainty across independent seeds. Distinguish classical admission outcomes from physical entanglement outcomes.

## Optional satellite extension
Introduce a time-dependent link availability schedule and evaluate the same policies under intermittent connectivity. This is an abstraction, not a validated orbital or satellite QKD model.

## Status
Proposed protocol; no experiments have been run.

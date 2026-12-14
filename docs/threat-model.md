# Threat model

## Assets and trust boundary
Protect availability of entanglement-generation slots, legitimate application service and resource ownership. The simulated controller, device model and identity attribution are trusted. Application requests cross a policy boundary before entering the scheduler.

## Workloads
- Benign: two legitimate applications request service.
- Unauthorized: a third application lacks permission but submits requests.
- Authorized exhaustion: the third application has valid permission but generates excessive demand.

All workloads are synthetic and confined to the local simulator.

## Controls
Compare FIFO baseline, authorization-only, and authorization plus per-application outstanding-request quotas. Count rejected requests explicitly. Authentication is assumed through trusted identity labels, not implemented cryptographically. Quotas provide resource isolation only, not proof of quantum-state confidentiality.

## Exclusions
Compromised controllers, physical tampering, side channels, identity forgery and quantum-state attacks. No claim of vulnerabilities in the actual QNodeOS implementation.

See [research design](research-design.md) for hypotheses and metrics.

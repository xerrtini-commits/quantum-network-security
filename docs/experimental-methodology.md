# Proposed experimental methodology

Status: protocol draft; no results yet.

## Initial parameters
Two nodes, two legitimate applications and one adversarial application. Four memory slots per node, paired allocation across nodes, illustrative independent attempt success probability 0.3, attempt duration 10 ms, 100 s observation window, 30 independent seeds, FIFO scheduling, maximum two outstanding requests per application in quota configuration. These are synthetic starting values, not hardware measurements.

## Design
Compare baseline, authorization-only and authorization-plus-quota policies across benign, unauthorized and authorized-flood workloads. Generate identical arrival traces for paired policy comparisons. Use independent random streams for workload generation and service outcomes. Define outstanding requests as queued plus active; release quota on completion or cancellation. Specify arrival rates, retry limits, queue capacity and event ordering before experiments. Sweep offered load, resource capacity and attempt probability. Record unfinished requests at the observation cutoff.

## Metrics
Legitimate completion = completed legitimate / submitted legitimate; unauthorized acceptance = admitted unauthorized / submitted unauthorized; false rejection = rejected legitimate / submitted legitimate. Latency is completion minus arrival for completed legitimate requests; report unfinished counts alongside latency. Utilization is occupied slot-time / available slot-time. Entanglement success is successful attempts / total attempts. Undefined ratios are NA. Report per-application service and paired differences with uncertainty across seeds.

## Hypotheses
H1: authorization reduces unauthorized admission (policy correctness).
H2: quotas improve legitimate completion under exhaustion.
H3: controls introduce latency/utilization trade-offs.
H4 (optional): intermittent links alter policy effectiveness.

## Implementation and reproducibility
Python, pytest, NumPy, pandas and Matplotlib. Evaluate SeQUeNCe integration feasibility; fallback is a lightweight discrete-event abstraction, not a physically validated simulator. Save configuration, seeds, raw results, plotting scripts and dependency versions. Test capacity conservation, quota enforcement, reproducibility and event accounting. Satellite extension only after core evaluation; use an explicitly synthetic availability schedule.

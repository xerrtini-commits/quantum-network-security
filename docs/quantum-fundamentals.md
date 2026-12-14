# Quantum networking fundamentals

A pure qubit has state $|\\psi\\rangle=\\alpha|0\\rangle+\\beta|1\\rangle$, with squared amplitude magnitudes summing to one. Computational-basis measurement yields outcomes according to those squared magnitudes. Superposition permits interference; it is not merely classical uncertainty.

Entanglement describes nonseparable joint quantum states. A Bell pair provides correlated measurement outcomes but cannot transmit information faster than light. Standard single-qubit teleportation consumes shared entanglement and requires two classical bits.

The no-cloning theorem prohibits perfect copying of arbitrary unknown quantum states. Decoherence limits useful quantum storage; a simple exponential coherence model is illustrative rather than a full fidelity model.

Quantum networks combine classical coordination with quantum channels and devices. Entanglement generation can be probabilistic and resources are finite. QNodeOS separates classical application execution (CNPU), quantum execution coordination (QNPU) and quantum hardware (QDevice). Our controller is inspired by this architecture, not a modification of QNodeOS.

The initial experiment abstracts entanglement generation as a resource service. It does not simulate arbitrary quantum states, teleportation or decoherence unless explicitly extended and validated.

Further reading: [QNodeOS](https://doi.org/10.1038/s41586-025-08704-w), [SeQUeNCe](https://arxiv.org/abs/2009.12000).

# Limitations

- **Abstraction level.** Networks use a heralded-link model, not photon-level generation; protocol speed-ups over
  SeQUeNCe and QuNetSim partly reflect less modelled detail.
- **Decoder accuracy.** Union-find has more logical failures than MWPM (about 20 % at these sizes); code-capacity
  noise only, no circuit-level noise.
- **Few-qubit engine.** `QState` is exact but limited to six qubits; protocols are emulated pair by pair.
- **Finite-size security.** The decoy analysis uses Gaussian 5σ fluctuation bounds, not a composable finite-key
  proof with ε accounting for every step.
- **Twins.** QPUTwin results are as faithful as its calibrations; wide circuits fall back to CLOPS timing.
- **NetSquid** is compared through its published result only.

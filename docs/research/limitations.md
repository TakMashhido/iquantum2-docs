# Limitations

- **Abstraction level.** Networks use a heralded-link model, not photon-level generation; protocol speed-ups over
  SeQUeNCe and QuNetSim partly reflect less modelled detail.
- **Decoder accuracy.** Union-find has more logical failures than MWPM (about 20 % at these sizes); code-capacity
  noise only, no circuit-level noise.
- **Few-qubit engine.** `QState` is exact but limited to six qubits; protocols are emulated pair by pair.
- **Finite-size security.** The decoy analysis uses Gaussian 5σ fluctuation bounds, not a composable finite-key
  proof with ε accounting for every step.
- **Twins.** QPUTwin results are as faithful as its calibrations; wide circuits fall back to CLOPS timing. Against
  GHZ states measured on four of the devices, the twins miss the absolute fidelity by −0.18 to +0.61 and keep
  the order of the two IBM devices but rank IQM Emerald below IBM Nighthawk, the reverse of the hardware; see [How faithful are the twins?](../concepts/digital-twins.md#how-faithful-are-the-twins).
  No published study gives the hardware time of single jobs, so twin timing is checked only against the twins' own
  models.
- **NetSquid** is compared through its published result only.

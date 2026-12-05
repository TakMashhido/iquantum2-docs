# Quantum networks

A `QuantumNetwork` is a graph of nodes (memories with a coherence time, swap success and swap factor) and fibre
channels (length, attenuation, attempt rate, source fidelity, detector efficiency). A `QuantumNetworkEntity` serves
`EntanglementRequest`s on the simulation clock: it generates elementary links by repeated heralded attempts, stores
them in decohering memories, swaps along the route, optionally purifies (BBPSSW), discards pairs past a cutoff or
below a fidelity threshold, and delivers end-to-end pairs with their time and fidelity.

| Physics | Model |
|---|---|
| Link success | \(p = 10^{-\alpha L/10}\,\eta_d^2\) per attempt |
| Attempt time | \(\max(1/f, L/c_\text{fibre})\) |
| Swap (Werner) | \(w = w_1 w_2 \lambda\), \(F = (3w+1)/4\) — exact for Werner pairs |
| Decoherence | \(w \to w\,e^{-t/T_A} e^{-t/T_B}\) |
| Purification | BBPSSW success and output fidelity (Dür–Briegel) |
| Key rate | BB84 secret fraction \(1-2h(Q)\) of the delivered pairs |

The swap bookkeeping is exact: against an independent density-matrix calculation it agrees to \(10^{-14}\)
(closed form) and \(3\times10^{-10}\) (simulated), where SeQUeNCe's default product rule drifts by up to 0.25
([comparison](../research/comparison.md)).

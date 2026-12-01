# Quantum communication

`org.iquantum.qcomm` emulates protocols **qubit by qubit** on `QState`, an exact density-matrix engine for up to six
qubits, so channel noise, measurement and eavesdropping act on real quantum states.

<figure markdown>
![BB84 pipeline](../assets/diagrams/bb84_pipeline.svg){ .iq-figure }
<figcaption>Photon-level BB84: the quantum stage runs per pulse, the classical stage per block. Step 6 uses finite-size decoy-state bounds.</figcaption>
</figure>


| Protocol | Class | Highlights |
|---|---|---|
| BB84 | `BB84` | Single photons or weak coherent pulses with vacuum + weak decoys; sifting; QBER on a disclosed sample; decoy-state estimation with 5σ finite-size bounds; Cascade; hash verification; Toeplitz privacy amplification |
| E91 | `E91` | CHSH test from the same pairs as the key; device-independent fraction \(1-h\big(\tfrac{1}{2}+\tfrac{1}{2}\sqrt{(S/2)^2-1}\big)\) |
| Teleportation, superdense coding, swapping | `EntanglementApplications` | Monte-Carlo estimates on Werner pairs, matching closed forms |
| Authentication | `WegmanCarterMac` | Polynomial hashing over GF(2⁶¹−1) with one-time-pad tags |
| QKD on the clock | `QkdLinkEntity` | A SimEntity producing BB84 blocks; other entities `request(bits, onGranted)` key |

**Finite-size decoy bounds.** The asymptotic decoy estimators overestimate the single-photon fraction when counts
are low (13 % at 150 km with 2×10⁷ pulses, found by the ground-truth audit). Every measured gain is therefore moved
5 standard deviations against Alice and Bob (Ma, Qi, Zhao and Lo, PRA 72, 012326, 2005) before estimating
\(Y_1\) and \(e_1\).

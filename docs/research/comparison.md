# State-of-the-art comparison

## Digital twins against the attribute model (E10) {#twins}

iQuantum times a QTask as `layers × shots / CLOPS` and produces no output state. E10 runs 63 abstract QTasks (2, 5
and 10 qubits × 5, 20 and 60 layers, 1 000 shots) on the seven QPUTwin twins and compares the twin's hardware time and
fidelity with that model, fed with the CLOPS estimated from each twin's calibration.

<figure markdown>
![Twins against the attribute model](../assets/figures/F11_twin_vs_attribute_model.svg){ .iq-figure }
<figcaption>(a) Hardware time from the twin against the attribute model, with the factor-of-three band; (b) Hellinger
fidelity at 20 layers, which the attribute model cannot provide.</figcaption>
</figure>

The model departs from the twins' estimates by up to 6.7× too long and 3.7× too short (median factor 1.8). Both are
models, so this is its error relative to each device's calibration, not to a measured run. It ignores
circuit width (IonQ Forte: 2.9 s for 2 qubits, 14.4 s for 10 at five layers) and fixed per-job cost (IBM Nighthawk
takes about 4.0 s for every task; the model predicts 2.2–26.7 s). The twins report Hellinger fidelities from 0.9999
down to 0.26.

<figure markdown>
![Twins in the loop](../assets/figures/F9_twins_in_the_loop.svg){ .iq-figure }
<figcaption>GHZ-5 on every twin: (a) Hellinger fidelity, (b) hardware time on the clock, (c) CHSH value at
calibrated and five-fold noise.</figcaption>
</figure>

## Quantum networks (E3) {#networks}

Against SeQUeNCe 1.3.1 on linear chains of 10 km hops (ideal swaps in both), and NetSquid's published result.

--8<-- "docs/research/_tables/e3.md"

<figure markdown>
![Networks](../assets/figures/F4_network_vs_sequence_netsquid.svg){ .iq-figure }
<figcaption>(a) swap bookkeeping against an exact density matrix; (b) wall time per end-to-end pair; (c) delivered fidelity.</figcaption>
</figure>

!!! note "Read the speed fairly"
    SeQUeNCe simulates photon-level Barrett–Kok generation and reservation messages; iQuantum2 uses a heralded-link
    abstraction. The speed difference is partly a difference in modelled detail. NetSquid needs a registration
    licence, so its published bound (a 1 000-node chain in under 3 s, on other hardware) is shown, not re-measured.

## Protocol emulation (E4) {#protocols}

Against QuNetSim, with each tool's own built-in operations on ideal channels.

--8<-- "docs/research/_tables/e4.md"

<figure markdown>
![Protocols](../assets/figures/F5_protocols_vs_qunetsim.svg){ .iq-figure }
<figcaption>Both tools agree with theory; QuNetSim runs hosts in real time with threads.</figcaption>
</figure>

## Error correction (E5, E6) {#error-correction}

PyMatching 2 decodes iQuantum2's own surface-code check matrices; Stim gives the raw sampling reference.
200 000 shots per point.

--8<-- "docs/research/_tables/e5.md"

<figure markdown>
![QEC](../assets/figures/F3_qec_vs_pymatching_stim.svg){ .iq-figure }
<figcaption>(a) logical error rates with 95 % Wilson bands; (b) throughput.</figcaption>
</figure>

MWPM is more accurate than union-find, as expected; both thresholds sit about 4–5 % below their asymptotic values
at d ≤ 9, the same ratio as in the literature. iQuantum2's throughput comes from geometric-skip sampling,
syndromes from per-qubit check lists, and deterministic multi-threading.

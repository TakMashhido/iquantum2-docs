# Physics validation

## E7 — QKD against decoy-state theory

Emulated photon-level BB84 against the Lo–Ma–Chen model and the GLLP rate (μ = 0.5, ν = 0.1, vacuum decoys,
0.2 dB/km, 1 % misalignment, 90 % detectors, 10⁻⁷ dark counts).

--8<-- "docs/research/_tables/e7.md"

<figure markdown>
![QKD](../assets/figures/F6_qkd_vs_decoy_theory.svg){ .iq-figure }
<figcaption>(a) finite key against the asymptotic rate; (b) gain and QBER against theory.</figcaption>
</figure>

## E8 — CHSH against Qiskit Aer and the closed form

``` math
S = 2\sqrt{2}\,(1-2e)^2
```

--8<-- "docs/research/_tables/e8.md"

<figure markdown>
![CHSH](../assets/figures/F7_chsh_vs_aer.svg){ .iq-figure }
<figcaption>iQuantum2's density-matrix emulation and Qiskit Aer against the exact CHSH value.</figcaption>
</figure>


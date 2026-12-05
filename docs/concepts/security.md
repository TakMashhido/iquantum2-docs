# Security and the ground-truth audit

<figure markdown>
![Ground-truth audit](../assets/diagrams/security_audit.svg){ .iq-figure }
<figcaption>Every accepted QKD key is compared with what the eavesdropper actually learned.</figcaption>
</figure>


A physical QKD experiment can only *estimate* Eve's information; the security proof turns that estimate into a key
length. An emulator knows the truth: `BB84` records, for every raw-key bit, whether Eve learned it. Each run
reports `secure() = length ≤ raw − eveKnown − leaked`, so a flawed analysis is exposed, not just its key rate.

| Scenario | Analysis | Audit verdict |
|---|---|---|
| Intercept-resend, any strength | QBER rises to 25 % and the run aborts | no key |
| Photon-number splitting | Naive (no decoys): QBER unchanged, key produced | **LEAKED** — Eve knows most of it |
| Photon-number splitting | Decoy states: single-photon yield collapses, run aborts or key shrinks | SECURE |
| Low counts near maximum distance | Asymptotic decoy estimators | over-estimated single-photon fraction → fixed with finite-size bounds |

## Authentication and other primitives

| Experiment | Class | Measured vs theory |
|---|---|---|
| Quantum entity authentication | `QuantumEntityAuthentication` | false-accept and false-reject rates against the exact binomial tails |
| Quantum-readout PUF | `QuantumReadoutPuf` | per-round success 3/4 (measure-resend) and 5/6 (optimal cloning) |
| Wiesner money | `WiesnerMoney` | counterfeit success (5/8)ⁿ, bound (3/4)ⁿ |
| CHSH on twins | `ChshExperiment` (module `iquantum-qputwin`) | every QPUTwin twin violates CHSH at calibrated noise |

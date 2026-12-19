---
hide:
  - navigation
  - toc
---

<div class="iq-hero" markdown>

# iQuantum2

<p class="lead">An integrated toolkit with <b>multi-architecture, networking and fault-tolerance for next-generation quantum computing</b>.
The successor of iQuantum on CloudSim&nbsp;7: one simulation clock for classical datacenters, QPUs, quantum
networks and QKD links, with QPUTwin digital twins (bundled and started automatically) as backends and a ground-truth security audit that no physical
experiment can provide.</p>

[Get started](getting-started/index.md){ .md-button .md-button--primary }
[Download 2.0.0](https://github.com/Cloudslab/iQuantum/releases/tag/v2.0.0){ .md-button }
[User guide](guide/index.md){ .md-button }
[Concepts](concepts/index.md){ .md-button }
[Research results](research/index.md){ .md-button }

</div>

```bash
git clone --branch v2.0.0 --recurse-submodules https://github.com/Cloudslab/iQuantum.git iQuantum2
cd iQuantum2 && ./setup.sh          # setup.cmd on Windows: installs, builds and checks everything
bin/iquantum2 gui                   # iQuantum2 Studio
```

<div class="iq-kpi" markdown>
<div><b>16×</b><span>faster QNode placement than iQuantum at 1 000 QNodes, identical results</span></div>
<div><b>1e-10</b><span>entanglement-swap fidelity error against an exact density matrix (SeQUeNCe: 0.25)</span></div>
<div><b>550–13 000×</b><span>more protocol runs per second than QuNetSim, all within theory</span></div>
<div><b>≈ PyMatching</b><span>single-core QEC throughput; 3–8× faster on 12 threads</span></div>
</div>

<figure markdown>
![iQuantum2 architecture](assets/diagrams/architecture.svg){ .iq-figure }
<figcaption>One CloudSim 7 clock drives the classical, quantum and network sides; the new modules add quantum
communication, security, error correction and fault tolerance; QTasks can run on QPUTwin digital twins.</figcaption>
</figure>

<div class="iq-grid" markdown>
<div class="iq-card" markdown>
### :material-clock-outline: One clock for every side
Cloudlets, QTasks, entanglement requests and QKD key all advance on the same discrete-event clock.
[Hybrid simulation →](concepts/hybrid-simulation.md)
</div>
<div class="iq-card" markdown>
### :material-shield-key-outline: Ground-truth security audit
The emulator knows what an eavesdropper learned, so every accepted QKD key is checked against the truth.
[Security →](concepts/security.md)
</div>
<div class="iq-card" markdown>
### :material-chip: Digital-twin backends
QTasks execute on calibration-faithful QPUTwin twins of seven real processors through their REST API.
[Digital twins →](concepts/digital-twins.md)
</div>
<div class="iq-card" markdown>
### :material-lan: Quantum networks
Repeaters, swapping, purification, decoherence, cutoffs and routing, with exact Werner bookkeeping.
[Networks →](concepts/quantum-networks.md)
</div>
<div class="iq-card" markdown>
### :material-layers-triple-outline: Error correction
CSS codes, a weighted union-find decoder on par with PyMatching per core, and a surface-code planner.
[QEC →](concepts/error-correction.md)
</div>
<div class="iq-card" markdown>
### :material-file-chart-outline: Scenario files and PDF reports
Describe an environment in YAML, run it with one command and get a vector PDF of its architecture and results.
[Scenarios →](guide/scenarios.md)
</div>
<div class="iq-card" markdown>
### :material-monitor-dashboard: iQuantum2 Studio
A desktop application: build, run and read scenarios, run every example, use the twins, run experiments.
[Studio →](guide/studio.md)
</div>
<div class="iq-card" markdown>
### :material-check-decagram-outline: Validated
Nine experiments against iQuantum, NetSquid, SeQUeNCe, QuNetSim, Stim, PyMatching 2, Qiskit Aer and theory.
[Validation →](research/index.md)
</div>
</div>

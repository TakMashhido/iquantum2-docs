---
title: "iQuantum2: Quantum Cloud and Network Simulator on CloudSim 7"
description: >-
  iQuantum2 simulates quantum clouds, multi-architecture QPUs, quantum networks, QKD and fault tolerance on one
  CloudSim 7 clock, with QPUTwin digital twins. Open source, with installers for Windows, macOS and Linux.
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
[Read the paper](https://arxiv.org/abs/2612.49403){ .md-button }

</div>

## Install iQuantum2 { #install }

Pick your system. Each installer includes a Java runtime, iQuantum2 Studio, all 114 examples and QPUTwin.

<div class="iq-os-grid" markdown>
<div class="iq-os iq-os--windows" markdown>
### :fontawesome-brands-windows: Windows
<p class="iq-os-sub">Windows 10 and 11, x64</p>

[:material-download: Download .exe](https://github.com/Cloudslab/iQuantum/releases/download/v2.0.0/iQuantum-2.0.0-windows-x64.exe){ .md-button .md-button--primary }

1. Run the installer. If SmartScreen asks, choose **More info → Run anyway**.
2. Open **iQuantum2 Studio** from the Start menu.
</div>
<div class="iq-os iq-os--macos" markdown>
### :fontawesome-brands-apple: macOS
<p class="iq-os-sub">Apple Silicon (M1 and later) or Intel</p>

[:material-download: Apple Silicon .dmg](https://github.com/Cloudslab/iQuantum/releases/download/v2.0.0/iQuantum-2.0.0-macos-arm64.dmg){ .md-button .md-button--primary }
[:material-download: Intel .dmg](https://github.com/Cloudslab/iQuantum/releases/download/v2.0.0/iQuantum-2.0.0-macos-x64.dmg){ .md-button }

1. Open the file and drag **iQuantum2 Studio** to Applications.
2. Start it. If macOS blocks it, go to **System Settings → Privacy & Security** and click **Open Anyway**.
</div>
<div class="iq-os iq-os--debian" markdown>
### :fontawesome-brands-ubuntu: Ubuntu and Debian
<p class="iq-os-sub">x64, installed with apt</p>

[:material-download: Download .deb](https://github.com/Cloudslab/iQuantum/releases/download/v2.0.0/iquantum_2.0.0_amd64.deb){ .md-button .md-button--primary }

```bash
sudo apt install ./iquantum_2.0.0_amd64.deb
iquantum2-studio
```
</div>
<div class="iq-os iq-os--linux" markdown>
### :fontawesome-brands-linux: Other Linux
<p class="iq-os-sub">x64, one file that runs without installing</p>

[:material-download: Download .AppImage](https://github.com/Cloudslab/iQuantum/releases/download/v2.0.0/iQuantum-2.0.0-x86_64.AppImage){ .md-button .md-button--primary }

```bash
chmod +x iQuantum-2.0.0-x86_64.AppImage
./iQuantum-2.0.0-x86_64.AppImage
```
</div>
</div>

Want to install from source instead? See [Installation from source](getting-started/installation.md#option-2-from-source).

<div class="iq-kpi" markdown>
<div><b>95×</b><span>faster than iQuantum with 100 000 QTasks (16× at 1 000 QNodes), identical results</span></div>
<div><b>1e-10</b><span>entanglement-swap fidelity error against an exact density matrix (SeQUeNCe: 0.25)</span></div>
<div><b>550–13 000×</b><span>more protocol runs per second than QuNetSim, all within theory</span></div>
<div><b>≈ PyMatching</b><span>single-core QEC throughput; 2–8× faster on 12 threads</span></div>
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

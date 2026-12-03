# Scenario files and PDF reports

Describe an environment in a YAML (or JSON) file, and iQuantum2 simulates it and writes a report. You don't need
to write Java. The report is a vector PDF with the environment's architecture, a timeline, utilisation and network
or QKD charts. It comes with every page as SVG, the raw results as CSV and a JSON summary.

```bash
bin/iquantum2 simulate scenarios/hybrid-pipeline.yaml            # → output/hybrid-pipeline/
bin/iquantum2 simulate my-environment.yaml --out reports/run1     # paths are relative to your folder
bin/iquantum2 simulate my-environment.json --no-pdf               # SVG, CSV and JSON only
```

<figure markdown>
![From a scenario file to a vector report](../assets/diagrams/report_engine.svg){ .iq-diagram }
<figcaption>The report engine. The loader rejects unknown keys and names the path of every error. The runner
builds one <code>HybridSimulation</code>, and the graphics engine draws each page as SVG before the PDF writer
embeds the fonts.</figcaption>
</figure>

## What you get

| File | Content |
|---|---|
| `report.pdf` | A4 landscape vector pages with Inter and DejaVu Sans embedded: a cover with key figures and provenance (the scenario's SHA-256, seed, versions and time), the architecture, a timeline, utilisation, then network and QKD pages when the scenario has them |
| `figures/NN-*.svg` | every page as a standalone SVG, ready for a paper or slides |
| `results.csv` | one row per cloudlet, QTask, entangled pair and QKD block: `kind, id, resource, start_s, finish_s, size, qubits, success, fidelity, key_bits` |
| `summary.json` | the scenario as it was understood (defaults filled in), stage times and totals |

The same file and seed always give the same results. Only the time on the cover changes.

=== "Architecture"

    ![Architecture page](../assets/reports/hybrid-pipeline-architecture.png){ .iq-figure }

    Each zone is sized to its content and drawn from the run itself. The classical zone shows hosts with their VMs
    and how many cloudlets each ran. The network zone shows the route of each request and the T₂ of every node. The
    quantum zone shows each device's quantum volume, CLOPS and coupling map from the calibration data. The band below
    shows the fibre link budget (η, success probability per attempt, expected generation time), the qubit coupling
    graphs and the datacenter capacity.

=== "Cover"

    ![Cover page](../assets/reports/hybrid-pipeline-cover.png){ .iq-figure }

=== "Timeline"

    ![Timeline page](../assets/reports/hybrid-pipeline-timeline.png){ .iq-figure }

    One Gantt row for each VM and QNode, ticks for delivered pairs and blocks for QKD key. The pipeline stages are
    shaded, and a table gives each resource's jobs, busy time and utilisation.

=== "QKD under attack"

    ![QKD page](../assets/reports/qkd-secured-cloud-qkd.png){ .iq-figure }

    Key bits per BB84 block, the QBER of each block, the 11 % abort threshold and the eavesdropper's window (from
    `scenarios/qkd-secured-cloud.yaml`). A block aborts if the eavesdropper was active at any time while it was sent.

=== "Repeater mesh"

    ![Repeater mesh](../assets/reports/repeater-mesh-architecture.png){ .iq-figure }

    ![Network page](../assets/reports/repeater-mesh-network.png){ .iq-figure }

=== "Quantum cloud"

    ![Quantum cloud](../assets/reports/quantum-cloud-architecture.png){ .iq-figure }

    ![Utilisation](../assets/reports/quantum-cloud-utilisation.png){ .iq-figure }

Download the complete reports:
[hybrid-pipeline.pdf](../assets/reports/hybrid-pipeline.pdf) ·
[qkd-secured-cloud.pdf](../assets/reports/qkd-secured-cloud.pdf).

## Step by step: your first scenario

1. Create `first.yaml` with a name and one part, for example a quantum cloud:

    ```yaml
    name: My first quantum cloud
    seed: 1
    quantum:
      datacenters:
        - name: Lab
          nodes:
            - {name: Oslo, ibm: ibm_oslo}
            - {name: Big, qubits: 127, quantum_volume: 128, clops: 5000}
      qtasks:
        - {count: 20, qubits: 5, layers: 50, shots: 1024}
    ```

2. Run it: `bin/iquantum2 simulate first.yaml`. If something is wrong, the error names the key, for example
   `quantum.qtasks[0].qubit: unknown key (allowed: count, qubits, layers, shots, qasm, logical)`.
3. Open `output/first/report.pdf`: the architecture shows both QNodes and how many QTasks each ran, the timeline
   shows when.
4. Add the next part (a `classical:` cloud, a `network:`, `qkd:` links, `faults:` or `experiments:`, all described
   below), set `workflow: pipeline` if the parts should run one after another, and run again.

In Studio the same steps are **Build → New → Check → Run** ([iQuantum2 Studio](studio.md)).

## Writing a scenario

Every section is optional, but a scenario must describe something to simulate. Unknown keys are errors, so a typo
never goes unnoticed. For example: `quantum.datacenters[0].nodes[0].qubit: unknown key`.

```yaml
name: Hybrid pipeline across cloud, network and QPUs
description: Free text, shown on the cover.
seed: 7                        # every random choice (placement, photon statistics, routes) follows from it
workflow: pipeline             # independent (all sides start at 0) | pipeline (classical → network → quantum)

classical:
  datacenters:
    - {name: Cloud-DC, hosts: 2, pes_per_host: 4, mips_per_pe: 2000, ram_mb: 16384}
  vms:
    - {count: 4, mips: 2000, pes: 1, ram_mb: 4096}
  cloudlets:
    - {count: 8, length_mi: 40000, pes: 1}

network:
  nodes:
    - {name: LabA, coherence_s: 1.0}
    - {name: LabB, coherence_s: 1.0}
  links:
    - {a: LabA, b: LabB, km: 30}
  requests:
    - {from: LabA, to: LabB, pairs: 20, min_fidelity: 0.8, cutoff_s: 0.05, purification: 0}

quantum:
  placement: all_datacenters   # all_datacenters (default) | first_datacenter (iQuantum's broker)
  datacenters:
    - name: Quantum-DC
      nodes:
        - {name: Oslo, ibm: ibm_oslo}                                 # a calibrated device
        - {name: Big, qubits: 127, quantum_volume: 128, clops: 5000}  # a generic device
  qtasks:
    - {count: 12, qubits: 5, layers: 60, shots: 2048}

qkd:
  - name: Lab-to-QPU
    km: 25
    pulses_per_block: 200000
    block_s: 0.2
    horizon_s: 10
    eavesdropper: {strategy: intercept_resend, fraction: 1.0, from_s: 3, until_s: 6}
```

### Reference

| Key | Default | Meaning |
|---|---|---|
| `seed` | 42 | seed of every random choice |
| `workflow` | `independent` | `pipeline`: entanglement requests start when the last cloudlet ends, and QTasks start when the last request ends |
| `classical.datacenters[]` | — | `name`, `hosts` (1), `pes_per_host` (4), `mips_per_pe` (1000), `ram_mb` (16384) |
| `classical.vms[]` | — | `count` (1), `mips` (1000), `pes` (1), `ram_mb` (2048) |
| `classical.cloudlets[]` | — | `count` (1), `length_mi` (10000), `pes` (1). Needs at least one datacenter and one VM |
| `quantum.datacenters[].nodes[]` | — | `ibm: <device>` for a calibrated device from `dataset/iquantum/IBMQTopologies` (the file name up to `_calibrations`, e.g. `ibm_oslo`, `ibm_nairobi`, `ibm_lagos`, `ibm_perth`), or a generic device with `qubits` (27), `quantum_volume` (32) and `clops` (2000) |
| `quantum.qtasks[]` | — | `count` (1), `qubits` (5), `layers` (50), `shots` (1024) |
| `quantum.placement` | `all_datacenters` | `all_datacenters` places each QTask by a seeded lottery over every QNode with enough qubits. `first_datacenter` keeps iQuantum's broker, which sends all waiting QTasks to the first quantum datacenter |
| `network.nodes[]` | — | `name`, `coherence_s` (memory T₂) |
| `network.links[]` | — | `a`, `b`, `km` (10) |
| `network.requests[]` | — | `from`, `to`, `pairs` (10), `min_fidelity` (0.5), `cutoff_s` (0 = none), `purification` rounds (0) |
| `qkd[]` | — | `name`, `km` (25), `pulses_per_block` (200000), `block_s` (0.2), `horizon_s` (10) |
| `qkd[].eavesdropper` | none | `strategy` (`intercept_resend` or `photon_number_splitting`), `fraction` (1.0), `from_s` (0), `until_s` (end) |
| `quantum.datacenters[].nodes[].twin` | — | a QPUTwin twin (`quantinuum_helios`, `ionq_forte`, `rigetti_ankaa_3`, `iqm_emerald`, `ibm_heron`, `ibm_nighthawk`, `google_willow`): QTasks run on the twin |
| `quantum.qtasks[].qasm` | — | an OpenQASM program, or the path of a `.qasm` file next to the scenario; `qubits` defaults to the circuit's width |
| `quantum.qtasks[].logical` | — | `qubits` (2), `depth` (100), `t_gates` (0), `target_error` (0.001): an error-corrected workload planned with the surface code |
| `quantum.faults` | none | `model` (`exponential`, `weibull`, `none`), `mtbf_s` (3600), `mttr_s` (300), `weibull_shape` (1.5), `horizon_s` (10⁷), `recovery` (`checkpoint`, `retry`, `none`), `retries` (3), `selection` (`least_loaded`, `first_fit`, `lowest_error`, `fastest`) |
| `quantum.faults.outages[]` | — | `node` (a QNode name), `at_s`, `for_s`: scheduled outages |
| `experiments[]` | — | `type` and `name`, plus the parameters of that type (table below) |

### QPUTwin twins and OpenQASM circuits

```yaml
quantum:
  datacenters:
    - name: Twin-Lab
      nodes:
        - {name: Forte, twin: ionq_forte}
  qtasks:
    - count: 2
      shots: 1000
      qasm: |
        OPENQASM 2.0;
        include "qelib1.inc";
        qreg q[3]; creg c[3];
        h q[0]; cx q[0],q[1]; cx q[1],q[2];
        measure q -> c;
```

QPUTwin starts by itself ([QPUTwin digital twins](qputwin.md)). The report gives each QTask's hardware time and
the Hellinger fidelity of the twin's counts.

### Failures, recovery and logical QTasks

```yaml
quantum:
  datacenters:
    - name: QDC
      nodes:
        - {name: A, ibm: ibm_oslo}
        - {name: FT, qubits: 100000, quantum_volume: 1048576, clops: 50000}
  qtasks:
    - {count: 8, qubits: 5, layers: 100, shots: 2000}
    - {count: 2, shots: 100, logical: {qubits: 20, depth: 400, t_gates: 2000, target_error: 0.01}}
  faults:
    model: exponential
    mtbf_s: 400
    mttr_s: 60
    recovery: checkpoint
    retries: 4
    selection: least_loaded
    outages: [{node: A, at_s: 50, for_s: 40}]
```

With `faults` or a logical QTask, QTasks go through the fault-tolerant broker: an interrupted QTask is resubmitted
(with `checkpoint`, only its remaining shots), and a logical QTask runs on a QNode large enough for its
surface-code plan. The report shades every outage on the timeline and adds a page with each QNode's availability
and each QTask's attempts, failures, lost time and plan.

### Experiments

Experiments run after the simulation with the scenario's seed and get their own report pages:

```yaml
experiments:
  - {type: bb84, name: "BB84 at 50 km under attack", km: 50, pulses: 2000000, eavesdropper: photon_number_splitting}
  - {type: qec, code: surface, distances: [3, 5, 7], p: [0.02, 0.06, 0.10]}
  - {type: plan, node: FT, logical_qubits: 60, depth: 5000, t_gates: 200000, target_error: 0.01}
```

| Type | Parameters (default) |
|---|---|
| `bb84` | `km` (25), `pulses` (10⁶), `mu` (0.5), `decoy` (true), `eavesdropper` (`none`, `intercept_resend`, `photon_number_splitting`), `fraction` (1) |
| `e91` | `km` (10), `pairs` (20 000), `eavesdropper` (`none`, `intercept_resend`), `fraction` (1) |
| `teleportation` | `fidelity` (0.9), `trials` (2000) |
| `superdense` | `fidelity` (0.9), `km` (10), `trials` (2000) |
| `swapping` | `f1` (0.95), `f2` (0.95), `trials` (2000) |
| `authentication` | `rounds` (64), `threshold` (0.15), `km` (10), `prover` (`honest`, `impersonator`, `partial_knowledge`), `known_fraction` (0.5), `sessions` (500) |
| `puf` | `challenges` (64), `noise` (0.02), `rounds` (64), `threshold` (0.15), `responder` (`genuine`, `measure_resend`, `optimal_cloning`), `sessions` (500) |
| `money` | `qubits` (20), `noise` (0.01), `tolerance` (1), `trials` (2000) |
| `qec` | `code` (`surface`, `repetition`, `steane`, `shor`), `distances` ([3, 5, 7]), `p` (list), `channel` (`depolarizing`, `bit_flip`, `phase_flip`), `shots` (20 000) |
| `plan` | `logical_qubits` (100), `depth` (1000), `t_gates` (10⁶), `target_error` (0.001), `node` (a QNode of the scenario), or `physical_error` (0.001), `cycle_s` (10⁻⁶), `qubits` (10⁶) |
| `twin_chsh` | `twin` (`ionq_forte`), `shots` (2000) |

A scenario with only `experiments:` is valid: it runs no simulation, only the experiments. Studio's **Lab** runs one
experiment at a time and adds it to a scenario.

The `scenarios/` folder has five ready-made scenarios:

- `hybrid-pipeline`: cloud, network and QPUs as a pipeline.
- `qkd-secured-cloud`: a QKD link under attack next to a hybrid cloud.
- `repeater-mesh`: three requests routed through a five-node mesh.
- `quantum-cloud`: 40 QTasks on four calibrated devices at two sites.
- `full-stack`: everything at once: a cloud, IBM devices, two QPUTwin twins, a fault-tolerant machine with
  failures and logical QTasks, a repeater chain, an attacked QKD link and seven experiments.

## What the reports revealed

The architecture page draws where every QTask ran, and it exposed two defects in iQuantum's placement:

1. **Division by zero.** When every candidate QNode has the same quantum volume (or the same CLOPS), the lottery
   normalised by zero. Every candidate got 0 tickets and the first QNode received every QTask.
2. **Twin rule.** A QNode with an identical twin held only as many tickets as it had twins (2), against 1–100 for
   the others, so twins were almost never chosen.

On top of that, iQuantum's broker sends all waiting QTasks to the first quantum datacenter.

iQuantum2 corrects both lottery rules, and a scenario places QTasks over every datacenter by default. In
`quantum-cloud.yaml` this spreads the 40 QTasks over all four devices and cuts the makespan from 3 150 s to
1 130 s. To reproduce iQuantum exactly, run with `-Diquantum.legacyLottery=true`. See
[E1](../research/successor.md#e1-iquantum2-reproduces-iquantum) for both modes compared with iQuantum.

## From Java

```java
Path file = Path.of("my-environment.yaml");
String text = Files.readString(file);
RunRecord run = ScenarioRunner.run(ScenarioLoader.parse(text));
ReportEngine.write(run, Simulate.provenance(file.toString(), text), Path.of("out"), true);
```

`RunRecord` holds every placement, job, route, pair and block, so you can draw your own charts or feed the results to
another tool.

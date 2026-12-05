# Contributions and novelty

**The story.** Quantum computing is becoming a system: QPUs as cloud services, linked by quantum networks,
protected by error correction, used in hybrid workflows and secured by QKD. Each layer has a simulator of its own;
none simulates them together on one clock. iQuantum2 is the successor of iQuantum: it moves iQuantum to CloudSim 7
without changing a single result, then adds the missing layers to one discrete-event engine.

1. **Successor of iQuantum on CloudSim 7**, reproducing every original result and running all 83 CloudSim 7
   examples; QNode placement made linear (16× faster at 1 000 QNodes).
2. **Digital-twin-in-the-loop quantum cloud**: QTasks run on QPUTwin twins and advance the clock by their
   hardware-time estimates.
3. **Co-simulation of quantum networks with cloud and QPUs**, with exact Werner swap bookkeeping.
4. **System-level fault tolerance** with surface-code planning and a union-find decoder on par with PyMatching per
   core.
5. **Qubit-level quantum communication and security emulation**: BB84 with finite-size decoy bounds, E91, entity
   authentication, quantum-readout PUFs, quantum money.
6. **Ground-truth security audit** *(novel)*: every accepted QKD key is checked against what the eavesdropper
   learned; it found the asymptotic decoy estimators over-estimating the single-photon fraction at low counts.
7. **QKD-secured hybrid workflows** *(novel)*: key produced on the clock gates encrypted, authenticated transfers,
   so key rate and attacks become workload-level metrics.
8. **Scenario-to-report engine** *(novel)*: a declarative scenario file turns into a simulated environment and a
   vector PDF report of its architecture, timeline and metrics with provenance. Drawing every placement exposed
   two defects in iQuantum's QNode lottery (division by zero on equal attributes; twins starved of tickets),
   now corrected, with a legacy mode for exact reproduction. The same scenarios drive QPUTwin twins (started
   automatically), QPU failures, logical workloads and stand-alone experiments, and iQuantum2 Studio, a desktop
   application, puts the whole toolkit behind one window.

| Capability | iQuantum | NetSquid | SeQUeNCe | QuNetSim | Stim / PyMatching | **iQuantum2** |
|---|---|---|---|---|---|---|
| Quantum cloud (QNodes, QTasks, brokers) | ✓ | – | – | – | – | ✓ |
| Classical cloud on the same clock | ✓ (CloudSim 4) | – | – | – | – | ✓ (CloudSim 7) |
| Repeater networks | – | ✓ | ✓ | partial | – | ✓ |
| Qubit-level protocols | – | ✓ | ✓ | ✓ | – | ✓ |
| QKD with decoys and post-processing | – | – | partial | partial | – | ✓ |
| Ground-truth security audit | – | – | – | – | – | ✓ |
| Error correction and decoding | – | – | – | – | ✓ | ✓ |
| Fault injection on QPUs | – | – | – | – | – | ✓ |
| Digital-twin QPU backends | – | – | – | – | – | ✓ |
| Declarative scenarios with a PDF report | – | – | – | – | – | ✓ |
| Licence | Apache-2.0 | registration | open source | open source | open source | Apache-2.0 |

✓ built in · partial: some of it built in · –: not built in (it can usually be written on top). Based on each tool's paper and documentation; please check the current release before quoting.

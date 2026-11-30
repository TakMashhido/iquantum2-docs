# Example catalogue

`bin/iquantum2 list` prints all 114 examples. The 17 iQuantum2 examples:

| Package | Example | What it shows |
|---|---|---|
| `network` | `QuantumNetworkExample1` | Pair rate and fidelity over 100–400 km with 0–7 repeaters |
| `network` | `QuantumNetworkExample2` | Routing metrics, purification and cutoffs on a mesh |
| `network` | `DistributedQuantumComputingExample` | Entanglement-gated distributed QTasks |
| `faulttolerance` | `FaultToleranceExample1`, `2` | QPU failures, repairs, retries and checkpoints |
| `qec` | `QecExample1` | Repetition, Steane, Shor and surface codes; Monte Carlo vs exact; threshold |
| `communication` | `QkdDistanceExample` | Photon-level BB84 from 10 to 200 km, single photons and decoy states |
| `communication` | `QkdAttackExample` | Intercept-resend and photon-number splitting, audited against the ground truth |
| `communication` | `EntanglementQkdExample` | E91 with a CHSH test and the device-independent key |
| `communication` | `QuantumCommunicationExample` | Teleportation, superdense coding and swapping on network pairs |
| `security` | `QuantumAuthenticationExample` | Entity authentication, quantum-readout PUF, Wiesner money |
| `security` | `QuantumSecuredCloudExample` | A QKD-secured hybrid cloud on one clock |
| `qputwin` | `QPUTwinExample1`–`3`, `QPUTwinHybridExample`, `QPUTwinChshExample` | Digital-twin backends (need QPUTwin) |

All 83 CloudSim 7 examples (`org.cloudbus.cloudsim.examples`) and all 14 original iQuantum examples
(`org.iquantum.examples.quantum`, `.hybrid`, `.experimental`) run through the same launcher.

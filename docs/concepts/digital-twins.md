# Digital-twin backends

[QPUTwin](https://github.com/Cloudslab/QPUTwin) is a calibration-faithful digital twin of seven quantum processors
(Quantinuum Helios, IonQ Forte, Rigetti Ankaa-3, IQM Emerald, IBM Heron r3, IBM Nighthawk, Google Willow).
iQuantum2 uses it **only through its REST API**: QPUTwin itself is never modified.

- `QPUTwinQNodeFactory` builds a QNode from a twin's device description (qubits, topology, gate set, CLOPS).
- `QPUTwinExecutionScheduler` sends each QTask's OpenQASM (or a reproducible brickwork circuit for abstract QTasks)
  to the twin, and advances the simulation clock by the twin's **hardware-time estimate**.
- QTasks carry `qputwin.counts`, `qputwin.hardwareSeconds`, and with `compareWithIdeal` the Hellinger fidelity.
- QTasks too wide to emulate fall back to iQuantum's CLOPS timing, with the reason recorded.

QPUTwin comes with iQuantum2 and starts by itself when a twin is needed; [QPUTwin digital twins](../guide/qputwin.md)
explains how, and how to use a QPUTwin running elsewhere.

## How faithful are the twins?

The twins were checked at two levels.

- **Against independent models.** An independently written Qiskit Aer model built from the same calibration agrees
  with the twins to a median of 0.0007 in fidelity over 231 circuits (idle decoherence left out of both). The noise
  models that IBM and Google ship for the snapshots behind the Heron, Nighthawk and Willow twins agree to a median of
  at most 0.0014. The twins therefore implement their calibrated models correctly.
- **Against hardware.** Two studies measured GHZ states without error mitigation on four of the devices
  ([arXiv:2611.14114](https://arxiv.org/abs/2611.14114) on `ibm_miami`, `ibm_pittsburgh` and IQM Emerald in July
  2026; [arXiv:2601.05286](https://arxiv.org/abs/2601.05286) on Rigetti Ankaa-3). We ran the same circuits on the twins.

| Twin (calibration) | Hardware | Qubits | Twin fidelity | Hardware fidelity |
|---|---|---|---|---|
| Nighthawk (`ibm_miami` snapshot) | `ibm_miami` | 16 / 18 / 19 | 0.678 / 0.636 / 0.620 | 0.472 / 0.423 / 0.379 |
| Heron r3 (`ibm_boston` snapshot) | `ibm_pittsburgh` | 16 / 19 | 0.876 / 0.842 | 0.560 / 0.575 |
| Emerald (nominal medians) | IQM Emerald | 16 / 19 / 20 | 0.379 / 0.307 / 0.287 | 0.560 / 0.424 / 0.421 |
| Ankaa-3 (nominal medians) | Rigetti Ankaa-3 | 6 / 10 | 0.677 / 0.401 | 0.070 / 0.085 |

The twins do **not** predict the absolute fidelity of a run on hardware: the difference ranges from −0.18 to +0.61.
The twins built from IBM's per-qubit snapshots are optimistic, the twin built from Emerald's nominal medians (3 %
readout error against 1.24 % measured) is pessimistic, and Ankaa-3's measured GHZ states had almost no fidelity
left at six qubits. The twins keep the order of the two IBM devices (Heron r3 ahead of Nighthawk at 16 and 19
qubits, as on hardware) but not the order across vendors: on hardware Emerald equals Heron r3 at 16 qubits and beats
Nighthawk at 16 and 19, while the twins rank it last. Choosing a device by twin fidelity would have picked Nighthawk
over Emerald, the opposite of what the hardware measured. Read a twin's counts, fidelity and hardware time as a prediction of the device's calibrated
model: what a scheduler can know before it runs a job, not a forecast of one hardware run.

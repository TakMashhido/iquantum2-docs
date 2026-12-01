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

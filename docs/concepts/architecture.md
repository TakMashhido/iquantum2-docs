# Architecture

<figure markdown>
![iQuantum2 architecture](../assets/diagrams/architecture.svg){ .iq-figure }
<figcaption>Interfaces on top; HybridSimulation's three sides share one clock; the iQuantum2 modules plug into them; CloudSim 7's discrete-event engine runs underneath.</figcaption>
</figure>


| Layer | Packages | Role |
|---|---|---|
| Engine | `org.cloudbus.cloudsim` 7.0.1 | Discrete-event core: entities, `SimEvent`s, the future queue and the clock |
| Quantum cloud (iQuantum) | `org.iquantum.{core, backends, brokers, datacenters, tasks, policies}` | QDatacenters, QNodes, QTasks, brokers and placement, unchanged in behaviour |
| Co-simulation | `org.iquantum.hybrid` | `HybridSimulation`: the classical, quantum and network sides on one clock |
| Networks | `org.iquantum.qnet` | Entanglement distribution: links, memories, repeaters, swapping, purification |
| Communication | `org.iquantum.qcomm` | Qubit-level protocols on a density-matrix engine, QKD link entity |
| Security | `org.iquantum.qsecurity` | Authentication, quantum-readout PUF, quantum money |
| Error correction | `org.iquantum.qec` | CSS codes, decoders, Monte Carlo, thresholds, planner |
| Fault tolerance | `org.iquantum.faulttolerance` | Failure injection, recovery broker, logical QTasks |
| Digital twins | `org.iquantum.qputwin` (module `iquantum-qputwin`) | QPUTwin REST client, twin QNodes, execution scheduler, and `QPUTwinService`, which starts the bundled QPUTwin when it is needed |
| Scenarios and reports | `org.iquantum.report` (module `iquantum-report`) | Scenario loader and runner, stand-alone experiments, the graphics engine and vector PDF reports |
| Desktop application | `org.iquantum.gui` (module `iquantum-gui`) | iQuantum2 Studio: scenario builder, runs, report viewer, examples, QPUTwin and the lab |

## Processes, ports and files

<figure markdown>
![Deployment of a run](../assets/diagrams/deployment.svg){ .iq-figure }
<figcaption>Studio starts each run as its own JVM and reads its output line by line; a JVM that needs twins starts
the bundled QPUTwin (an orchestrator on port 8000, or a free port, and one worker per twin) and stops it when it
exits. Runs read the scenario and the IBM calibrations and write the report folder.</figcaption>
</figure>

## One pipeline run on the clock

<figure markdown>
![Sequence of a pipeline run](../assets/diagrams/pipeline_sequence.svg){ .iq-figure }
<figcaption>With <code>workflow: pipeline</code>, the event that ends a stage starts the next one: the last
cloudlet starts the entanglement requests, the last delivered request starts the QTasks. A QTask on a twin is
executed through QPUTwin, and the clock advances by the twin's hardware-time estimate before the QTask
returns.</figcaption>
</figure>

**Successor guarantee.** With `-Diquantum.legacyLottery=true`, iQuantum2 changes no result of the original
toolkit: deterministic examples are identical row by row and stochastic ones are statistically indistinguishable
([evidence](../research/successor.md)). QNode placement is linear instead of quadratic in the number of QNodes.
By default, two defects of iQuantum's placement lottery are corrected (candidates sharing a quantum volume or
CLOPS value all got zero tickets; identical twins got only two); deterministic examples stay identical, and the
corrected placement changes the stochastic examples that hit those defects.

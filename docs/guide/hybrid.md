# Hybrid simulations

```java
HybridSimulation.Result r = HybridSimulation.builder("pipeline").quiet(true)
    .classical(c -> {
        c.addDatacenter("Cloud", 1, 4, 2000, 16_384);
        c.addVm(2000, 1, 4096);
        c.addCloudlet(20_000, 1);                                   // classical pre-processing
    })
    .quantum(q -> q.addDatacenter("QDC", q.newNode(27, 64, 2000)))
    .network(n -> n.addNode("LabA", 1.0).addNode("LabB", 1.0).connect("LabA", "LabB", 40))
    .onCloudletFinished((cl, s) -> s.network().request("LabA", "LabB", 10))       // then entanglement
    .onEntanglementFinished((req, s) -> s.quantum().addQTask(5, 100, 2000))       // then the QPU
    .run();
r.print(System.out);
r.entanglementRequests().forEach(System.out::println);
```


## Good to know

- **Declare a side before using it** (`.classical(...)`, `.quantum(...)`, `.network(...)`), even if its setup is empty.
- **Gate names are case sensitive.** The default helpers use upper case (`"CX"`), and IBM nodes use lower case (`QuantumSide.IBM_GATES`). QPUTwin QNodes accept both, plus the standard OpenQASM gates.
- **Sub-millisecond events.** For QPUTwin hardware times or network latencies, set `.minTimeBetweenEvents(1e-6)`. CloudSim's default gap is 10 ms.
- **One simulation at a time per JVM.** CloudSim keeps static state. `HybridSimulation.run()` is synchronized, and `QuantumSim.init` clears CloudSim's leftover network topology and event gap from earlier runs.

## Step by step: a hybrid pipeline in a scenario

1. Describe each side: a `classical:` cloud, a `network:` and a `quantum:` cloud (see
   `scenarios/hybrid-pipeline.yaml`).
2. Set `workflow: pipeline`. The entanglement requests then start when the last cloudlet finishes, and the QTasks
   when the last request finishes. With `workflow: independent` every side starts at time 0.
3. Run it: `bin/iquantum2 simulate scenarios/hybrid-pipeline.yaml`.
4. In the report, the banner of the architecture page shows the stage order, and the timeline shades when each
   side was busy, so the hand-over from one stage to the next is visible on the clock.

In Studio: **Build → General → Workflow: pipeline**, then fill the Classical, Network and Quantum tabs and press
**Run**.

## Step by step: the same in Java

1. Declare each side with `.classical(...)`, `.network(...)` and `.quantum(...)` (above).
2. Chain them with the listeners: `onCloudletFinished` submits the entanglement request, `onEntanglementFinished`
   submits the QTask. The listeners receive a `Session`, which reaches every side while the simulation runs.
3. Call `.run()` and read `Result`: `cloudlets()`, `qtasks()`, `entanglementRequests()` and `simulatedTime()`.
4. To share data between stages, `Session.exchange()` is a key-value store with a history on the clock.

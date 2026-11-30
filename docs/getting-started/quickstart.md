# Quick start

Three ways to run your first simulation, after [installation](installation.md). Each takes about five minutes and
ends with a vector PDF report of the run. Every command runs from the iQuantum2 folder.

=== "In the desktop application"

    1. Open iQuantum2 Studio: `bin/iquantum2 gui` (or double-click the jar).
    2. On **Home**, click **Hybrid pipeline across cloud, network and QPUs** under *Ready-made scenarios*. Studio
       opens it in **Build** and checks it: the line at the bottom says *Ready to run*.
    3. Look through the tabs on the left of the builder: the datacenter, the four repeater nodes, the two IBM
       devices and the QTasks are all rows you can edit.
    4. Press **Run**. Studio switches to **Run** and shows the simulation's output as it happens.
    5. When the run ends, Studio opens the **Report**: browse the pages on the left, filter every result row under
       **Results**, and press **Open PDF** to read the vector report.

=== "From the command line"

    ```bash
    bin/iquantum2 simulate scenarios/hybrid-pipeline.yaml
    ```

    1. iQuantum2 checks the file, builds the environment and runs it on one clock.
    2. It prints where the report went: `output/hybrid-pipeline/report.pdf`, `figures/*.svg`, `results.csv` and
       `summary.json`.
    3. Open the PDF. Its pages show the environment's architecture, a timeline of every job, utilisation and the
       entanglement that was delivered.
    4. Copy the scenario, change a number (for example `pairs: 20` to `pairs: 50`) and run it again:

        ```bash
        cp scenarios/hybrid-pipeline.yaml my-first.yaml
        bin/iquantum2 simulate my-first.yaml          # writes output/my-first/
        ```

=== "In Java"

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
    ```

    The cloudlet, the entanglement request and the QTask share one clock: the QTask starts exactly when the tenth
    pair is delivered. To get the same PDF report from Java, describe the environment as a scenario and call
    `ReportEngine` ([Scenario files and PDF reports](../guide/scenarios.md#from-java)).

## Run the examples

```bash
bin/iquantum2 list                          # every example, grouped by package
bin/iquantum2 run iQuantumExample1          # one QTask on a 7-qubit QNode (original iQuantum)
bin/iquantum2 run QuantumNetworkExample1    # entanglement over repeater chains
bin/iquantum2 run QkdAttackExample          # attacks and the ground-truth audit
bin/iquantum2 run QPUTwinExample1           # GHZ-5 on every digital twin (QPUTwin starts by itself)
bin/iquantum2 run QecExample1               # logical error rates and thresholds
bin/iquantum2 run-all                       # every example, each in its own JVM, with a summary
```

A name is a simple class name (`QecExample1`) or a dotted suffix that makes it unique (`power.random.Dvfs`). In
Studio, the **Examples** screen lists and runs the same examples.

## Where next

The [user guide](../guide/index.md) walks through every part of iQuantum2 step by step.

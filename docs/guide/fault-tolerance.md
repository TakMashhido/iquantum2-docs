# Fault tolerance

<figure markdown>
![Lifecycle of a QTask under failures](../assets/diagrams/qtask_lifecycle.svg){ .iq-figure }
<figcaption>Every QTask submitted to the fault-tolerant broker ends exactly once, as Succeeded or Failed. Failures
send it through Interrupted and Backoff back to Submitted with the shots it still needs; when every capable QNode is
down it waits for a repair, up to the policy's maximum wait.</figcaption>
</figure>

```java
QuantumSim.init(1, Calendar.getInstance(), false);
QCloudDatacenter dc = new QCloudDatacenter("QDC", new QDatacenterCharacteristics(qnodes, 0.0, 3.0));
FaultTolerantQBroker broker = new FaultTolerantQBroker("FTBroker",
        RecoveryPolicy.retryWithCheckpoints(5), FaultTolerantQBroker.Selection.LEAST_LOADED);
FaultInjector faults = new FaultInjector("Faults", List.of(dc), FailureModel.exponential(7200, 600), 1, 1e7);
broker.setFaultInjector(faults);                     // stop injecting once the work is done
broker.submitQTaskList(qtasks);
CloudSim.startSimulation();
broker.getJobs().forEach(j -> System.out.println(j.getAttempts() + " attempts, wasted " + j.getWastedSeconds()));
```

Logical workloads are planned per QNode with the surface code. Their QNodes need `FaultTolerance.scheduler()`:

```java
QNode qpu = new QNode(0, 100_000, 1 << 30, 50_000, gates, topology, FaultTolerance.scheduler());
broker.submitQTaskList(List.of(new LogicalQTask(0, new FaultTolerantPlanner.Workload(20, 400, 2_000, 1e-2), 100)));
```

Failure models: `FailureModel.exponential(mtbf, mttr)` and a Weibull time to failure (shape below 1 for infant
mortality, above 1 for wear-out). Recovery policies retry, checkpoint, or wait for the repaired QNode.

## Step by step: failures and recovery in a scenario

1. Add `faults:` to the quantum cloud: a failure model, the recovery policy and how the broker chooses QNodes.
   Scheduled outages take a QNode down at a fixed time:

    ```yaml
    quantum:
      faults:
        model: exponential        # or weibull, or none (scheduled outages only)
        mtbf_s: 400
        mttr_s: 60
        recovery: checkpoint      # keep finished shots; retry starts over; none fails the QTask
        retries: 4
        selection: least_loaded   # first_fit, lowest_error, fastest
        outages: [{node: Oslo, at_s: 50, for_s: 40}]
    ```

2. Run it. QTasks go through the fault-tolerant broker: an interrupted QTask is resubmitted, preferring another
   QNode, after a backoff; with no capable QNode up it waits for a repair.
3. Read the report: the timeline shades each outage, and *Reliability and digital twins* gives each QNode's
   availability and each QTask's attempts, failures and lost time.

## Step by step: logical QTasks

1. Add a QNode large enough for surface-code patches (for example 100 000 qubits) and a logical QTask group:

    ```yaml
    qtasks:
      - {count: 2, shots: 100, logical: {qubits: 20, depth: 400, t_gates: 2000, target_error: 0.01}}
    ```

2. The broker plans each logical QTask on every QNode and runs it on one where the plan fits; its run time comes
   from the plan.
3. The report lists the plan of each logical QTask (code distance and physical qubits).

`scenarios/full-stack.yaml` combines both. In Studio, the **Quantum cloud** tab has the failure settings, the
outages table and the logical columns of the QTasks table.

## In HybridSimulation

```java
HybridSimulation.builder("ft").quantum(q -> {
    QNode a = q.newIbmNode("ibm_oslo", FaultTolerance.scheduler());
    q.addDatacenter("QDC", a);
    q.useFaultTolerance(RecoveryPolicy.retryWithCheckpoints(4), FaultTolerantQBroker.Selection.LEAST_LOADED);
    q.injectFaults(FailureModel.exponential(400, 60), 7, 1e7).scheduleFailure(a, 50, 40);
    q.addQTask(5, 100, 2000, HybridSimulation.QuantumSide.IBM_GATES, HybridSimulation.line(5));   // IBM gate names
}).run();
```

The injector stops by itself once all work of the simulation is done.

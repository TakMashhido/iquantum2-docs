# Error correction

```java
CssCode code = CodeLibrary.rotatedSurface(5);
QecSimulator.Result r = QecSimulator.run(code, QecSimulator.PauliChannel.DEPOLARIZING, 0.01, 100_000, 7);
System.out.println(r.logicalErrorRate() + " ± " + r.standardError());

FaultTolerantPlanner.Plan plan = new FaultTolerantPlanner().plan(
        new FaultTolerantPlanner.Workload(100, 1_000, 10_000, 0.01),
        new FaultTolerantPlanner.PhysicalProfile(1e-3, 1e-6, 10_000_000));
System.out.println("d=" + plan.distance() + ", " + plan.physicalQubits() + " physical qubits");
```

## Speed and threads

`QecSimulator.run(code, channel, p, trials, seed, dx, dz, threads)` spreads trials over threads. Trials are cut
into fixed chunks with their own split random streams, so the failure count is **identical for any thread count**.
`new UnionFindDecoder(checks, n, false)` selects plain growth instead of weighted growth.

## Step by step: logical error rates and thresholds

1. In Studio's **Lab**, choose **Error-correction rates** (or add a `qec` experiment to a scenario).
2. Choose the code (`surface`, `repetition`, `steane`, `shor`), the distances, the physical error rates and the
   noise channel. A repetition code only corrects one kind of error: use the `bit_flip` channel with it.
3. Run it. Each distance gives a curve of logical against physical error rate on a logarithmic axis; below the
   threshold, where the curves cross, a larger distance gives a lower logical error rate.

```yaml
experiments:
  - {type: qec, code: surface, distances: [3, 5, 7], p: [0.02, 0.04, 0.06, 0.08, 0.10, 0.12], shots: 20000}
```

## Step by step: plan the resources of a logical workload

1. Choose **Surface-code resource plan** in the Lab (or a `plan` experiment).
2. Give the workload (logical qubits, depth, T gates, target error) and either a QNode of the scenario (`node:`) or
   a physical error rate, cycle time and qubit budget.
3. The plan gives the code distance, the data and magic-state factory tiles, the physical qubits, the run time and
   the total logical error, or why the device is too small.
4. To run logical workloads on the clock, add `logical:` QTasks to a scenario ([Fault tolerance](fault-tolerance.md)).

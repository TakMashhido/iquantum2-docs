# Quantum networks

```java
QuantumNetwork net = QuantumNetwork.repeaterChain(200, 3, 1.0);         // A - R1 - R2 - R3 - B, 1 s memories
CloudSim.init(1, Calendar.getInstance(), false);
QuantumNetworkEntity qnet = new QuantumNetworkEntity("QNet", net, 42);
EntanglementRequest req = qnet.submit(EntanglementRequest.between("A", "B")
        .pairs(100).minFidelity(0.9).cutoff(0.05).purification(1).build());
CloudSim.startSimulation();
System.out.printf("%.1f pairs/s at fidelity %.3f, key %.1f bit/s%n",
        req.getRate(), req.getMeanFidelity(), req.getSecretKeyRate());
```

## Requests

| Builder method | Meaning |
|---|---|
| `pairs(n)` | end-to-end pairs to deliver |
| `minFidelity(F)` | discard delivered pairs below F |
| `purification(k)` | BBPSSW rounds per hop |
| `cutoff(s)` | discard stored links older than s seconds |
| `metric(m)` | route by `HOPS`, `DISTANCE`, `GENERATION_TIME` or `FIDELITY` |
| `startAt(t)`, `deadline(t)` | time window on the simulation clock |

After the run, a request reports `getRate()`, `getMeanFidelity()`, `getDelivered()`, `getSwaps()`,
`getPurifications()`, the discards, and `getSecretKeyRate()`.

## Step by step: a repeater network in a scenario

1. List the nodes with the coherence time of their memories, the fibre links between them, and the requests:

    ```yaml
    network:
      nodes:
        - {name: LabA, coherence_s: 1.0}
        - {name: R1, coherence_s: 1.0}
        - {name: LabB, coherence_s: 1.0}
      links:
        - {a: LabA, b: R1, km: 30}
        - {a: R1, b: LabB, km: 30}
      requests:
        - {from: LabA, to: LabB, pairs: 20, min_fidelity: 0.85, cutoff_s: 0.05, purification: 1}
    ```

2. Run it with `bin/iquantum2 simulate`. Requests are routed over the links; repeaters swap, purify and discard
   links older than the cutoff.
3. Read the report: the architecture draws every request's route; the link budget gives each fibre's
   transmittance, success probability per attempt and expected generation time; the entanglement page plots the
   pairs delivered over time and the fidelity of each pair against its minimum.
4. Try a longer link, fewer purification rounds or a shorter cutoff and compare the delivered pairs and fidelities.

In Studio, the **Network** tab of **Build** has the same three tables. `scenarios/repeater-mesh.yaml` is a
five-node mesh with three concurrent requests.

## Step by step: the same in Java

1. Build a topology: `QuantumNetwork.repeaterChain(...)` or nodes and channels of your own.
2. Wrap it in a `QuantumNetworkEntity` (or use `HybridSimulation.network(...)` to share the clock with clouds).
   The seed of link attempts, swaps and purifications is the entity's constructor argument, or `n.seed(...)` on
   the network side of `HybridSimulation` (default 1); in a scenario file it is the scenario's `seed`.
3. Submit requests with the builder above and run the simulation.
4. Read each request's rate, fidelity, delivered pairs, swaps, purifications and secret-key rate.

# Stress and soak testing (E9)

Every example that can share a JVM runs again and again in one JVM; examples that end with `System.exit` run in
fresh JVMs. Three single runs push the limits.

--8<-- "docs/research/_tables/e9.md"

<figure markdown>
![Stress and soak](../assets/figures/F8_stress_soak.svg){ .iq-figure }
<figcaption>(a) Heap after a full GC stays flat over five passes; (b) runs, reproducibility and the examples whose
output varies.</figcaption>
</figure>

**Why eight examples vary between passes** (none of them changes a simulation result in a fresh JVM):

| Example | Cause |
|---|---|
| `iQuantumExample5`, `7`, `8`, `iQuantumHybridExample2`, `4` | iQuantum's unseeded lottery placement, by design; statistically equivalent to the original ([E1](successor.md)) |
| `HybridSimulationDemo` | prints its own wall-clock run time ("ran in 54 ms") |
| `CloudSimWorkloadWebExample` | prints wall-clock time ("Finished in 28 seconds") |
| `CloudSimDisksExample` | CloudSim's `CustomLog` installs `java.util.logging` handlers, which are JVM-global, so its log output depends on earlier runs in the same JVM; identical in every fresh JVM |

**Found and fixed by this test**: CloudSim's `NetworkDatacenter` cast every submitted cloudlet to `NetworkCloudlet`,
so `TandemAppExample5` failed; it now runs to completion. A first run also showed a growing heap, which came from the
test harness itself (CloudSim's `Log` kept the first run's capture buffer); with the harness fixed the heap is flat.

- **No leak**: the heap after a full GC must not grow from pass to pass.
- **No carried state**: deterministic examples must print byte-identical output in every pass and in a second JVM.
- **Limits**: QKD with 10⁸ pulses, a 2 001-node repeater chain, and a distance-25 surface code with 10⁶ shots.

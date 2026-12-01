# One clock for every side

Existing simulators each own one layer: CloudSim the cloud, iQuantum the quantum cloud, SeQUeNCe and NetSquid the
network, QKD simulators the link. Questions that cross layers — how long a secure hybrid job waits for key, how a
QPU failure delays a distributed algorithm waiting for entanglement — need the layers **on one clock**.

`HybridSimulation` registers the classical side (CloudSim datacenters, VMs, cloudlets), the quantum side
(iQuantum QDatacenters, QNodes, QTasks) and the network side (a `QuantumNetworkEntity`) as entities of one CloudSim
simulation. Callbacks chain them: a finished cloudlet can request entanglement, a delivered pair can submit a QTask,
a QKD link can gate a transfer.

<figure markdown>
![QKD-secured workflow](../assets/diagrams/qkd_secured_workflow.svg){ .iq-figure }
<figcaption>A novel co-simulation: a BB84 link produces key on the clock; every datacenter-to-QPU transfer consumes one-time-pad and Wegman–Carter key; an eavesdropper drains the pool and delays QTasks.</figcaption>
</figure>


!!! tip "Sub-millisecond events"
    CloudSim's default minimum event gap is 10 ms. For QPUTwin hardware times or network latencies, set
    `.minTimeBetweenEvents(1e-6)` on the builder.

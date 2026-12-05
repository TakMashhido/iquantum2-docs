# QPUTwin digital twins

[QPUTwin](https://github.com/Cloudslab/QPUTwin) is an open-source digital twin of seven real quantum processors:
Quantinuum Helios, IonQ Forte, Rigetti Ankaa-3, IQM Emerald, IBM Heron r3, IBM Nighthawk and Google Willow. It comes
with iQuantum2 (the `qputwin/` folder) and starts by itself when something needs a twin.

| Twin id | Device | Qubits | Technology |
|---|---|---|---|
| `quantinuum_helios` | Quantinuum Helios | 98 | trapped ion, all-to-all |
| `ionq_forte` | IonQ Forte | 36 | trapped ion, all-to-all |
| `rigetti_ankaa_3` | Rigetti Ankaa-3 | 84 | superconducting |
| `iqm_emerald` | IQM Emerald | 54 | superconducting |
| `ibm_heron` | IBM Heron r3 | 156 | superconducting |
| `ibm_nighthawk` | IBM Nighthawk r1 | 120 | superconducting |
| `google_willow` | Google Willow | 105 | superconducting |

## How iQuantum2 finds or starts QPUTwin

When a scenario, an example, Studio or your code asks for twins (`QPUTwinService.ensure(...)`):

1. If a QPUTwin answers at `QPUTWIN_URL` (default `http://localhost:8000`) with those twins online, it is used.
2. Otherwise the bundled QPUTwin is installed with `uv` (by `./setup.sh` or on first use; again only when its lock
   file changes) and started:
   one worker per twin and an orchestrator, on local ports. Their logs go to `output/qputwin/`.
3. The processes stop when the program that started them exits.

<figure markdown>
![How iQuantum2 finds or starts QPUTwin](../assets/diagrams/qputwin_service.svg){ .iq-figure }
<figcaption>A QPUTwin that already runs the wanted twins is used as it is. A QPUTwin set with
<code>QPUTWIN_URL</code> that lacks a twin is reported, never replaced. Otherwise the bundled QPUTwin is synced with
uv, started and checked before the run continues.</figcaption>
</figure>

| Setting (property or variable) | Default | Effect |
|---|---|---|
| `qputwin.url` / `QPUTWIN_URL` | `http://localhost:8000` | a QPUTwin to use; if it lacks a needed twin, the run says so instead of starting another |
| `qputwin.autostart` / `QPUTWIN_AUTOSTART` | `true` | `false`: never start the bundled QPUTwin |
| `qputwin.twins` / `QPUTWIN_TWINS` | all seven | twins to start, comma-separated |
| `qputwin.home` / `QPUTWIN_HOME` | `qputwin/` | another QPUTwin checkout |
| `qputwin.apiKey` / `QPUTWIN_API_KEY` | none | API key of a QPUTwin with authentication turned on |

Pass properties with `JAVA_OPTS`, for example `JAVA_OPTS=-Dqputwin.twins=ionq_forte,ibm_heron bin/iquantum2 ...`.

## Step by step: keep QPUTwin running

Starting the seven twins takes a few seconds. To start them once and reuse them across many runs:

1. In one terminal: `bin/iquantum2 qputwin start` (or `bin/iquantum2 qputwin start ionq_forte ibm_heron` for only
   some twins). It prints the address, for example `http://127.0.0.1:8000`.
2. In another terminal, every run uses it: `bin/iquantum2 qputwin status` lists its twins.
3. Press `Ctrl+C` in the first terminal to stop it.

In Studio, **QPUTwin → Start bundled QPUTwin** does the same for every run started from Studio.

## Step by step: QTasks on twins in a scenario

1. Add twins as QNodes with `twin:`:

    ```yaml
    quantum:
      datacenters:
        - name: Twin-Lab
          nodes:
            - {name: Forte, twin: ionq_forte}
            - {name: Heron, twin: ibm_heron}
      qtasks:
        - {count: 6, qubits: 5, layers: 20, shots: 1024}          # a reproducible brickwork circuit of that size
        - count: 2
          shots: 1000
          qasm: bell.qasm                                         # an OpenQASM file next to the scenario, or the program
    ```

2. Run it: `bin/iquantum2 simulate my-twins.yaml`. QPUTwin starts if it is not running.
3. Each QTask is executed by its twin through the QPUTwin API. The simulation advances by the twin's estimate of
   the hardware time, so a slow device takes longer on the clock.
4. In the report, the architecture shows each twin with its coupling map, and *Reliability and digital twins* lists
   every QTask's hardware time and the Hellinger fidelity of the twin's counts to the ideal counts. `results.csv`
   has the same numbers in the `hardware_s` and `fidelity` columns.

QPUTwin publishes no quantum volume or CLOPS, so iQuantum2 estimates both from the calibration, and lottery placement
uses those estimates.

## Step by step: run a circuit on a twin

=== "Studio"
    Open **QPUTwin**, choose a twin and the shots, edit the circuit and press **Run circuit**.

=== "Java"
    ```java
    QPUTwinClient client = QPUTwinService.ensure(List.of("ionq_forte"));      // starts QPUTwin if needed
    QPUTwinResult r = client.run(QPUTwinJob.of("ionq_forte", """
            OPENQASM 2.0; include "qelib1.inc";
            qreg q[3]; creg c[3];
            h q[0]; cx q[0],q[1]; cx q[1],q[2];
            measure q -> c;
            """).shots(2000).seed(7));
    System.out.println(r.counts() + ", hardware time " + r.estimatedJobSeconds() + " s");
    ```

## Step by step: twins as QNodes in Java

```java
QPUTwinClient client = QPUTwinService.ensure(List.of("ionq_forte"));
HybridSimulation.Result result = HybridSimulation.builder("twins").quiet(true).minTimeBetweenEvents(1e-6)
    .quantum(q -> {
        QPUTwinDevice forte = client.device("ionq_forte");
        QNode node = QPUTwinQNodeFactory.create(q.nextNodeId(), forte, new QPUTwinExecutionScheduler(client,
                "ionq_forte", QPUTwinExecutionScheduler.Options.defaults().compareWithIdeal(true).seed(5)));
        q.addDatacenter("Twin-Lab", node);
        q.addQTask(5, 20, 1024, QPUTwinQNodeFactory.STANDARD_GATES, HybridSimulation.line(5), node);
    })
    .run();
for (QTask t : result.qtasks()) {
    System.out.println(t.getAttribute(QPUTwinExecutionScheduler.HARDWARE_SECONDS) + " s, Hellinger F "
            + t.getAttribute(QPUTwinExecutionScheduler.FIDELITY));
}
```

How QTasks map onto twins:

- A QTask with an OpenQASM circuit in its `qasm` attribute runs that circuit.
- An abstract QTask (qubits × layers × shots, as in iQuantum's datasets) runs a reproducible brickwork circuit of
  the same width. Circuits deeper than the synthesis limit are truncated, and their run time is scaled to the full
  depth.
- QTasks too wide to emulate, or rejected by the twin, fall back to iQuantum's CLOPS timing. The reason is recorded
  on the QTask (`qputwin.skipped` or `qputwin.error`).

## The QPUTwin examples

```bash
bin/iquantum2 run QPUTwinExample1         # GHZ-5 on every twin
bin/iquantum2 run QPUTwinExample2         # a workload scheduled across the twins
bin/iquantum2 run QPUTwinExample3         # repetition code on the trapped-ion twins
bin/iquantum2 run QPUTwinChshExample      # CHSH Bell test on every twin
bin/iquantum2 run QPUTwinHybridExample    # a cloud + twin variational loop
```

## Using a QPUTwin elsewhere

To use a QPUTwin on another machine (or QPUTwin's own Docker Compose stack), set `QPUTWIN_URL=http://<host>:8000`.
If it requires an API key, set `QPUTWIN_API_KEY`; it is sent as `Authorization: Bearer <key>`.

QPUTwin targets Linux. On Windows, if `setup.cmd` reports that QPUTwin could not be installed natively, set it up
in WSL2 instead: clone iQuantum2 there, run `./setup.sh` and `bin/iquantum2 qputwin start`, and set
`QPUTWIN_URL=http://localhost:8000` on the Windows side. WSL2 forwards the port, so Studio and the launcher on
Windows use the twins in WSL2. QPUTwin's own
documentation is at <https://koustavmondal.com/qputwin-docs/>.

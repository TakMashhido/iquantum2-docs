# iQuantum2 Studio

iQuantum2 Studio is the desktop application of iQuantum2. In one window you build a scenario, run it, read its
report, run any example, use the QPUTwin digital twins and run single experiments. This page walks through each
screen in the order you use them. The numbers in the screenshots match the numbered steps.

Every screenshot on this page is produced by the Studio tour, which also tests each step: it clicks through the
screens as described here, checks the outcome of every step and fails the build when one is wrong
([Testing](../development/testing.md#iquantum2-studio)).

## Open Studio

```bash
bin/iquantum2 gui                                  # Linux, macOS, WSL
bin\iquantum2 gui                                  # Windows
bin/iquantum2 gui scenarios/full-stack.yaml        # open a scenario straight away
```

You can also double-click `modules/iquantum-examples/target/iquantum2-2.0.0.jar` in your file manager. Studio needs
a desktop; on a server, use `bin/iquantum2 simulate` instead.

The rail on the left is the same on every screen. **Build**, **Run** and **Report** are the three steps of the
workflow, numbered in that order; **Examples**, **QPUTwin** and **Lab** are tools; **Settings** is at the bottom.
The bar along the bottom shows messages and how many twins are online.

## Home

![Home screen](../assets/studio/01-home.png){ .iq-figure }

1. **Ready-made scenarios**: the scenarios in `scenarios/`, with their descriptions. Click one to open it in Build.
2. **Recent scenarios**: the files you opened or ran, most recent first. Click one to open it.
3. **The three steps**: a button for each step of the workflow.
4. **This installation**: the Java version, the iQuantum2 folder, where the bundled QPUTwin is and where reports
   go. If QPUTwin is missing, this says which command fetches it.
5. **Build** in the rail opens the scenario editor, as do the buttons in 3.

## Step 1: build a scenario

### Open or start a scenario

![Build screen, General section](../assets/studio/02-build-general.png){ .iq-figure }

1. **New** starts an empty scenario, or a copy of a ready-made one.
2. **Open…** reads a YAML or JSON scenario file.
3. **Builder** shows the scenario as forms and tables; **YAML** shows the same scenario as text. Studio keeps both
   views in step: edit either one.
4. The **sections** of the builder. **General** holds the name, the description, the seed (the same seed gives the
   same report), the workflow and the QTask placement.
5. **Check** validates the scenario with the same loader the simulator uses.
6. **Run** saves the scenario and starts a run (step 2).
7. The **status line** says *Ready to run* with a summary of the scenario, or names the key that is wrong.

### Describe the classical cloud

![Build screen, Classical cloud section](../assets/studio/03-build-classical.png){ .iq-figure }

1. **Datacenters**: hosts, PEs per host, MIPS per PE and RAM.
2. **VMs**: groups of identical VMs (count, MIPS, PEs, RAM).
3. **Cloudlets**: groups of identical cloudlets (count, length in MI, PEs).

Every table has **Add**, **Duplicate** and **Remove**. Double-click a cell to edit it; a cell with a fixed set of
values opens a list.

### Describe the quantum cloud

![Build screen, Quantum cloud section](../assets/studio/04-build-quantum.png){ .iq-figure }

1. **QNodes**: each row is one QPU in a quantum datacenter. Its kind is *ibm* (a calibrated device of the dataset,
   for example `ibm_oslo`), *twin* (a QPUTwin digital twin, for example `ionq_forte`; its QTasks really run on the
   twin) or *generic* (give qubits, quantum volume and CLOPS). The Device column suggests every IBM device and twin.
2. **QTasks**: each row is a group of identical QTasks. *circuit* gives qubits, layers and shots; *qasm* gives an
   OpenQASM program or the name of a `.qasm` file next to the scenario; *logical* gives an error-corrected workload
   (logical qubits, depth, T gates, target error).

![Build screen, failures and recovery](../assets/studio/05-build-faults.png){ .iq-figure }

1. **Failures and recovery**, further down the same section. Tick the box to let QNodes fail and recover; QTasks then
   go through the fault-tolerant broker. Choose the failure model (exponential, Weibull, or none for scheduled
   outages only), the mean time between failures and to repair, how QTasks recover (checkpoint keeps finished
   shots, retry starts over), how many retries are allowed and how the broker picks a QNode. Add **scheduled
   outages** to take a named QNode down at a given time.

### Describe the network and the QKD links

![Build screen, Network section](../assets/studio/06-build-network.png){ .iq-figure }

1. **Nodes** with the coherence time of their quantum memories.
2. **Fibre links** between nodes, with their length.
3. **Entanglement requests**: pairs to deliver between two nodes, their minimum fidelity, a cutoff for stored links
   and the number of purification rounds.

![Build screen, QKD links section](../assets/studio/07-build-qkd.png){ .iq-figure }

1. **QKD links**: BB84 links that produce key on the clock. Set an eavesdropper and its time window to see the
   attack in the report.

### Add experiments

![Build screen, Experiments section](../assets/studio/08-build-experiments.png){ .iq-figure }

1. **Experiments** run after the simulation with the scenario's seed and get their own report pages. Type the
   parameters as `key=value` pairs, or use the [Lab](#lab), which fills this table for you.

### Edit the YAML and fix a mistake

![Build screen, YAML view](../assets/studio/09-build-yaml.png){ .iq-figure }

1. Switch to **YAML**.
2. The editor shows the scenario as text. What you type here is what the simulator reads.

![Build screen, an error](../assets/studio/10-build-error.png){ .iq-figure }

1. Press **Check** after an edit. Here the key `pes_per_host` was mistyped: the status line names the exact place,
   `classical.datacenters[0].pes_per_hots: unknown key`, and lists the keys that are allowed there.
2. Correct the text and press **Check** again; the status line returns to *Ready to run*.

## Step 2: run it

![Run screen during a run](../assets/studio/11-run-progress.png){ .iq-figure }

1. The **status line** names the scenario and the folder the report goes to (by default `output/<scenario name>/`,
   set in Settings). The clock on the right counts the run's wall-clock time.
2. **Stop** ends the run at once. Each run is a separate Java process, so stopping one never affects Studio or
   other runs.
3. The **console** shows everything the simulation prints, including QPUTwin starting when the scenario uses twins.

![Run screen after the run](../assets/studio/12-run-finished.png){ .iq-figure }

1. When the run ends, the status line says *Finished* and where the report is.
2. **Open report** shows it (Studio also opens it by itself).
3. The console ends with the makespan and the counts of cloudlets, QTasks, pairs and key bits, and the paths of the
   files written.

## Step 3: read the report

![Report screen, pages](../assets/studio/13-report-pages.png){ .iq-figure }

1. **Page thumbnails**: click one to show that page.
2. **The page**, drawn from the vector PDF.
3. **Zoom**: fit the width of the window, or 100 %, 150 % or 200 %.
4. **Open PDF** opens `report.pdf` in your PDF viewer.
5. **Show files** opens the report folder with `figures/*.svg`, `results.csv` and `summary.json`.
6. The **tabs**: Pages, Results and Summary.

![Report screen, results](../assets/studio/14-report-results.png){ .iq-figure }

1. Type in the **filter** to keep the matching rows, for example `qtask`, `outage`, `Forte` or `experiment`.
2. The **results table** has one row per cloudlet, QTask, delivered pair, key block, outage and experiment
   metric. QTasks on a twin show the Hellinger fidelity and the twin's hardware time; retried QTasks show their
   attempts, failures and lost time; logical QTasks show their surface-code plan. Click a column title to sort.

![Report screen, summary](../assets/studio/15-report-summary.png){ .iq-figure }

1. The **summary**: totals, the experiments' conclusions and the provenance (the scenario's SHA-256, the seed, the
   time and the versions), as written to `summary.json`.

## Examples

![Examples screen](../assets/studio/16-examples.png){ .iq-figure }

1. **Search**, for example `qkd`, `network` or `QPUTwin`.
2. The **examples**, grouped by package: CloudSim 7, iQuantum and iQuantum2.
3. Select one and press **Run example**. Add arguments in the field to its left if the example takes any.
4. The **console** shows the example's output and its exit code. QPUTwin examples start the bundled QPUTwin by
   themselves.

## QPUTwin

![QPUTwin screen](../assets/studio/17-qputwin.png){ .iq-figure }

1. The **QPUTwin in use** and how many twins are online.
2. The **twins**: vendor, device, technology, qubits, connectivity and status.
3. **Start bundled QPUTwin** starts all seven twins for every run started from Studio. **Install** prepares
   QPUTwin's Python environment the first time; **Stop** stops a QPUTwin that Studio started.
4. Choose a **twin** and the number of shots. Tick *Ideal* for a noiseless run.
5. Edit the **OpenQASM** circuit (a 3-qubit GHZ circuit to start with).
6. **Run circuit** sends it to the twin.
7. The **measured probabilities**. The line below gives the most frequent outcome, the circuit's native depth and
   two-qubit gates after compilation for that device, and the twin's estimate of the hardware time. On the GHZ
   circuit, a good device puts almost all shots on `000` and `111`.

## Lab

![Lab screen, BB84](../assets/studio/18-lab-bb84.png){ .iq-figure }

1. Choose an **experiment**: BB84, E91, teleportation, superdense coding, entanglement swapping, entity
   authentication, quantum-readout PUF, Wiesner money, error-correction rates, a surface-code resource plan, or a
   Bell test on a twin.
2. Set its **parameters**. Each has its default filled in and its allowed range next to it. Here the eavesdropper
   intercepts half of the photons.
3. **Run experiment**.
4. The **conclusion**. Here the error rate is above the 11 % abort threshold, so BB84 aborts and no key is produced.
5. The **result table**: each measured quantity, with its reference (an analytic value or a bound) in the last
   column.

![Lab screen, error-correction rates](../assets/studio/19-lab-qec.png){ .iq-figure }

1. **Error-correction rates** take a code, distances, physical error rates and a noise channel.
2. The **chart** shows the logical error rate against the physical error rate for each distance, on a logarithmic
   axis. Below the threshold, where the curves cross, a larger distance gives a lower logical error rate.

![Lab screen, resource plan](../assets/studio/20-lab-plan.png){ .iq-figure }

1. **Add to scenario** adds the experiment, with the values you changed, to the scenario in Build.
2. A **resource plan** gives the code distance, the physical qubits, the run time and the total logical error, or
   says why the device is too small.

![Build screen with the added experiment](../assets/studio/21-build-experiment-added.png){ .iq-figure }

1. The experiment is now a row of the scenario's **Experiments**, and runs with the scenario.

## Settings

![Settings screen](../assets/studio/22-settings.png){ .iq-figure }

1. **Theme**: light or dark. It applies at once.
2. **QPUTwin address**: a QPUTwin to use instead of the bundled one. Leave it empty to use `QPUTWIN_URL`, or the
   bundled QPUTwin.
3. **QPUTwin start**: whether runs may start the bundled QPUTwin.
4. **Memory per run**: the Java heap of each run, for example `8g` for large scenarios.
5. **Reports folder**: where runs write their reports.
6. **Save settings**. Settings are kept between sessions on this computer.

## Dark theme

![Build screen, dark theme](../assets/studio/23-dark-build.png){ .iq-figure }

![Report screen, dark theme](../assets/studio/24-dark-report.png){ .iq-figure }

## Keeping the screenshots current

The screenshots are regenerated by the tour, which runs every step on this page without a window:

```bash
java -Dstudio.tour=docs/assets/studio -cp modules/iquantum-examples/target/iquantum2-2.0.0.jar \
     org.iquantum.gui.Studio scenarios/full-stack.yaml
```

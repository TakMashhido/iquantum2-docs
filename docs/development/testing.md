# Testing

```bash
./mvnw test                                                    # every module
./mvnw test -pl modules/iquantum                               # quantum, network, QEC, fault-tolerance library
./mvnw test -pl modules/iquantum-qputwin                       # includes the live QPUTwin tests
QPUTWIN_AUTOSTART=false ./mvnw test -pl modules/iquantum-qputwin   # skips them unless a QPUTwin already runs
```

The live QPUTwin tests use the QPUTwin at `QPUTWIN_URL` if it runs, and otherwise start the bundled one (it needs
uv). They are skipped only when QPUTwin cannot be started.

| Module | Tests |
|---|---|
| `cloudsim`, `cloudsim-examples` | CloudSim's own suites (167 and 13 tests), plus a test of the event-dispatch fix |
| `iquantum` | 109 tests. Quantum communication: qubit engine, Cascade, Toeplitz hashing (both algorithms give the same bits), Wegman–Carter, BB84 with and without attacks, E91, entanglement applications against closed forms, the QKD link on the clock. Security: authentication, PUF and money against binomial theory. Plus the iQuantum core and `HybridSimulation`. QEC: code validity; exhaustive decoding of every error up to weight (d−1)/2; Monte Carlo against exact results; threshold. Fault tolerance: retry, checkpoint, wait-for-repair, logical placement, reproducible random failures. Quantum networks: physics, routing, rates, cutoffs, purification, deadlines, contention, the network seed, hybrid runs. |
| `iquantum-qputwin` | 18 tests: a stand-in server with recorded QPUTwin responses, and live tests (twin profiles, Bell states and a full simulation on every running twin, and the repetition code) on the bundled or configured QPUTwin |
| `iquantum-report` | 14 tests: every shipped scenario parses; JSON input and errors named by path; pipeline stage order; reproducible placement across datacenters; the scenario seed reaches the network; `simulate` finds `.qasm` files next to the scenario; attacked QKD blocks abort; failures are recovered and logical QTasks planned; every experiment type runs; the PDF is valid with every page, and the CSV and JSON hold every row |
| `iquantum-gui` | 2 tests: every shipped scenario survives the Studio builder unchanged (YAML → tables → YAML), and a scenario built in the tables is valid |
| `iquantum-examples` | 39 tests, including the Studio tour and the layout of an installed copy: every example discovered by the launcher, CloudSim examples run through it, smoke runs of every new example, and the QPUTwin examples' message when QPUTwin cannot start |

`bin/iquantum2 run-all` runs every example end to end.

## iQuantum2 Studio

`StudioTourTest` (module `iquantum-examples`) drives every screen of Studio without a window, as a user would, and
checks each step:

| Screen | What the tour does and checks |
|---|---|
| Home | shows the ready-made scenarios, recent files and the installation |
| Build | opens `scenarios/full-stack.yaml` (*Ready to run*), shows every section and the YAML, types a misspelt key and checks that the status line names `pes_per_hots: unknown key`, then restores it |
| Run | runs the scenario in a separate JVM, waits for it, checks that it finished |
| Report | waits for every page to render (10 for this scenario), filters the results to the QTasks, shows the summary |
| Examples | finds and runs `iQuantumExample1` in a separate JVM and checks its exit code 0 |
| QPUTwin | runs a GHZ circuit on the `ionq_forte` twin and checks that counts come back (skipped, with the reason, when QPUTwin cannot start) |
| Lab | runs all eleven experiments and checks that each returns results without an error; adds a resource plan to the scenario and checks that Build shows it |
| Settings, theme | shows the settings, switches to the dark theme and back |

`ScenarioModelTest` (module `iquantum-gui`)
checks that every shipped scenario passes through Studio's builder unchanged.

## Every example

`bin/iquantum2 run-all` runs each example in its own JVM and reports those that fail or log an exception: all 113
run successfully (the Py4J gateway waits for a Python client and is skipped). CloudSim's `ContainerOverbooking`,
which also fails upstream, now runs: it had passed its loop index as the overbooking percentile.


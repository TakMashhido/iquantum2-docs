# Successor validation

## E1 — iQuantum2 reproduces iQuantum

Every example the two toolkits share is run in both. Deterministic examples must match row by row (only the
quantum datacenter's entity id shifts by one, because iQuantum2 registers an extra service); examples that place
QTasks with the unseeded lottery are compared as distributions over 40 runs per toolkit. iQuantum2 runs with
`-Diquantum.legacyLottery=true`, i.e. with iQuantum's original ticket rules
(`python validation/differential_iquantum.py --mode legacy`).

--8<-- "docs/research/_tables/e1.md"

<figure markdown>
![Successor equivalence](../assets/figures/F1_successor_equivalence.svg){ .iq-figure }
<figcaption>Deterministic rows are identical; lottery-placed makespans are indistinguishable.</figcaption>
</figure>

### With the corrected lottery

iQuantum2 corrects two ticket rules of iQuantum's QNode lottery (see
[Scenario files and PDF reports](../guide/scenarios.md#what-the-reports-revealed)). The same comparison with the
corrected rules (`--mode corrected`, `results/validation/differential_corrected.json`) shows where they matter:

| Example | Mean makespan iQuantum | Mean makespan iQuantum2 (corrected) | KS p | Allocation χ² p | Verdict |
|---|---|---|---|---|---|
| `iQuantumExample5` | 107,172.8 | 104,261.2 | 0.266 | 0.228 | unchanged |
| `iQuantumExample7` | 528,606.0 | 486,742.0 | < 0.001 | < 0.001 | **8 % shorter makespan** |
| `iQuantumExample8` | 105,047.6 | 104,826.2 | 0.990 | 0.876 | unchanged |
| `iQuantumHybridExample2` | 18,691.6 | 19,049.6 | 0.405 | 0.495 | unchanged |
| `iQuantumHybridExample4` | 685,263.6 | 685,263.6 | 1.000 | < 0.001 | same makespan, different QNodes |

The deterministic examples stay identical in both modes. `iQuantumExample7` and `iQuantumHybridExample4` use five
27-qubit devices, two of which are twins (`ibm_auckland` and `ibm_cairo`, both QV 64 and 2,400 CLOPS). Under
iQuantum's rule each twin held 2 tickets against 1–100 for the others, so two of the five devices sat almost idle.
With the corrected rule they hold the tickets their attributes earn. In `iQuantumExample7` the makespan falls by
8 %. In `iQuantumHybridExample4` the QTasks move to different QNodes, but the makespan does not change: it is the
same in every run of both toolkits, so it does not depend on this placement. Exact reproduction of iQuantum remains available through the legacy mode.

## Results published with iQuantum

The iQuantum paper (Nguyen, Usman and Buyya, *Software: Practice and Experience* 54(6), 2024) reports a sample
simulation and a cloud-edge performance evaluation. Both were re-run.

**Sample simulation.** Two QTasks (100 layers and 4 000 shots; 50 layers and 1 000 shots) on an `ibmq_oslo` QNode
with quantum volume 32 and 2 600 CLOPS. The paper's event log reports completions at 153.86 s and 173.09 s;
iQuantum2 reproduces both exactly.

**Cloud-edge performance evaluation.** Five 27-qubit edge QNodes and six 127-qubit cloud QNodes, lottery backend
selection and space-shared QNodes, on four MQT Bench workload sets. The scenario ships with both toolkits
(`iQuantumHybridExample4`), with revised versions of the sets (298, 1 133, 5 818 and 7 315 QTasks). Each set ran five
times in each toolkit (medians; completion and cumulative QPU time in simulated hours):

| Set | Published | iQuantum wall (s) | iQuantum MB | iQuantum2 wall (s) | iQuantum2 MB | Completion (h) | QPU (h) |
|---|---|---|---|---|---|---|---|
| 1 | 0.5–1 s, 117.8 MB | 0.37 | 141 | 0.43 | 146 | 25.1 / 25.0 | 62.5 / 62.8 |
| 2 | 0.5–1 s, 241.6 MB | 0.55 | 214 | 0.58 | 203 | 234.8 / 231.0 | 538.1 / 547.6 |
| 3 | – | 4.05 | 604 | 3.77 | 588 | 17 613 / 17 613 | 17 613 / 17 613 |
| 4 | about 8 s, 910.95 MB | 4.24 | 581 | 3.86 | 586 | 17 613 / 17 613 | 18 530 / 18 537 |

The two toolkits agree within the spread of the unseeded lottery. The re-run also shows two effects that the
published evaluation could not: the corrected lottery shortens Sets 1 and 2 by 28 % and 21 %, and on Sets 3 and 4 the
completion time equals the cumulative QPU time because the shipped scenario gives all six cloud QNodes one scheduler
instance. With one scheduler per QNode, iQuantum2 finishes Sets 3 and 4 in 4 164.0 and 4 068.2 h, 4.2 and 4.3 times
sooner.

## E2 — scalability

The same workload source is compiled against each toolkit; each configuration runs five times in a fresh JVM.

--8<-- "docs/research/_tables/e2.md"

<figure markdown>
![Scalability](../assets/figures/F2_scalability_vs_iquantum.svg){ .iq-figure }
<figcaption>Wall time and peak heap against QTasks and QNodes (median of 5, min–max bars).</figcaption>
</figure>

iQuantum2 is as fast or slower up to 1 000 QTasks (JVM and engine start-up dominate) and faster above: 95× with
100 000 QTasks, where iQuantum's broker and scheduler search their QTask lists in quadratic time (iQuantum2 handles
them in linear time since 19 December 2026), and 16× with 1 000 QNodes, from the linear lottery placement. Peak heap is measured before
garbage collection, so it mostly reflects GC timing; [E9](stress.md) measures retained heap.

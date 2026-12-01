# Error correction and fault tolerance

<figure markdown>
![QEC and fault tolerance](../assets/diagrams/ft_qec_pipeline.svg){ .iq-figure }
<figcaption>Code-level estimates size the workload; on the clock, logical QTasks meet QNode failures and recovery.</figcaption>
</figure>


**Codes.** `CodeLibrary` builds repetition, Steane, Shor and rotated surface codes of any odd distance as
`CssCode`s. **Decoders.** Matching-graph codes use `UnionFindDecoder` (Delfosse–Nickerson) with weighted growth by
default; other codes use a minimum-weight lookup table. **Monte Carlo.** `QecSimulator` samples Pauli noise by
geometric skipping and runs on any number of threads with identical results. **Planning.** `FaultTolerantPlanner`
chooses the surface-code distance for a target logical error and reports physical qubits, patches, magic-state
factories and run time.

**On the clock.** `FaultInjector` fails and repairs QNodes (exponential or Weibull), `FaultTolerantQBroker` retries,
checkpoints or waits, and `LogicalQTask`s are planned per QNode.

On a single core the decoder loop matches PyMatching 2 end to end at d = 7–9; MWPM remains more accurate
(threshold 9.5 % vs 9.1 % at d ≤ 9), as expected for union-find ([details](../research/comparison.md#error-correction)).

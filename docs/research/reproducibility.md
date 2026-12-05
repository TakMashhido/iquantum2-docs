# Reproducibility

The results on these pages were measured on one laptop with an Intel Core i5-12450H processor (8 cores, 12 threads)
and 16 GB of memory, under OpenJDK 25.0.4 and Python 3.13. The compared tools were iQuantum 1.0, SeQUeNCe 1.3.1,
QuNetSim 0.1.3, Stim 1.16.0, PyMatching 2.4.0 and Qiskit 2.6.2 with Qiskit Aer 0.18.4.

- **Seeds** are fixed in every experiment; QEC results are identical for any number of threads.
- **Provenance**: every figure records the raw data it was drawn from and the transformations applied to it.
- **Environment**: each experiment records the CPU, Java and package versions it was measured with.
- **Timing** varies between machines and runs; compare ratios measured on the same machine.

The benchmark suite that compared iQuantum2 with the other tools is not part of the 2.0.0 release; the tables and
figures on these pages are its recorded outputs. The case studies, by contrast, are examples that ship with
iQuantum2, and anyone can run them:

```bash
bin/iquantum2 run QkdAttackExample              # BB84 under attack, with the ground-truth audit
bin/iquantum2 run QuantumSecuredCloudExample    # the QKD-secured workflow
bin/iquantum2 run FaultToleranceExample1        # recovery policies on failing QPUs
bin/iquantum2 run FaultToleranceExample2        # surface-code plans
bin/iquantum2 run QPUTwinExample1               # GHZ-5 on every twin
bin/iquantum2 run QPUTwinChshExample            # CHSH on every twin
bin/iquantum2 run EntanglementQkdExample        # E91 with a Bell test
bin/iquantum2 run QuantumAuthenticationExample  # authentication, PUF and quantum money against exact values
bin/iquantum2 simulate scenarios/full-stack.yaml
```

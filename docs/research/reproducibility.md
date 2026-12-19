# Reproducibility

The results on these pages were measured on one laptop with an Intel Core i5-12450H processor (8 cores, 12 threads)
and 16 GB of memory, under OpenJDK 25.0.4 and Python 3.13. The compared tools were iQuantum 1.0, SeQUeNCe 1.3.1,
QuNetSim 0.1.3, Stim 1.16.0, PyMatching 2.4.0 and Qiskit 2.6.2 with Qiskit Aer 0.18.4.

- **Seeds** are fixed in every experiment; QEC results are identical for any number of threads.
- **Environment**: each experiment records the CPU, Java and package versions it was measured with.
- **Timing** varies between machines and runs; compare ratios measured on the same machine.
- **Repeat run.** The whole suite was run again on the same machine 17 days later (19 December 2026). Every
  deterministic output was identical and every statistical test passed again. Ratios of wall times changed by at
  most 8 % (16.3× instead of 16.1× over iQuantum at 1 000 QNodes; 533–13 341× instead of 552–13 273× over
  QuNetSim), except against PyMatching 2, which itself ran 8–35 % faster, so the single-thread ratio fell from
  0.70–1.15× to 0.56–1.05×.
- **After the speed fixes** of 19 December 2026 (linear QTask lists in the brokers and schedulers, Karatsuba
  privacy amplification), E2 was measured again and the iQuantum comparisons give identical deterministic rows.
- **Case studies** are reported as means over 30 or 50 seeds with 95 % confidence intervals in the paper; each
  example below runs one seed of the same workload.

The benchmark suite that compared iQuantum2 with the other tools is not part of the 2.0.0 release; the results on these
pages are its recorded outputs. The case studies, by contrast, are examples that ship with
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

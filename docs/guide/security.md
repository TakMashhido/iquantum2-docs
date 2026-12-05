# Security experiments

```java
OpticalChannel link = OpticalChannel.fibre(5, 0.2, 0.03, OpticalChannel.Detector.snspd());

// 1. entity authentication: 48 qubits per session, accept up to 10 % errors
var c = new QuantumEntityAuthentication.Config(48, 0.10, link, QuantumEntityAuthentication.Prover.HONEST, 0.5);
var honest = QuantumEntityAuthentication.experiment(c, 20_000, 1);
var impostor = QuantumEntityAuthentication.experiment(c.with(QuantumEntityAuthentication.Prover.IMPERSONATOR), 20_000, 2);
System.out.printf("FRR %.4f (exact %.4f), FAR %.2e (exact %.2e)%n", 1 - honest.acceptanceRate(),
        1 - honest.analyticAcceptance(), impostor.acceptanceRate(), impostor.analyticAcceptance());

// 2. quantum-readout PUF: 256 challenges, 2 % readout noise
QuantumReadoutPuf puf = new QuantumReadoutPuf(256, 0.02, 42);
double cloner = puf.authenticate(20, 0.1, QuantumReadoutPuf.Responder.OPTIMAL_CLONING, 5_000, 6).acceptanceRate();

// 3. Wiesner money: 8 qubits, no storage noise, zero tolerance
WiesnerMoney.Result m = WiesnerMoney.run(8, 0, 0, 20_000, 7);
System.out.println(m.counterfeitRate() + " vs (5/8)^8 = " + m.analyticCounterfeit());
```

Every experiment reports the measured rate next to its exact value, so a modelling error shows up immediately.
`QuantumAuthenticationExample` prints full threshold sweeps.

## CHSH on digital twins

`ChshExperiment.run(client, backend, shots, noiseScale, seed)` (module `iquantum-qputwin`) runs the four CHSH
circuits on a QPUTwin twin and reports S, so a twin's noise can be checked against the classical bound;
`QPUTwinChshExample` runs it on every twin at calibrated and 5× noise.

## Step by step: security experiments without code

1. Open Studio's **Lab** (or add `experiments:` to a scenario).
2. Choose **Entity authentication**, set the prover to *impersonator* and press **Run experiment**: the accepted
   sessions are the false-accept rate, shown next to its analytic value. Set the prover to *honest* for the
   false-reject rate, or *partial_knowledge* with a known fraction for a partly informed attacker.
3. Choose **Quantum-readout PUF** and compare *genuine*, *measure_resend* and *optimal_cloning* responders.
4. Choose **Wiesner quantum money**: the counterfeit rate falls as the banknote gets more qubits.
5. Choose **Bell test on a QPUTwin twin** to check a twin's noise against the classical bound (QPUTwin starts by
   itself).
6. **Add to scenario** keeps each experiment, so one run of the scenario reproduces them all in its report.

```yaml
experiments:
  - {type: authentication, prover: impersonator, rounds: 64, threshold: 0.15}
  - {type: puf, responder: optimal_cloning, challenges: 256}
  - {type: money, qubits: 20, trials: 4000}
  - {type: twin_chsh, twin: ionq_forte, shots: 2000}
```

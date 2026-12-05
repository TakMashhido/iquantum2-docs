# QKD and communication

## BB84 over fibre

```java
OpticalChannel fibre = OpticalChannel.fibre(50);                    // 0.2 dB/km, 1 % misalignment, SNSPD
BB84.Result r = BB84.run(BB84.Config.weakCoherent(20_000_000, 0.5, true, fibre, 11));
System.out.printf("QBER %.4f, key %d bits (%.2e per pulse), keys match %b, secure %b%n",
        r.qber(), r.finalKeyBits(), r.keyRatePerPulse(), r.keysMatch(), r.secure());
```

`Config.singlePhoton(...)` uses an ideal source; `withEve(Eavesdropper.interceptResend(f))` or
`withEve(Eavesdropper.photonNumberSplitting())` adds an attacker. `r.eveRawKnowledge()` is the fraction of the raw
key Eve actually knows, and `r.secure()` is the [ground-truth audit](../concepts/security.md).

## E91 with a Bell test

```java
E91.Result e = E91.run(E91.Config.symmetric(200_000, 20, 5));       // source in the middle of 20 km
System.out.printf("S = %.3f ± %.3f, violation %b, DI fraction %.3f%n",
        e.chsh(), e.chshError(), e.bellViolation(), E91.deviceIndependentFraction(e.chsh()));
```

## A QKD link on the simulation clock

```java
BB84.Config block = BB84.Config.weakCoherent(200_000, 0.5, true, OpticalChannel.fibre(25), 1);
QkdLinkEntity link = new QkdLinkEntity("QKD", block, 0.2, 128, 10.0);   // a block every 0.2 s for 10 s
link.setEavesdropperAt(3.0, Eavesdropper.interceptResend(1.0));         // attack from t = 3 s
link.request(16_384, () -> sendEncrypted(payload));                     // called when the key is there
```

Each block consumes 128 bits for Wegman–Carter authentication of the classical channel; requests wait while
the pool is empty. `QuantumSecuredCloudExample` is a complete hybrid workflow built this way.

## Entanglement applications

`EntanglementApplications.teleportation(F, trials, seed)`, `superdenseCoding(F, channel, trials, seed)` and
`entanglementSwapping(F1, F2, trials, seed)` run the protocols on Werner pairs of fidelity F and return a mean
with its standard error.

## Step by step: a QKD link under attack in a scenario

1. Add a link and, if you want, an eavesdropper with its time window:

    ```yaml
    qkd:
      - name: Lab-to-QPU
        km: 25
        pulses_per_block: 200000
        block_s: 0.2
        horizon_s: 10
        eavesdropper: {strategy: intercept_resend, fraction: 1.0, from_s: 3, until_s: 6}
    ```

2. Run it: `bin/iquantum2 simulate scenarios/qkd-secured-cloud.yaml`.
3. The QKD page plots the key of every block and its QBER, with the 11 % abort threshold and the attack window.
   A block aborts if the eavesdropper was active at any time while it was sent; outside the window the key returns.

## Step by step: protocol experiments

1. Add experiments to a scenario, or open Studio's **Lab**:

    ```yaml
    experiments:
      - {type: bb84, km: 50, pulses: 2000000, eavesdropper: photon_number_splitting}
      - {type: e91, km: 10, pairs: 20000}
      - {type: teleportation, fidelity: 0.9}
      - {type: superdense, fidelity: 0.9, km: 10}
      - {type: swapping, f1: 0.95, f2: 0.95}
    ```

2. Run the scenario (or **Run experiment** in the Lab).
3. Read the result: BB84 reports the QBER, the single-photon bound, the final key and the ground-truth audit
   (*SECURE*, *LEAKED* or *aborted*); E91 reports the CHSH value S against the classical bound 2; the
   entanglement applications report their fidelity or success rate with its standard error.

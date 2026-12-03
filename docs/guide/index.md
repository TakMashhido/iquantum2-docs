# User guide

Step-by-step guides for every part of iQuantum2. Most parts can be used in three ways, and each guide shows all
three: in a **scenario file** (no code, gives a PDF report), in **iQuantum2 Studio** (the desktop application), and
from **Java**.

## Start here

| Guide | You will |
|---|---|
| [iQuantum2 Studio](studio.md) | use the desktop application: build, run and read a scenario, run examples, try twins and experiments |
| [Scenario files and PDF reports](scenarios.md) | describe a whole environment in YAML, run it and read its report |

## Each part of iQuantum2

| Guide | You will |
|---|---|
| [Hybrid simulations](hybrid.md) | chain cloudlets, entanglement requests and QTasks on one clock |
| [QPUTwin digital twins](qputwin.md) | run QTasks and circuits on the twins that come with iQuantum2 |
| [Quantum networks](networks.md) | build repeater networks and serve entanglement requests |
| [QKD and communication](communication.md) | run BB84 and E91, put a QKD link on the clock, attack it |
| [Security experiments](security.md) | measure authentication, PUF and quantum-money attacks |
| [Error correction](qec.md) | estimate logical error rates and plan surface-code resources |
| [Fault tolerance](fault-tolerance.md) | make QNodes fail and recover, and run logical workloads |

## A suggested path

1. [Install](../getting-started/installation.md) iQuantum2 and run the [quick start](../getting-started/quickstart.md).
2. Open [Studio](studio.md) and run each ready-made scenario once.
3. Write your own scenario with [Scenario files](scenarios.md), adding one part at a time: a classical cloud, then
   QPUs, then a network, then QKD, then failures and experiments.
4. When you need something a scenario cannot express, use the Java API of the part you need.

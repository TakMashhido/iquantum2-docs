# Project layout

```
.
├── setup.sh                   one-command setup for Linux and macOS
├── setup.cmd, setup.ps1       one-command setup for Windows (setup.cmd runs setup.ps1)
├── mvnw, mvnw.cmd, .mvn/      Maven Wrapper: builds without a Maven installation
├── bin/                       iquantum2 (Linux, macOS) and iquantum2.cmd (Windows) launchers
├── qputwin/                   QPUTwin (git submodule), installed with uv and started when twins are needed
├── scenarios/                 ready-made scenario files for bin/iquantum2 simulate and Studio
├── modules/
│   ├── cloudsim/              CloudSim 7.0.1 core (two bug fixes, see below)
│   ├── cloudsim-examples/     CloudSim 7 examples (unchanged)
│   ├── iquantum/              iQuantum on CloudSim 7, plus qnet, qcomm, qsecurity, qec, faulttolerance and
│   │                          HybridSimulation
│   ├── iquantum-qputwin/      QPUTwin REST client, twin QNodes, execution scheduler, QPUTwinService
│   ├── iquantum-report/       scenario loader and runner, experiments, graphics engine, vector PDF reports
│   ├── iquantum-gui/          iQuantum2 Studio, the desktop application (Swing, FlatLaf)
│   └── iquantum-examples/     all examples and the launcher; builds the runnable iquantum2 jar
├── dataset/iquantum/          IBM calibration data and quantum workloads
└── pom.xml                    org.iquantum:iquantum2:2.0.0
```

This documentation is published from its own repository,
[TakMashhido/iquantum2-docs](https://github.com/TakMashhido/iquantum2-docs).

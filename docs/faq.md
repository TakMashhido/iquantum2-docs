# FAQ

??? question "Does iQuantum2 need Docker, Maven or Python?"
    No Docker, and no Maven: the build uses the Maven Wrapper (`./mvnw`), which downloads Maven by itself. It needs a
    JDK 21 or newer. QPUTwin, which comes with iQuantum2, runs in a Python environment that `uv` creates for you, so
    you never install Python packages yourself. `./setup.sh` (`setup.cmd` on Windows) installs everything that is
    missing ([Installation](getting-started/installation.md)).

??? question "How do I set everything up on a new machine?"
    Clone the repository and run `./setup.sh` on Linux and macOS, or `setup.cmd` on Windows. The script installs
    the missing prerequisites after asking, builds iQuantum2, installs QPUTwin and checks the installation. Run it
    again at any time; it only does what is needed. Its log is `output/setup.log`.

??? question "Do my iQuantum simulations give the same results?"
    Yes. Deterministic examples are identical row by row; lottery placement is statistically identical
    ([E1](research/successor.md)). Placement is now linear in the number of QNodes, and can be seeded.

??? question "Why is QTask placement random?"
    iQuantum's default broker uses an unseeded lottery. Pass a seed to `QNodeSelectionLottery` for reproducible
    placement.

??? question "Can I run two simulations in parallel in one JVM?"
    No: CloudSim keeps static state. Run them one after another (iQuantum2 resets the state between runs) or in
    separate JVMs.

??? question "My QPUTwin examples say QPUTwin could not be started."
    QPUTwin comes with iQuantum2 and starts by itself, but it needs `uv` and the `qputwin/` submodule. Run
    `./setup.sh` (`setup.cmd` on Windows): it installs both and checks that a circuit runs on a twin. Its log is
    `output/setup.log`, and QPUTwin's own logs are in `output/qputwin/`. If `QPUTWIN_URL` is set, iQuantum2 uses that QPUTwin instead; unset it
    to use the bundled one. See [QPUTwin digital twins](guide/qputwin.md).

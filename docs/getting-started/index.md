# Getting started

iQuantum2 runs natively on Windows, macOS and Linux, without Docker. QPUTwin, the digital twins of seven real QPUs,
comes with it and starts by itself when a run needs a twin. There are two ways to install it.

=== "Installer"
    Download the installer for your system from the [iQuantum 2.0.0 release](https://github.com/Cloudslab/iQuantum/releases/tag/v2.0.0). Each one includes a
    Java runtime, iQuantum2 Studio, all 114 examples and QPUTwin, so nothing else needs to be installed.

    | System | Download |
    |---|---|
    | Windows 10 and 11 (x64) | [iQuantum-2.0.0-windows-x64.exe](https://github.com/Cloudslab/iQuantum/releases/download/v2.0.0/iQuantum-2.0.0-windows-x64.exe) |
    | macOS, Apple Silicon (M1 and later) | [iQuantum-2.0.0-macos-arm64.dmg](https://github.com/Cloudslab/iQuantum/releases/download/v2.0.0/iQuantum-2.0.0-macos-arm64.dmg) |
    | macOS, Intel | [iQuantum-2.0.0-macos-x64.dmg](https://github.com/Cloudslab/iQuantum/releases/download/v2.0.0/iQuantum-2.0.0-macos-x64.dmg) |
    | Debian, Ubuntu (x64) | [iquantum_2.0.0_amd64.deb](https://github.com/Cloudslab/iQuantum/releases/download/v2.0.0/iquantum_2.0.0_amd64.deb) |
    | Other Linux (x64) | [iQuantum-2.0.0-x86_64.AppImage](https://github.com/Cloudslab/iQuantum/releases/download/v2.0.0/iQuantum-2.0.0-x86_64.AppImage) |

    Install it like any other application, then open **iQuantum2 Studio**, or use the `iquantum2` command. The
    [installation guide](installation.md#option-1-installers) has the steps for each system.

=== "From source"
    Build it with a JDK 21 or newer. The setup script installs whatever is missing, builds iQuantum2 and QPUTwin, and
    checks the result:

    ```bash
    git clone --branch v2.0.0 --recurse-submodules https://github.com/Cloudslab/iQuantum.git iQuantum2
    cd iQuantum2
    ./setup.sh          # Linux and macOS;  setup.cmd on Windows
    bin/iquantum2 gui   # iQuantum2 Studio
    ```

    The [installation guide](installation.md#option-2-from-source) explains each step and the manual installation.

<div class="iq-grid" markdown>
<div class="iq-card" markdown>
### [Installation](installation.md)
Installers for Windows, macOS and Linux, or one setup script per platform that builds iQuantum2 and QPUTwin from source.
</div>
<div class="iq-card" markdown>
### [Quick start](quickstart.md)
Run your first quantum-cloud, network, QKD and fault-tolerance simulations in five minutes.
</div>
<div class="iq-card" markdown>
### [Example catalogue](examples.md)
114 runnable examples: all 83 of CloudSim 7, all 14 of iQuantum, and 17 for the iQuantum2 features.
</div>
</div>

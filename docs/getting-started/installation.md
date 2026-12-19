# Installation

iQuantum2 installs natively, without Docker, in one of two ways:

1. **[Installers](#option-1-installers)** for Windows, macOS and Linux that include everything. This is the quickest
   way.
2. **[From source](#option-2-from-source)**, where one script per platform takes a fresh clone to a checked
   installation, including QPUTwin, the digital twins that come with iQuantum2. Maven need not be installed: the build
   uses the Maven Wrapper (`mvnw`).

## Option 1: installers

Download the installer for your system from the [iQuantum2 release](https://github.com/Cloudslab/iQuantum/releases/tag/v2.0.0) (version 2.0.0). Each one brings its own Java
runtime, iQuantum2 Studio, the command-line launcher with all 114 examples, the scenarios, the IBM calibration data and
QPUTwin, so nothing else needs to be installed.

| System | Download |
|---|---|
| Windows 10 and 11 (x64) | [iQuantum-2.0.0-windows-x64.exe](https://github.com/Cloudslab/iQuantum/releases/download/v2.0.0/iQuantum-2.0.0-windows-x64.exe) |
| macOS, Apple Silicon (M1 and later) | [iQuantum-2.0.0-macos-arm64.dmg](https://github.com/Cloudslab/iQuantum/releases/download/v2.0.0/iQuantum-2.0.0-macos-arm64.dmg) |
| macOS, Intel | [iQuantum-2.0.0-macos-x64.dmg](https://github.com/Cloudslab/iQuantum/releases/download/v2.0.0/iQuantum-2.0.0-macos-x64.dmg) |
| Debian, Ubuntu (x64) | [iquantum_2.0.0_amd64.deb](https://github.com/Cloudslab/iQuantum/releases/download/v2.0.0/iquantum_2.0.0_amd64.deb) |
| Other Linux (x64) | [iQuantum-2.0.0-x86_64.AppImage](https://github.com/Cloudslab/iQuantum/releases/download/v2.0.0/iQuantum-2.0.0-x86_64.AppImage) |

The SHA-256 checksums of all five files are in [SHA256SUMS](https://github.com/Cloudslab/iQuantum/releases/download/v2.0.0/SHA256SUMS); check a download with
`sha256sum -c SHA256SUMS --ignore-missing` (Linux), `shasum -a 256 -c SHA256SUMS --ignore-missing` (macOS) or
`Get-FileHash` (Windows).

=== "Windows"
    Run `iQuantum-2.0.0-windows-x64.exe`. It installs into `C:\Program Files\iQuantum2` and puts **iQuantum2 Studio**
    in the Start menu and on the desktop. The command-line launcher is `iquantum2.exe` in the same folder:
    ```bat
    "C:\Program Files\iQuantum2\iquantum2.exe" list
    ```
    Remove it in **Settings → Apps → Installed apps**.
=== "macOS"
    Download `iQuantum-2.0.0-macos-arm64.dmg` for Apple Silicon (M1 and later) or `iQuantum-2.0.0-macos-x64.dmg` for
    Intel Macs, open it and drag **iQuantum2 Studio** to Applications. The command-line launcher is inside the app:
    ```bash
    "/Applications/iQuantum2 Studio.app/Contents/MacOS/iquantum2" list
    sudo ln -s "/Applications/iQuantum2 Studio.app/Contents/MacOS/iquantum2" /usr/local/bin/iquantum2   # optional
    ```
    Remove it by moving the app to the Bin.
=== "Debian, Ubuntu"
    ```bash
    sudo apt install ./iquantum_2.0.0_amd64.deb
    iquantum2-studio        # or open iQuantum2 Studio from the applications menu
    iquantum2 list
    ```
    It installs into `/opt/iquantum2`; `sudo apt remove iquantum` removes it.
=== "Other Linux"
    ```bash
    chmod +x iQuantum-2.0.0-x86_64.AppImage
    ./iQuantum-2.0.0-x86_64.AppImage             # iQuantum2 Studio
    ./iQuantum-2.0.0-x86_64.AppImage list        # any iquantum2 command
    ```
    Where FUSE is not available (in some containers), set `APPIMAGE_EXTRACT_AND_RUN=1`.

The installed launcher takes the same commands as `bin/iquantum2`, and `JAVA_OPTS` and the QPUTwin settings work the
same way. An installed iQuantum2 keeps its own files in a per-user folder: `%LOCALAPPDATA%\iQuantum2` on Windows,
`~/Library/Application Support/iQuantum2` on macOS and `~/.local/share/iquantum2` on Linux (set `IQUANTUM2_HOME` to use
another one). The folder holds the outputs of the
examples, copies of the scenarios that you can edit, and QPUTwin with its Python environment, which is downloaded
once, the first time a twin is used. `simulate` writes its report to `output/` in the folder you run it from.

The installers are not code-signed yet. On Windows, SmartScreen asks you to confirm the first start (**More info →
Run anyway**). On macOS, the first start is blocked once: open **System Settings → Privacy & Security** and click
**Open Anyway** next to iQuantum2 Studio.

## Option 2: from source

Build iQuantum2 with a JDK 21 or newer, either with one command or by hand.

### One command

=== "Linux, macOS, WSL2"
    ```bash
    git clone --recurse-submodules https://github.com/Cloudslab/iQuantum.git iQuantum2
    cd iQuantum2
    ./setup.sh
    ```
=== "Windows"
    ```bat
    git clone --recurse-submodules https://github.com/Cloudslab/iQuantum.git iQuantum2
    cd iQuantum2
    setup.cmd
    ```
    `setup.cmd` runs `setup.ps1` with Windows PowerShell 5.1, which is part of Windows; PowerShell 7 works too. You
    can also double-click `setup.cmd` in Explorer. Without Git, download the repository as a ZIP: the script clones
    QPUTwin by itself once Git is installed.

The script runs five steps and prints each one:

1. **Prerequisites.** It looks for a JDK 21 or newer (with `javac`), Git and uv; on Linux and macOS also curl or wget
   and unzip. Anything missing is installed after you confirm, with the system's package manager:

    | System | Package manager | JDK package |
    |---|---|---|
    | Debian, Ubuntu, WSL2 | apt | `openjdk-21-jdk` |
    | Fedora, Red Hat | dnf or yum | `java-21-openjdk-devel` |
    | Arch | pacman | `jdk21-openjdk` |
    | openSUSE | zypper | `java-21-openjdk-devel` |
    | Alpine | apk | `openjdk21-jdk` |
    | macOS | Homebrew | `openjdk@21` |
    | Windows | winget | `EclipseAdoptium.Temurin.21.JDK` |

    uv is installed with its official installer (Homebrew or winget where available). A JDK that is installed but not
    first on `PATH` is found and used; the summary at the end says how to make it the default.
2. **QPUTwin source.** It fetches the `qputwin/` submodule.
3. **Build.** `./mvnw install -DskipTests` (`mvnw.cmd` on Windows) builds the runnable jar. The first build downloads
   Maven 3.9.11 and the dependencies.
4. **QPUTwin.** `bin/iquantum2 setup` installs QPUTwin's Python environment with uv.
5. **Check.** It lists the examples, simulates `scenarios/hybrid-pipeline.yaml` into
   `output/setup-check/report.pdf`, and runs a GHZ circuit on the `ionq_forte` twin.

| Linux, macOS | Windows | Effect |
|---|---|---|
| `--yes` | `-Yes` | install missing prerequisites without asking |
| `--with-tests` | `-WithTests` | run every test while building (several minutes) |
| `--no-qputwin` | `-NoQPUTwin` | skip QPUTwin |
| `--no-check` | `-NoCheck` | skip the final check |
| `--help` | `Get-Help .\setup.ps1` | show the options |

Everything is logged to `output/setup.log`; when a step fails, the script prints the end of the log and stops. The
script can be run again at any time: it only installs or rebuilds what is needed.

!!! note "QPUTwin on Windows"
    QPUTwin runs natively on Windows, with all seven twins; WSL2 is not needed. If its installation fails, `setup.cmd`
    says so and finishes without it, because iQuantum2 works without twins: run `setup.cmd` again once the problem is
    fixed, or point `QPUTWIN_URL` at a QPUTwin that is already running
    ([QPUTwin](../guide/qputwin.md#using-a-qputwin-elsewhere)).

### Manual installation

The same steps by hand, for systems the script does not cover or when you prefer to see each step.

#### 1. Install the tools

| Tool | Version | Check with | Needed for |
|---|---|---|---|
| JDK | 21 or newer (Temurin, OpenJDK or Oracle) | `javac -version` | everything |
| Git | any recent version | `git --version` | getting the code and QPUTwin |
| uv | 0.12 or newer | `uv --version` | QPUTwin (installs Python 3.12+ by itself) |
| Maven | 3.9 or newer, optional | `mvn -version` | nothing: `mvnw` downloads Maven when it is missing |

=== "Debian, Ubuntu, WSL2"
    ```bash
    sudo apt install openjdk-21-jdk git unzip curl
    curl -LsSf https://astral.sh/uv/install.sh | sh
    ```
=== "Fedora, Red Hat"
    ```bash
    sudo dnf install java-21-openjdk-devel git unzip curl
    curl -LsSf https://astral.sh/uv/install.sh | sh
    ```
=== "macOS"
    ```bash
    brew install openjdk@21 git uv   # then follow the symlink hint Homebrew prints for the JDK
    ```
=== "Windows"
    ```powershell
    winget install EclipseAdoptium.Temurin.21.JDK
    winget install Git.Git
    winget install astral-sh.uv
    ```

#### 2. Get iQuantum2 with QPUTwin

```bash
git clone --recurse-submodules https://github.com/Cloudslab/iQuantum.git iQuantum2
cd iQuantum2
```

QPUTwin is the `qputwin/` folder, a git submodule. If you cloned without `--recurse-submodules`, fetch it with
`git submodule update --init qputwin`. The launcher also does this on first use.

#### 3. Build

```bash
./mvnw clean install -DskipTests     # mvnw.cmd on Windows; plain mvn works too. Drop -DskipTests to run every test
```

The build makes one runnable jar with CloudSim 7, iQuantum2, the QPUTwin backends, the report engine, iQuantum2
Studio and every example: `modules/iquantum-examples/target/iquantum2-2.0.0.jar`. The launcher builds it by itself
on first use if it is missing.

#### 4. Install QPUTwin

```bash
bin/iquantum2 setup                 # Linux, macOS, WSL
bin\iquantum2 setup                 # Windows (cmd or PowerShell)
```

`setup` creates QPUTwin's Python environment with `uv` (only its worker and orchestrator dependencies) and prints
where it is. You can skip this step: the first run that needs a twin does it by itself.

#### 5. Check that everything works

```bash
bin/iquantum2 list                                 # every example
bin/iquantum2 simulate scenarios/hybrid-pipeline.yaml
bin/iquantum2 qputwin start                        # starts the seven twins; Ctrl+C stops them
```

The `simulate` command writes `output/hybrid-pipeline/report.pdf`. `qputwin start` prints the address of the
orchestrator and keeps the twins running until you press `Ctrl+C`.

## Open the desktop application

With an installer, open **iQuantum2 Studio** from the Start menu, Applications or the applications menu. From
source:

```bash
bin/iquantum2 gui
```

Or double-click the jar in your file manager. [iQuantum2 Studio](../guide/studio.md) explains every screen.

## Use iQuantum2 as a library

```xml
<dependency>
    <groupId>org.iquantum</groupId>
    <artifactId>iquantum</artifactId>
    <version>2.0.0</version>
</dependency>
<!-- QPUTwin twins as QNodes, and the bundled QPUTwin -->
<dependency>
    <groupId>org.iquantum</groupId>
    <artifactId>iquantum-qputwin</artifactId>
    <version>2.0.0</version>
</dependency>
<!-- scenario files and PDF reports -->
<dependency>
    <groupId>org.iquantum</groupId>
    <artifactId>iquantum-report</artifactId>
    <version>2.0.0</version>
</dependency>
```

`iquantum` brings `org.cloudbus.cloudsim:cloudsim:7.0.1` with it. Run `./mvnw install` in the iQuantum2 folder first so
the artifacts are in your local Maven repository.

## Troubleshooting

| Message | What to do |
|---|---|
| `Java 17 found; iQuantum2 needs Java 21 or newer` | Install a JDK 21 and put it first on `PATH` (or set `JAVA_HOME`). |
| `QPUTwin needs uv` | Run `./setup.sh` (or `setup.cmd`), which installs uv, or install uv yourself and run `bin/iquantum2 setup`. |
| `no JDK 21 or newer found` | The script found only an older Java or a JRE without `javac`. Accept the install, or install a JDK 21 and run the script again. |
| `no terminal to ask; rerun with --yes` | The script runs without a terminal (for example in CI): add `--yes` to let it install prerequisites. |
| `mvnw: Failed to fetch` | The first build downloads Maven from Maven Central: check the network or proxy, or install Maven and run `mvn install -DskipTests`. |
| `No module named qputwin_worker` | The iQuantum2 folder was moved after QPUTwin was installed. iQuantum2 from `main` reinstalls QPUTwin by itself in that case; with the 2.0.0 release, delete `qputwin/.venv` and run `bin/iquantum2 setup`. |
| `the bundled QPUTwin was not found` | Run `git submodule update --init qputwin` in the iQuantum2 folder, or the setup script. |
| `QPUTwin at http://… does not run ionq_forte` | Your `QPUTWIN_URL` points at a QPUTwin without that twin: start its worker there, or unset `QPUTWIN_URL` so iQuantum2 starts its own. |
| `iQuantum2 Studio needs a desktop` | You are on a server: use `bin/iquantum2 simulate` instead. |

This page describes `safecor-emulator`, a hardware-free test and emulation
infrastructure for Safecor and Safecor-based products.

It lets you run Safecor — and any product built on top of it — on a machine that
has **no Xen, no HVM and no real hardware**. The emulated core is a local
Mosquitto broker plus in-process mock peers for the core domains (`Dom0` and
`sys-usb`), together with OS/hardware fakes that make the `safecor` library
behave as if it were running on a real, fully equipped machine.

The source code is available in the
[emulator](https://github.com/TristanIsrael/Safecor/tree/main/python/emulator)
directory of the main repository.

## What it provides

| Component | Description |
|--|--|
| `SystemProfile` / `load_profile` | The hardware/OS characteristics (UUID, CPU count, screen size/rotation, memory, CPU frequency, kernel command line, DMI) used to drive the fakes. Makes the emulated system deterministic and independent of the host. |
| `install_fakes` / `uninstall_fakes` | OS/hardware fakes, installed **from the outside** so the `safecor` library is left untouched and every patch is reversible. |
| `MosquittoBroker` | A local Mosquitto broker managed for the test. |
| `FakeInputDevice` | Produces keyboard/mouse events in the XenBus wire format, for input injection without real devices. |
| `Emulator` | The orchestrator that brings up the broker, the mock core domains (`Dom0` + `sys-usb`) and the fakes. |
| `run_gui` / `ConsoleController` | The optional graphical **operator console** (`--gui`, PySide6 + QML) that drives a topology-shaped emulator from a window. See [Operator console](#operator-console-graphical). |

### The fakes

The fakes patch the module-level OS touch-points of `safecor._system`:

| Touch-point | Emulated |
|--|--|
| `psutil` | CPU frequency, CPU usage, virtual memory, boot time, battery |
| `LibvirtHelper` | CPU count and the domain list (`Dom0`, `sys-usb`) |
| `subprocess.run` | the `xenstore-read` screen size/rotation queries |
| `open` | sysfs reads (`product_uuid`, `fb0`) and `/proc/cmdline`, `/proc/mounts` |

## Installation

The emulator depends on the `safecor` library, which is a **local package**
(`python/lib`, not published to PyPI). From the root of the main repository,
install it first:

```
pip install python/lib
```

Then install the emulator (Python 3.9+):

```
pip install python/emulator
```

The graphical operator console (`--gui`) additionally needs the optional `gui`
extra (PySide6):

```
pip install "python/emulator[gui]"
```

To run the emulator's own test suite, or to use it as a pytest plugin, install
the `test` extra:

```
pip install "python/emulator[test]"
```

## Run it standalone

The `safecor-emulator` command starts the emulated core and keeps it running so
that a Safecor-based product can be launched in **another terminal** against it:

```
safecor-emulator --disk usb0=/path/to/files
```

In another terminal, start your product (for example the demo app). Press
`Ctrl+C` in the emulator terminal to stop it.

| Option | Description |
|--|--|
| `--profile PATH` | Path to a system profile JSON file (see `system_profile.default.json`). |
| `--disk NAME=PATH` | Source disk to expose (repeatable). `NAME` is the disk id, `PATH` its root directory. |
| `--storage PATH` | Directory that emulates the repository. |
| `--destination PATH` | Directory that emulates the target disk. |
| `--port N` | Broker TCP port (default `1883`, the port hard-coded by the `safecor` client in TCP mode). |
| `--host NAME` | Broker host (default `localhost`). |
| `--no-reuse` | Start a dedicated broker instead of reusing one already listening on the port. |
| `--gui` | Start the graphical operator console instead of the headless core. Requires `--topology` and the optional `gui` extra (PySide6). |
| `--topology PATH` | Path to a product `topology.json`; shapes the emulated environment (product, screen, languages, business domains, hardware configurations). Required with `--gui`. |

## Operator console (graphical)

Besides the headless core, `safecor-emulator` ships a **graphical operator
console** (PySide6 + QML) that drives a *topology-shaped* emulator from a
window. It is the quickest way to exercise the emulated Safecor core and its
business domains by hand: attach disks, toggle energy, trigger the W2/W4/W5
workflow commands, and watch the live state and the MQTT / platform logs.

Install the optional `gui` extra (PySide6):

```
pip install "python/emulator[gui]"
```

### Launch it

```
safecor-emulator --gui --topology /path/to/topology.json
```

`--gui` requires `--topology` (a product `topology.json`), which shapes the
emulated environment (product name, languages, screen, USB, business domains
and hardware configurations). The broker options `--port`, `--host` and
`--no-reuse` are honoured as in headless mode. The headless-only options
(`--profile`, `--disk`, `--storage`, `--destination`) are **not** used in this
mode: the environment comes from the topology, and disks are attached from the
window.

### What the window shows

The window is a two-column layout with an **Interface** switch (EN/FR) in the
top-right corner that localizes the console itself.

**Left column**

- **Setup** — load a (new) topology file, pick a hardware configuration
  (`(standard)` plus any named configuration from the topology), and **Start** /
  **Stop** the emulator.
- **Control** (scrollable):
  - **Disks** — list the attached disks (and detach them), or attach one by
    *id* + *root path* (USB hot-plug).
  - **Energy** — a battery *level* slider, an *AC plugged* toggle, and
    **Power off** / **Power on** to simulate a power loss / restore.
  - **Product language** — set the emulated product's *default* language (this
    is the product's language, **not** the console's interface language).
  - **Workflow** — *Restart domain*, **Shutdown (W2)**, **GUI ready (W4)** and
    **Switch GUI (W5)**.
  - **Logging** — the platform log *level*, **Save log** to a disk, and record
    the *actions* journal / *MQTT events* stream to a file (empty path stops).
  - **Debug** — **Ping** a domain over the broker.

**Right column**

- **State** — a live read-out of the emulated environment: product, languages
  (and the default), screen (size / rotation / default focus), USB, business
  domains, energy, broker (port, owned/reused/stopped), connected peers and the
  restarted domains.
- **Journals** — a live **Actions** timeline (with **Clear**) plus two tabs:
  **MQTT events** and **Platform log**.

> **Two kinds of "language".** The **Interface** switch (top-right) changes the
> language of the console UI (EN/FR). The **Product language** group (Control
> panel) changes the *emulated product's* default language. They are
> independent.

## Use it in tests

### As a context manager

```python
from safecor_emulator import Emulator

with Emulator(source_disks={"fake-usb": "/path/to/files"}) as em:
    # run the product / Safecor calls here
    em.attach_disk("usb1", "/another/dir")  # USB hot-plug
    em.inject_key("a")                      # input injection
```

### As a pytest fixture

In the product's `conftest.py`, enable the plugin:

```python
pytest_plugins = ["safecor_emulator.pytest_plugin"]
```

It provides:
- `emulator` (session-scoped): a fully started `Emulator` (broker + mock Dom0 + mock sys-usb + fakes). A source disk named `disk0` is pre-created with a sample `hello.txt`.
- `emulator_source_disk` (session-scoped): the path of that `disk0`.

```python
def test_my_product_lists_disks(emulator):
    # run the product's MQTT logic against the emulated core
    ...
```

## How it works

The emulated Safecor core is made of three parts started together by the
`Emulator`:

1. **The broker** — a local Mosquitto broker. If one is already listening on the
   port it is reused, otherwise one is started and owned for the lifetime of the
   emulator.
2. **The fakes** — installed from the outside so the `safecor` library stays
   untouched; they are fully reversed on shutdown.
3. **The mock core domains** — `Dom0` and `sys-usb`, running in-process and
   connected to the broker over MQTT. They answer the core MQTT commands and
   operate on local directories instead of real hardware.

Several emulators can share the same broker: each instance uses a unique client
id suffix so the peers never clash.

## Limitations

- The **direct USB mount is not emulated**: the emulator does not emulate the SFTP
  vchan channel, the `safecor_direct_mount` component, or the `my_config` query.
  A product that uses `direct_mount` in its topology cannot be emulated
  end-to-end — its `DirectMountManager` will not reach the `READY` state and the
  `/media/usb` mount point will not appear. Test that feature on real hardware.
- The emulated core covers the `Dom0` and `sys-usb` command surface; the GUI
  (Xorg, virtual displays) and the hardware-specific parts (vCPU groups, PCI
  passthrough, energy sources) are faked or simplified.

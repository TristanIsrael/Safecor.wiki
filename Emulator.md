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

### The fakes

The fakes patch the module-level OS touch-points of `safecor._system`:

| Touch-point | Emulated |
|--|--|
| `psutil` | CPU frequency, CPU usage, virtual memory, boot time, battery |
| `LibvirtHelper` | CPU count and the domain list (`Dom0`, `sys-usb`) |
| `subprocess.run` | the `xenstore-read` screen size/rotation queries |
| `open` | sysfs reads (`product_uuid`, `fb0`) and `/proc/cmdline`, `/proc/mounts` |

## Installation

The emulator is a standard Python package (Python 3.9+). From the root of the
main repository:

```
pip install python/emulator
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

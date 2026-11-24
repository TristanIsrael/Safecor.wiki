This page logs the changes on Safecor

## Versions

| Binary | Version | Tag | Comment |
|--|--|--|--|
| Safecor core (safecor-core, safecor-lib, safecor-domu-base, safecor-sys-usb) | 2.0-r0 | | The v2 line: vchan messaging, direct USB mount, local brokers, squashfs packages. Based on Alpine Linux 3.24 |
| [Diag ISO image](https://www.alefbet.net/github/safecor/isos/safecor-diag.iso) | 1.0 | | Based on Alpine Linux 3.22 |

## Changelog

### 2.0

*The v2 line. See the [Migration v1 to v2](Migration-v1-v2) page for the full impact on the products.*

- **Messaging**: the serial transport is removed; every DomU runs a local Mosquitto broker bridged to the Dom0 over the `msg` PV channel (`setup-vchan` service); the Dom0 service is now `create-vchan-tunnels` with per-domain UNIX sockets.
- **Direct USB mount**: a Domain can mount the USB storage directly on `/media/usb` over a vchan SFTP channel (`direct_mount` in the topology, `safecor_direct_mount` component, `System.is_usb_mountpoint_ready()` / `System.on_usb_mountpoint_ready(callback)` API).
- **Storage**: the 9p shares are removed; the repository is not mounted in the DomUs (file API only) and the local Alpine repository is a read-only `packages.squashfs` block disk on `/mnt/packages`.
- **Topology**: new `direct_mount` and `repository.disabled` keys; the `system/topology/my_config` one-shot query.
- **Packages**: `safecor-lib`, `safecor-core`, `safecor-domu-base` and `safecor-sys-usb` are at 2.0-r0; `xe-guest-utilities` is no longer installed in the DomUs; new users `svc-vchan-tunnels` (Dom0) and `svc-sys-usb-sftp` (sys-usb); the DomU ISO is now `alpine-safecor-virt-x86_64.iso`.
- **Emulator**: the `safecor-emulator` package provides a hardware-free test infrastructure with a graphical operator console (see [Emulator](Emulator)).
- **Workflow**: the domain restart from Dom0 (`restart_domain`) is now active.

### 1.x

See the release history of the 1.x line (v1.2.0 was the last production release of the v1 line).

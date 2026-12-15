This page lists the architectural differences between Safecor v1 (the current production releases, the 1.x line) and Safecor v2 (the 2.0 line), and their impact on the products built on Safecor. It is intended for product developers who maintain a Safecor v1 product and want to know what changes when they move to v2.

For the complete description of the v2 architecture, see [Architecture](Architecture).

## Summary

| Area | Safecor v1 | Safecor v2 |
|---|---|---|
| Core packages version | 1.x-r* | **2.0-r0** (`safecor-lib`, `safecor-core`, `safecor-domu-base`, `safecor-sys-usb`) |
| Tested Alpine base | 3.20 | **3.24** |
| Messaging (DomU side) | A single virtual serial port (PV channel) per domain, one MQTT client per domain, forwarded to the Dom0 broker by the *Safecor MQTT tunnels* proxy | A **local Mosquitto broker per domain**: every application of the domain is a local MQTT client (UNIX socket), a single upstream bridge crosses the `msg` PV channel to the Dom0 broker — **multiple concurrent MQTT clients per domain** |
| Domain configuration | A config **CDROM** carrying an [*apkovl*](https://wiki.alpinelinux.org/wiki/Alpine_local_backup) file | A config **block disk** carrying the same *apkovl* file |
| Local Alpine repository | A [9p](https://wiki.qemu.org/9p) share mounted on `/mnt/packages` | A read-only **`packages.squashfs` block disk** mounted on `/mnt/packages` |
| Local storage (the repository) | An encrypted image shared (9p) to every DomU, mounted on `/mnt/storage` | **Not mounted in the DomUs**: files are exchanged through the MQTT file API and the direct USB mount |
| USB storage | File channels via `sys-usb` (catalog, read, write) | The file channels **and** an optional **direct SFTP mount** on `/media/usb` (`direct_mount`) |
| Inputs (keyboard, mouse, touch) | PV channels | PV channels (unchanged) |
| Display (GUI) | Xorg + virtual displays | Xorg + virtual displays (unchanged) |

## Messaging

### v1

In v1, a DomU reaches the Dom0 broker through a **virtual serial port** (PV channel, `/dev/hvc1`). The *Safecor MQTT tunnels* proxy running in Dom0 forwards the serial traffic to the Mosquitto broker, filtering it on the way. A domain owns a single serial connection, so **a domain runs a single MQTT client**: the Safecor application and the product application cannot both run their own client, and additional clients cannot be added.

### v2

In v2, every DomU runs **its own local Mosquitto broker** (started by the `setup-vchan` service at boot):

- Every application of the domain — the Safecor application and the product applications — is a **local MQTT client** that connects to the broker through a UNIX socket (`/var/run/safecor/mqtt.sock`). The broker multiplexes every local client, so **multiple concurrent MQTT clients per domain now work**.
- A **single upstream bridge** carries the domain's traffic to the Dom0 broker over the `msg` PV channel (mosquitto bridge → socat → `vchan-socket-proxy` → Dom0). Exactly one upstream connection exists per domain, with the client ID `safecor-<domain>-bridge`.
- On the Dom0 side, the `create-mqtt-tunnels` service is replaced by **`create-vchan-tunnels`**, and the Dom0 broker now listens on a **UNIX socket named after each domain** (`/tmp/mqtt-<domain>.sock`) in addition to its own socket (`/tmp/mqtt-dom0.sock`).

The local broker is unauthenticated in this development line (broker authentication is planned, see the hardening work).

**Impact on the products:** none for the code. The `Api` usage is identical in a DomU (the same topics, the same `domain_identifier`), and the transport change (serial port → UNIX socket) is internal to the Safecor library. The practical changes are that multiple MQTT clients can now run in the same domain, and that one extra client ID appears on the wire per domain (`safecor-<domain>-bridge`, the upstream bridge). The `MqttClient` now re-subscribes its tracked topics after an automatic reconnection (v1 lost them).

## Configuration and packages at boot

### v1

- The domain receives a **config CDROM** containing an *apkovl* file (host name, packages to install, ...).
- The local Alpine repository is a **9p share** mounted read-only on `/mnt/packages`.

### v2

- The domain receives a **config block disk** (a virtual disk instead of a CDROM) carrying the same *apkovl* content.
- The local Alpine repository is packed on Dom0 into a **read-only `packages.squashfs` image** (rebuilt at every boot) and attached as a block disk, still mounted on `/mnt/packages`.

**Impact on the products:** none. The mount point `/mnt/packages` and the offline-repository behavior are unchanged.

## Storage and file exchange

### v1

The local storage is an encrypted image created at boot. It is mounted in Dom0 and **shared (9p) to every DomU on `/mnt/storage`** — the *repository*. Domains exchange files through it, and the product code reaches it through the file API with the `__repository__` source.

### v2

The storage is **no longer mounted in the DomUs**. Files are exchanged:

- through the **MQTT file API** (the same API: list, read, copy, delete, fingerprint), served by the Dom0 controller for the repository and by the `sys-usb` controller for the USB disks, and
- through the **direct USB mount** (below) when a domain declares it.

**Impact on the products:** if the product code reads or writes `/mnt/storage` directly in a DomU (bypassing the file API), that path no longer exists in v2 — the code must use the file API instead. Code that already uses the file API is unchanged.

## USB storage: the direct mount (new in v2)

### v1

USB storage is accessed through the **file channels of `sys-usb`** (file catalog, read a file, write a file) over the special data channel of the `sys-usb` domain.

### v2

The file channels remain available, **and** a new option is added: a domain can **mount the USB storage directly** on `/media/usb` over a dedicated SFTP channel (PV channel + sshfs, per-session sandbox on `sys-usb`), read-only or read-write:

```
"business": {
    "domains": [
        {
            "name": "myapp-gui",
            "app-package": "myapp-gui",
            "direct_mount": { "mode": "rw" }
        }
    ]
}
```

See [Topology](Topology) for the `direct_mount` section.

### The synchronization contract

The mount is **not** a boot-time dependency: the product must synchronize on it.

- `sys-usb` publishes a **`safecor_direct_mount` component** whose state goes `STARTING` → `READY` (or `OFF`). It is the single synchronization point: when it is `READY`, the SFTP channels are up and the authorized domains can mount. **React to this component state, do not poll.**
- Each authorized domain runs a **`DirectMountManager`** (the `direct-mount` openrc service, from `safecor-domu-base`) which waits for the component, queries the domain's mount mode and mounts `/media/usb`.
- The product application checks the readiness with the `System` API:
  - `System.is_usb_mountpoint_ready()` — `True` if `/media/usb` is currently mounted,
  - `System.on_usb_mountpoint_ready(callback)` — event-driven callback invoked when the mount point becomes ready.

See [Python API](Python-api#direct-usb-mount-v2) for the details.

**Impact on the products:** optional. A product that keeps using the file channels does not change anything. Adding `direct_mount` to a domain gives it direct filesystem access to the USB storage (ordinary POSIX calls on `/media/usb` instead of the file channels), and requires the product to handle the component state / the mount-point readiness as above.

## Python API changes

The existing `Api` methods and the MQTT topics are **unchanged**; v2 adds the symbols below and removes the serial-only ones.

**Added:**

| Symbol | Purpose |
|---|---|
| `MountMode` (enum `RO`/`RW`) | The direct mount modes. |
| `DirectMountManager` | The per-domain mount manager (`run`, `stop`, `is_mounted`, `get_mount_point`). |
| `System.is_usb_mountpoint_ready()` | Mount-point readiness check. |
| `System.on_usb_mountpoint_ready(callback)` | Event-driven readiness callback. |
| `System.get_current_domid()` / `System.get_domain_domid(name)` | Xen domid lookups. |
| `Topics.TOPOLOGY` / `Topics.MY_CONFIG` | The topology query topics (below). |
| `ResponseFactory.create_my_config(topology, domain_name)` | Builds the `my_config` response. |
| `Domain.direct_mount`, `Topology.repository_disabled` | The new [topology](Topology) fields. |

**Removed:**

| Symbol | Replaced by |
|---|---|
| `SerialMQTTClient`, `ConnectionType.SERIAL_PORT` | The local broker over UNIX socket (`MqttFactory.create_mqtt_client_domu`). |
| `ResponseFactory.create_response_repository_path` | Removed (the Dom0 handler builds the payload directly; `Api.request_repository_path()` still works). |
| The serial `Constants` (`/dev/hvc1`, `/dev/hvc2`, ...) | The vchan socket constants (`Constants.MQTT_VCHAN_SOCKET`, `Constants.INPUT_VCHAN_SOCKET`, `Constants.TTY_VCHAN_SOCKET`). |

**Changed:** the Dom0 broker socket moved from `/tmp/mqtt_msg_dom0.sock` to `/tmp/mqtt-dom0.sock` (`Constants.MQTT_MSG_BROKER_SOCKET`).

## Protocol changes

One new one-shot query is available: `system/topology/my_config/{request,response}` — a domain requests the topology configuration relevant to it (its `direct_mount` settings, screen parameters, languages, PCI blacklist; see [Protocol](Protocol#get-my-config)). It is used internally by the `DirectMountManager` to determine the mount mode.

No existing topic or payload changed.

## Packages

| Package | v1 | v2 |
|---|---|---|
| `safecor-lib` | 1.x | **2.0-r0** |
| `safecor-core` | 1.x | **2.0-r0** |
| `safecor-domu-base` | 1.x | **2.0-r0** — now carries the `setup-vchan` and `direct-mount` services; depends on `openrc shadow sshfs fuse3 xen mosquitto socat` |
| `safecor-sys-usb` | 1.x | **2.0-r0** — depends on `openssh-sftp-server bubblewrap setpriv`; creates the `svc-sys-usb-sftp` user |

Other changes:

- `xe-guest-utilities` is **no longer** a dependency of the DomU packages (it is not installed in the DomUs anymore).
- The Dom0 creates a new user `svc-vchan-tunnels` for the vchan tunnel servers.
- The DomU ISO image was renamed `safecor-safecor-virt-x86_64.iso` → **`alpine-safecor-virt-x86_64.iso`** (installed as `/var/lib/xen/images/alpine-virt.iso`).

**Impact on the products:** update the product packages' `depends` to the 2.0-r0 versions (the main package keeps its `safecor-core` dependency, the business packages keep `safecor-lib` + `safecor-domu-base`, the GUI packages keep `safecor-gui-base`), and remove `xe-guest-utilities` if it was declared.

## Breaking changes — what will not work in v2

1. **Serial MQTT transport** — any code using `SerialMQTTClient` or `ConnectionType.SERIAL_PORT`, or assuming a single MQTT client per domain on `/dev/hvc1`.
2. **9p file access** — any direct read/write on `/mnt/storage` in a DomU (the repository is not mounted in the DomUs anymore).
3. **`xe-guest-utilities`** — no longer available in the DomUs.
4. **`ResponseFactory.create_response_repository_path`** — removed from the library.
5. **The `1.4`-line features not ported** — the following features of the 1.4 line are **not in v2** yet; a product that relies on them must wait for their port:
   - the `safecor-debug-tools` package (debugging tools in the DomUs),
   - the hidden GRUB menu during the boot,
   - the recognition of NTFS disks without partition table,
   - the storage name collision handling (two storages with the same name),
   - the controller-stop component notification from `sys-usb`,
   - the mouse cursor hiding when no mouse is connected,
   - the red root console in the Domains when in debug mode,
   - the syslog in `sys-usb` and the redirection of all system logs to syslog,
   - the chassis type key in the system information (tablet detection),
   - the `storage_info` disk information,
   - the hardened `mkimg.sh` parameters,
   - the stateless rule applied to the whole system,
   - the encrypted storage in a file on the local disk,
   - the reduced privileges in the storage.

**Known open bugs carried over from v1** (same in v1 and v2): the language *list* request is dropped (#217), the `list_files` name filter is ignored (#218), `storage_info`/`monitoring` are documented but not implemented (#220), `Api.publish` double-encodes the payload (#230).

**Note:** `libvirt` is still present on the Dom0 in v2 (its removal is planned) — do not plan around its absence. The domain restart from Dom0 (`restart_domain`) is **active** in v2 (it was unavailable in v1).

## Upgrade checklist

- [ ] **Package versions**: bump the product's `depends` to `safecor-core`/`safecor-lib`/`safecor-domu-base`/`safecor-sys-usb` **2.0-r0** (and `safecor-gui-base` for the GUI); remove `xe-guest-utilities` if declared.
- [ ] **Transport**: remove any use of the serial transport (`SerialMQTTClient`, `ConnectionType.SERIAL_PORT`); DomU clients now use `MqttFactory.create_mqtt_client_domu` (the `Api` already does this — only direct `MqttClient` usages are affected).
- [ ] **File access**: replace any direct `/mnt/storage` read/write with the MQTT file API and/or the direct USB mount.
- [ ] **Topology**: regenerate the `topology.json` with the v2 loader (the key names are code-authoritative: `app-package`, `screen.enabled`, `temp_disk_size`); add `direct_mount` to the domains that want the USB storage; consider `repository.disabled`.
- [ ] **Direct mount (if used)**: react to the `safecor_direct_mount` component states (do not poll), and use `System.is_usb_mountpoint_ready()` / `System.on_usb_mountpoint_ready(callback)` for the mount-point readiness.
- [ ] **Feature check**: verify the product against the [not-ported 1.4 features](#breaking-changes--what-will-not-work-in-v2) before promising them.
- [ ] **Platform**: re-test on the **Alpine 3.24** base (the v2 tested base).
- [ ] **Hardware validation**: run the product on the target hardware (VT-x + VT-d/IOMMU required), and check the boot sequence and the component states.

## What does not change

- The **Python API** usage (`Api`, `ApiHelper`, ...) and the **MQTT topics** — the product application code that uses them is unchanged (the v2 additions are listed above).
- The **topology file** — same sections, two new optional keys (`direct_mount`, `repository.disabled`).
- The **packaging** — products still ship Alpine APKs installed from the local repository.
- The **design rules** (stateless system, protocol break) and the security architecture (the `sys-usb` domain, PCI passthrough, IOMMU).
- The **display** (Xorg, virtual displays, GUI domains, focus switch).
- The **swap and temporary disks** of the DomUs.

## See also

- [Architecture](Architecture)
- [Protocol](Protocol)
- [Topology](Topology)
- [Python API](Python-api)
- [Packages](Packages)

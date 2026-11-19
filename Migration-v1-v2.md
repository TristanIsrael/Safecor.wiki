This page lists the architectural differences between Safecor v1 (the current production releases) and Safecor v2 (the next major version), and their impact on the products built on Safecor. It is intended for product developers who maintain a Safecor v1 product and want to know what changes when they move to v2.

For the complete description of the v2 architecture, see [Architecture](Architecture).

## Summary

| Area | Safecor v1 | Safecor v2 |
|---|---|---|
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

The local broker is unauthenticated in this development line (broker authentication and a debug-only TCP listener on Dom0 are planned).

**Impact on the products:** none for the code. The `Api` usage is identical in a DomU (the same topics, the same `domain_identifier`), and the transport change (serial port → UNIX socket) is internal to the Safecor library. The practical changes are that multiple MQTT clients can now run in the same domain, and that one extra client ID appears on the wire per domain (`safecor-<domain>-bridge`, the upstream bridge).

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

- through the **MQTT file API** served by the Dom0 controller (the same API: list, read, copy, delete, fingerprint), and
- through the **direct USB mount** (below) when a domain declares it.

**Impact on the products:** if the product code reads or writes `/mnt/storage` directly in a DomU (bypassing the file API), that path no longer exists in v2 — the code must use the file API instead. Code that already uses the file API is unchanged.

## USB storage: the direct mount (new in v2)

### v1

USB storage is accessed through the **file channels of `sys-usb`** (file catalog, read a file, write a file) over the special data channel of the `sys-usb` domain.

### v2

The file channels remain available, **and** a new option is added: a domain can **mount the USB storage directly** on `/media/usb` over a dedicated SFTP channel (PV channel + sshfs), read-only or read-write:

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

**Impact on the products:** optional. A product that keeps using the file channels does not change anything. Adding `direct_mount` to a domain gives it direct filesystem access to the USB storage (ordinary POSIX calls on `/media/usb` instead of the file channels).

## What does not change

- The **Python API** (`Api`, `ApiHelper`, ...) and the **MQTT topics** — the product application code is unchanged.
- The **topology file** — same sections, one new optional key (`direct_mount`).
- The **packaging** — products still ship Alpine APKs installed from the local repository.
- The **design rules** (stateless system, protocol break) and the security architecture (the `sys-usb` domain, PCI passthrough, IOMMU).
- The **display** (Xorg, virtual displays, GUI domains, focus switch).
- The **swap and temporary disks** of the DomUs.

## See also

- [Architecture](Architecture)
- [Protocol](Protocol)
- [Topology](Topology)
- [Python API](Python-api)

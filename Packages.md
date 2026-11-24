This page describes the Alpine packages and ISO images composing Safecor official repository.

## Packages 

The official repository URL is: https://alefbet.net/github/safecor

An [edge repository](Edge) is also available for development packages: https://alefbet.net/github/safecor/edge

| Package name | Version | Description |
|--|--|--|
| py3-paho-mqtt2 | 2.1.0-r0 | Paho MQTT official library version 2.1.0 (*currently not available upstream*) |
| fuse-archive | 1.22-r0 | A FUSE handler that allows to mount the archive files handled by `sys-usb` |
| safecor-container-debian | 1.0-r1 | An LXC container with a minimal Debian **only for use in DomUs** |
| safecor-core | 2.0-r0 | The core of the Safecor system (the Dom0) |
| safecor-diag | 1.1-r0 | A diagnostic application made for checking hardware compatibility |
| safecor-domu-base | 2.0-r0 | A basic package for business Domains. It should be used to prepare the Domain integration in the system. Since 2.0 it carries the `setup-vchan` service (the domain's local MQTT broker and its upstream bridge) and the `direct-mount` service (the [direct USB mount](Migration-v1-v2#usb-storage-the-direct-mount-new-in-v2) manager) |
| safecor-gui-base | 1.4-r0 | A basic package for any GUI Domain in Safecor |
| safecor-hardening | 1.4-r0 | Hardening scripts and configurations for a secure system |
| safecor-lib | 2.0-r0 | The Safecor python library for Domains (imported as `safecor`, see [Python API](Python-api)) |
| safecor-splash | 1.4-r0 | A splash screen for Safecor apps |
| safecor-syslog | 1.4-r0 | A syslog facility for easier third-parties applications logging |
| safecor-sys-usb | 2.0-r0 | The sys-usb Domain package. Since 2.0 it carries the SFTP server of the [direct USB mount](Migration-v1-v2#usb-storage-the-direct-mount-new-in-v2) and creates the `svc-sys-usb-sftp` user |
| safecor-tests | 1.4-r0 | The functional and non-regression tests application for Safecor |
| safecor-tests-gui | 1.4-r0 | A GUI for the Safecor tests application |

### Removed in v2

| Package name | Comment |
|--|--|
| safecor-sys-gui | The `sys-gui` Domain was removed from the core (a product's GUI is a business Domain). The package is deprecated. |
| safecor-debug-tools | A 1.4-line feature that was not ported to v2 (see [Migration v1 to v2](Migration-v1-v2#breaking-changes--what-will-not-work-in-v2)). |

The following packages are deprecated (kept for reference only): `safecor-alpine-iso`, `safecor-alpine-virt`, `psec-grub`, `xtables-addons-safecor-virt`.

## ISO images

The official repository URL is: https://alefbet.net/github/safecor/iso

Edge ISO images are available at: https://alefbet.net/github/safecor/edge/iso

| File name | Description |
|--|--|
| safecor-diag-x86_64.iso | The diagnostic app that can be executed from a USB key. |
| safecor-tests-x86_64.iso | The functional and non-regression tests app that can be executed from a USB key. |
| alpine-safecor-virt-x86_64.iso | The official ISO image for the Domains running in Safecor. Contains only needed kernel modules and configuration. Installed in the Dom0 as `/var/lib/xen/images/alpine-virt.iso`. |

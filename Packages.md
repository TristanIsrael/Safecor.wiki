This page describes the Alpine packages and ISO images composing Safecor official repository.

## Packages 

The official repository URL is: https://alefbet.net/github/safecor

An [edge repository](Edge) is also available for development packages: https://alefbet.net/github/safecor/edge

| Package name | Description |
|--|--|
| py3-paho-mqtt2 | Paho MQTT official library version 2.1.0 (*currently not available upstream*) |
| safecor-alpine-iso | **[DEPRECATED]** An ISO image of Alpine standard embedded for Safecor Domains bootup | 
| safecor-alpine-virt | An Alpine-*virt* kernel compiled from *Alpine upstream source* with additional modules for sys-usb |
| safecor-container-debian | An LXC container with a minimal Debian **only for use in DomUs** |
| safecor-core | The core of the Safecor system |
| safecor-diag | A diagnostic application made for checking hardware compatibility |
| safecor-gui-base | A basic package for any GUI Domain in Safecor |
| safecor-hardening | Hardening scripts and configurations for a secure system |
| safecor-lib | The Safecor python library for Domains |
| safecor-splash | A splash screen for Safecor apps |
| safecor-sys-gui | The sys-gui Domain package |
| safecor-sys-usb | The sys-usb Domain package |
| safecor-syslog | A syslog facility for easier third-parties applications logging |
| safecor-tests | The functional and non-regression tests application for Safecor |
| safecor-tests-gui | A GUI for the Safecor tests application |
| safecor-domu-base | A basic package for business Domains. It should be used to prepare the Domain integration in the system |
| safecor-debug-tools | A meta-package with debugging tools for a Safecor based system |

## ISO images

The official repository URL is: https://alefbet.net/github/safecor/iso

Edge ISO images are available at: https://alefbet.net/github/safecor/edge/iso

| File name | Description |
|--|--|
| safecor-diag-x86_64.iso | The diagnostic app that can be executed from a USB key. |
| safecor-tests-x86_64.iso | The functional and non-regression tests app that can be executed from a USB key. |
| safecor-safecor-virt-x86_64.iso | The official ISO image for the Domains running in Safecor. Contains only needed kernel modules and configuration. |

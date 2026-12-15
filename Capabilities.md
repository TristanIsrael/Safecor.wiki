This page describes the capabilities of the Safecor core.

## List of capabilities

The Safecor core offers the following capabilities:

- [Messaging](#messaging) (since v1.0)
- [Logging](#logging) (since v1.0)
- [Sensors](#sensors) (since v1.0)
- [External storage](#external-storage) (since v1.0)
- [Direct USB mount](#direct-usb-mount) (since v2.0)
- [Integrity](#integrity) (since v1.0)
- [Monitoring](#monitoring) (since v1.0)

### Messaging

Messaging is the way to send and receive commands and notifications inside the system in a secure way. The functions of the core are called using the messagging system; It is recommended to use the [API](Python-api) to call core functions. Commands and information can be exchanged between the product business Domains using the messaging. The messaging uses a specific [protocol](Protocol)

### Logging

The product can use the embedded [logging](Logging) system to gather debugging or production information in a log file, which can then be stored on an external device.

### Sensors

The [sensors](Sensors) of the platform are monitored and their state is notified thru the [messaging](Protocol) and can be queried in the [API](Python-api).

### External storage

The external storage is monitored and can be used to read or write files. When an external drive is connected or disconnect, a notification is sent. The [API](Python-api) can be used to get the directory tree of a drive, read or write a file.

### Direct USB mount

Since v2.0, a Domain can mount the USB storage directly on `/media/usb` (instead of using the file channels) over a dedicated SFTP channel provided by `sys-usb`. The Domain declares the feature in the [topology](Topology) (`direct_mount`, read-only or read-write) and synchronizes on the `safecor_direct_mount` component: the [API](Python-api) provides `System.is_usb_mountpoint_ready()` and the event-driven `System.on_usb_mountpoint_ready(callback)`. See the [migration page](Migration-v1-v2#usb-storage-the-direct-mount-new-in-v2) for the details.

### Integrity

The system provides different ways of verifying the integrity of the system and the files. For example, when a file is read, its fingerprint is calculated and verified on each operation of reading, writing, moving, etc. 

### Monitoring

The components (or modules) can be monitored by querying their state or listening to their state change notification. The monitoring can be done thru the [API](Python-api).

### Resource attribution

*cf topology*
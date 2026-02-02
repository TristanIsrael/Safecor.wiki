This page describes the capabilities of the Safecor core.

## List of capabilities

The Safecor core offers the following capabilities:

- [Messaging](#messaging) (since v1.0)
- [Logging](#logging) (since v1.0)
- [Sensors](#sensors) (since v1.0)
- [External storage](#external-storage) (since v1.0)
- [Integrity](#integrity) (since v1.0)
- [Monitoring](#monitoring) (since v1.0)

### Messaging

Messaging is the way to send and receive commands and notifications inside the system in a secure way. The functions of the core are called using the messagging system; It is recommended to use the [API](../../build/html/api.html) to call core functions. Commands and information can be exchanged between the product business Domains using the messaging. The messaging uses a specific [protocol](protocol.md)

### Logging

The product can use the embedded [logging](logging.md) system to gather debugging or production information in a log file, which can then be stored on an external device.

### Sensors

The [sensors](sensors.md) of the platform are monitored and their state is notified thru the [messaging](protocol.md) and can be queried in the [API](../../build/html/api.html).

### External storage

The external storage is monitored and can be used to read or write files. When an external drive is connected or disconnect, a notification is sent. The [API](../../build/html/api.html) can be used to get the directory tree of a drive, read or write a file.

### Integrity

The system provides different ways of verifying the integrity of the system and the files. For example, when a file is read, its fingerprint is calculated and verified on each operation of reading, writing, moving, etc. 

### Monitoring

The components (or modules) can be monitored by querying their state or listening to their state change notification. The monitoring can be done thru the [API](../../build/html/api.html).

### Resource attribution

*cf topology*
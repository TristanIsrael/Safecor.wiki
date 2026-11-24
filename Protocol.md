This page explains the MQTT topics and their respective payloads.
 
The chapter are presented by function.
 
## Disks and file management
 
This chapter presents the functions related to disks and files.
 
### List connected disks
 
*Requests the list of external storage disks connected to this system.*
 
Request topic: `system/disks/list_disks/request`

Request payload : `{}`
 
Response topic: `system/disks/list_disks/response`

Response payload :
```
{
    "disks": [ "disk1", "disk2", ... ]
}
```
 
Response fields:
- `disks` (list): The list of disk names as strings.

NOTE: A disk may contain multiple partition. Each one will be considered as a disk.
 
--------

### List files of a disk
 
*Requests the list of files contained in a disk.*
 
Request topic: `system/disks/list_files/request`

Request payload :
```
{
    "disk": "disk1",
    "recursive": false,
    "from_dir": "",
    "name_filter": []
}
```
 
Request fields:
- `disk` (str): The name of the disk this request relates to.
- `recursive` (bool): if *true*, the listing will be done on every subdirectory in the tree, starting from *from_dir*. **Default is *false*.**.
- `from_dir` (str): if set, the files list will contain only the files of this directory, and subdirectories if *recursive* is set. **Default is ""**.
- `name_filter` (list): if set, the files will be filtered by their extension. Example: `".zip"`.
 
Response topic: `system/disks/list_files/response`

Response payload :
```
{
    "disk": "disk1"
    "files": [
        {
            "type": "file",
            "path": "/",
            "name": "my_file.txt",
            "size": "1234"
        },        
        ...
    ]
}
```
 
Response fields:
- `disk` (str): The disk the file belongs to.
- `files` (list): The list of files.
  - `type` (str): "file" or "folder".
  - `path` (str): The complete file path.
  - `name` (str): The file (or folder) name.
  - `size` (int): The size in bytes. *For a folder, this field is absent.*
 
--------

### Mount a virtual disk or an archive

*Try to mount a .iso, .vmdk, etc as a new disk. If the mount is successful, a disk state
notification will be sent*

Request topic: `system/disks/mount_file/request`

Request payload:
```
{
    "disk": "disk1",
    "filepath: "/my/folder/the_image.iso"
}
```

Request fields:
- `disk` (str): The disk the file belongs to.
- `filepath` (str): The complete path of the file to mount

NOTES: 
- The file will be mounted read-only, it is not possible to modify it.
- The file extensions accepted are: `.tar`, `.tar.gz`, `.tar.bz2`, `.tar.xz`, `tar.zst`, `tar.lz4`, `cpio.gz`, `.tgz`, `.xz`, `.gz`, `.bz2`, `.lzma`, `.lz`, `.lz4`, `.zst`, `.Z`, `.cpio`, `.a`, `.ar`, `.deb`, `.zip`, `.jar`, `.war`, `.ear`, `.apk`, `.7z`, `.xar`, `.pkg`, `.lha`, `.lzh`, `.cab`, `.rar`, `.mtree` 

--------

### Unmount a virtual disk

*Unmount a disk that has been previously mounted. If the unmount is successful, a disk state
notification will be sent*

Request topic: `system/disks/unmount/request`

Request payload:
```
{
    "disk": "my_disk.iso"
}
```

Request fields:
- `disk` (str): The disk name.

--------

### Read a file in the repository
 
*Read a file from an external storage to the local repository of the system*.
 
Request topic: `system/disks/read_file/request`
 
Request payload:
```
{
    "disk": "disk1",
    "filepath": "/my/folder/my_file.txt"
}
```
 
Request fields:
- `disk` (str): The disk the file belongs to.
- `filepath` (str): The complete path of the file.
 
Response topic: *See New file notification*
 
--------

### Copy a file to a storage

Request topic: `system/disks/copy_file/request`

Request payload:
```
{
    "disk": "source_disk",
    "filepath": "/my/file.txt",
    "destination": "destination_disk"
}
```

Request fields:
- `disk` (str): The disk the file belongs to.
- `filepath` (str): The complete path of the file.
- `destination` (str): The name of the destination disk.

Response topic: `system/disks/copy_file/response`

Response payload:
```
{
    "filepath": "/my/file.txt", 
    "status": "ok", 
    "fingerprint": "12345678901234567890"
}
```

Response fields:
- `filepath` (str): The complete path of the copied file.
- `status` (str): The status of the copy ("ok" or "error")
- `fingerprint` (str): The fingerprint of the file on the destination disk.

--------

### Delete a file
 
*Delete a file from a disk, including the repository*
 
Request topic: `system/disks/delete_file/request`
 
Request payload:
```
{
    "disk": "disk1",
    "filepath": "/my/folder/my_file.txt"
}
```
 
Request fields:
- `disk` (str) : The disk the file belongs to.
- `filepath` (str) : The complete path of the file.

When the file is deleted, the notification *deleted_file* will be sent.

--------

### Calculate a file fingerprint
  
*Calculates the unique fingerprint of a file. The current algorithm is MD5.*
  
Request topic: `system/disks/file_fingerprint/request`

Request payload:
```
{
    "disk": "disk1",
    "filepath": "/my/folder/my_file.txt"
}
```
  
Request fields:
- `disk` (str) : The disk the file belongs to.
- `filepath` (str) : The complete path of the file.
  
Response topic: `system/disks/file_fingerprint/response`
  
Response payload:
```
{
    "disk": "disk1",
    "filepath": "/my/folder/my_file.txt",
    "fingerprint": "12cfd565ff54caa12"
}  
```
  
Response fields:
- `disk` (str) : The disk the file belongs to.
- `filepath` (str) : The complete path of the file.
- `fingerprint` (str) : The fingerprint of the file as an MD5 hash.
 
--------

### Create a new file
 
*Create a new file on a disk, including the repository*.
 
Request topic: `system/disks/create_file/request`

Request payload:
```
{
    "disk": "disk1",
    "filepath": "/my/folder/my_file.txt,
    "data": "KJsh76S8912Hgsgfd54222Rtfg=="
    "compressed": true
}
```

Request fields:
- `disk` (str): The disk the file belongs to.
- `filepath` (str): The complete path of the file.
- `data` (str): The data to be written in the file.
- `compressed` (bool): In case of binary data, they can be compressed using the *GNU zip* algorithm and this field must be *true*. If data are not compressed, this field must be *false*. **Default is false**.
 
Response payload: *See New file notification*.

### Request information about a disk

*Request the total, available and used space on a storage*

Request topic: `system/disks/storage_info/request`

Request payload:
```
{
    "disk": "__repository__"    
}
```

Request fields:
- `disk` (str): The disk for which the information are requested

Response topic: `system/disks/storage_info/response`

Response payload:
```
{
    "disk": "__repository__",
    "free": 1234,
    "total": 9999,
    "used": 8765
}
```

Response fields:
- `disk` (str): The disk for which the information are provided
- `free` (int): The number of bytes free on the storage
- `total` (int): The number of total bytes of the storage
- `used` (int): The number of bytes used on the storage

## Workflow
 
This chapter presents the functions related to the state of the system.
 
### Shutdown the system
 
*Ask the system to shut down*.
 
Request topic: `system/workflow/shutdown/request`

Request payload: `{}`
 
Response topic: `system/workflow/shutdown/response`

Response payload:
```
{
    "state": "accepted",
    "reason: ""
}
```
Response fields:
- `state` (str): *accepted* if the system accepted the shutdown or *refused* if the system rejected the shutdown.
- `reason` (str): If the system refused to shut down, this field contains the reason.

--------

### Restart a Domain
 
*Ask the restart of a Domain*.
 
Request topic: `system/workflow/restart_domain/request`

Request payload:
```
{
    "domain_name": "my_domain,
    "forced": False
}
```

Request fields:
- `domain_name` (str): The name of the Domain to restart. It must match an existing Domain like `sys-usb`, `sys-gui`, or a Domain defined in the `topology.json` file.
- `forced` (bool): If true, the restart of the Domain will be forced in the Dom0, otherwise the Domain will restart itself.

Response topic: `system/workflow/restart_domain/response`

Response payload:
```
{
    "state": "accepted",
    "reason: ""
}
```

Response fields:
- `domain_name` (str): The domain name which was queried to restart.
- `state` (str): *accepted* if the system accepted the shutdown or *refused* if the system rejected the shutdown.
- `reason` (str): If the system refused to shut down, this field contains the reason.
 
## Logging
 
This chapter presents logging functions.
 
### Add a debug log
 
Topic: `system/events/debug`

Payload:
```
    "component": "my component",
    "module": "my module",
    "datetime": "2025-04-02 03:04:05",
    "description": "The problem..."
```

Fields:
- `component` (str): The system component's name.
- `module` (str): The work module name.
- `datetime` (str): The date and time when the event occured.
- `description` (str): A literal description of the event.
 
--------

### Add an information log
 
Topic: `system/events/info`
 
*See Add a debug log*.
 
--------

### Add a warning log
 
Topic: `system/events/warning`
 
*See Add a debug log*.
 
--------

### Add an error log
 
Topic: `system/events/error`
 
*See Add a debug log*.

--------

### Add a critical log
 
Topic: `system/events/critical`
 
*See Add a debug log*.

--------

### Set the log level
 
*Define the log level under which the events will be ignored*.
 
Topic: `system/events/set_loglevel`

Payload:
```
{
    "level": "info"
}
```

Fields:
- `level` (str): The level of log under which events are not recorded (see python logging).

--------

### Save the log into a file
 
*Save all logs into a file*.
 
Topic : `system/events/save_log`

Payload:
```
{
    "disk": "disk1",
    "filename": "logfile.txt"
}
```

Fields:
- `disk` (str): The disk on which the log file must be created.
-  `filename` (str): The complete file path of the log file.

## Monitoring

This chapiter presents the functions related to the monitoring of the system or the Domains.

### Start and stop the monitoring

*Starts the monitoring on one or more Domains*.
 
Request topic : `system/monitoring/request`

Request payload: 
```
{
    "operation": "<start | stop>",
    "target": "all",
    "delay": 60
}
```

Response fields:
- `operation` (str): `start` or `stop` the monitoring on the target(s).
- `target` (str): `all` to monitor all the Domains including Dom0, or a list of Domain names separated with a comma.
- `delay` (int): The delay between two notifications in seconds.

Response topic: `system/monitoring/response`

Response payload:
```
{
    "domain": "<domain name>",
    "operation": "<start | stop>",    
    "accepted": "<true | false>"
}
```

Response fields:
- `domain` (str): the name of the Domain that acknowledges the request.
- `operation` (str): `start` or `stop` indicates the operation requested on the Domain.
- `accepted` (bool): `true` if the operation has been accepted by the Domain.

## Miscellaneous
 
This chapter presents miscellaneous functions of the system.
 
### Discover the components of the system
 
*Queries all components of the system*.
 
Request topic : `system/discover/components/request`

Request payload: `{}`

Response topic: `system/discover/components/response`

Response payload:
```
{
    "components": [
        {
            "id": "<unique id>", 
            "domain_name": "<domain hosting the component>", 
            "label": "<free label>", 
            "type": "<type of component>", 
            "state": "<component state>", 
            "version": "<version of the component>", 
            "description": "<long description>"
        }
    ]
}
```

Response fields:
- `id` (str): A unique ID for the component.
- `domain_name` (str): The Domain on which the component is running.
- `label` (str): A label describing the component.
- `type` (str): The type (category) of the component. 
- `state` (int): The state of the component. See :class:`EtatComposant`.
- `version` (str): The version of the component.
- `description` (str): A long description of the component, for example the aggregated information of the embedded softwares.

The core components published by the platform (in addition to the product's own components):

| Component | Domain | States | Description |
|--|--|--|--|
| `safecor_direct_mount` | `sys-usb` | `STARTING`, `READY`, `OFF` | The direct USB mount (v2). `READY` means the SFTP channels are up and the authorized domains can mount `/media/usb`. Products using the [direct mount](Migration-v1-v2#usb-storage-the-direct-mount-new-in-v2) must react to this state instead of polling. |

--------

### Get the energy state
 
*Queries the current energy information including battery level if any.*

Topic : `system/energy/state`

Request topic : `system/energy/state/request`

Request payload: `{}`

Response topic: `system/energy/state/response`

Response payload:
```
{
    "battery_level": 100.0,
    "plugged": 1
}
```

Response fields:
- `battery_level` (float): The battery level from 0.0 (empty) to 100.0 (full).
- `plugged` (int): 1 if the system is powered by an external source of energy.
 
--------

### Get information on the system

*Queries information on the hosting system*.

Topic : `system/info`

Request topic : `system/info/request`

Request payload: `{}`

Response topic: `system/info/response`

Response payload:
```
{
    "core": {
        "version": "1.1", 
        "debug_on": false
    }, 
    "system": {
        "os": {
            "name": "Linux", 
            "release": "6.12.20-0-lts", 
            "version": "#1-Alpine SMP PREEMPT_DYNAMIC 2025-03-24 08:09:11"
        }, 
        "machine": {
            "arch": "x86_64", 
            "processor": "", 
            "platform": "Linux-6.12.20-0-lts-x86_64-with", 
            "cpu": {
                "count": 12, 
                "freq_current": 1689.5960000000002, 
                "freq_min": 0.0, 
                "freq_max": 0.0, 
                "percent": 0.0
            }, 
            "memory": {
                "total": 405987328, 
                "available": 96657408, 
                "percent": 76.2, 
                "used": 256733184, 
                "free": 12472320
            }, 
            "load": {
                "1": 0.5244140625, 
                "5": 0.21875, 
                "15": 0.08154296875
            }
        }, 
        "boot_time": 1748036696.0, 
        "uuid": "11ec0800-4fb9-11ef-bd38-ad993f2e7700"
        "storage": {
            "total": 12345678,
            "used": 0,
            "free": 12345678,
            "files_count": 0
        }
    }
}
```

Response fields:
- `core` (dict): Gives information on the Safecor core.
- `system` (dict): Gives information on the operating system and the machine hardware.
 
--------

### Clear sys-usb commands queue

*Queries sys-usb to clear its commands queues*.

Topic : `system/sys-usb/clear-queues`

Request topic : `system/sys-usb/clear-queues/request`

Request payload: `{}`

Response topic: `system/sys-usb/clear-queues/response`

Response payload:
```
{
    "success": True|False,
    "reason: "Description"
}
```

Response fields:
- `success` (bool): True if the queue has been cleared.
- `reason` (str): If not success, this field contains the reason of the failure.

---------

## Settings

This chapter presents the functions related to the settings management.

### Get the languages list

*Queries the languages list defined in the [topology](Topology)*.

Topic : `system/settings/languages`

Request topic : `system/settings/languages/request`

Request payload: `{}`

Response topic: `system/settings/languages/response`

Response payload:
```
{
    "languages": [ "en", "fr" ]
}
```

Response fields:
- `languages` (list): The list of languages in ISO2 format

---------

### Get the default language

*Queries the default language defined in the [topology](Topology)*.

Topic : `system/settings/languages/default`

Request topic : `system/settings/languages/default/request`

Request payload: `{}`

Response topic: `system/settings/languages/default/response`

Response payload:
```
{
    "language": "en"
}
```

Response fields:
- `language` (str): The ISO2 code of the default language

---------

### Get the current language

*Queries the current language of the system*.

Topic : `system/settings/languages/current`

Request topic : `system/settings/languages/current/request`

Request payload: `{}`

Response topic: `system/settings/languages/current/response`

Response payload:
```
{
    "language": "en"
}
```

Response fields:
- `language` (str): The ISO2 code of the current language

---------

### Set the current language

*Defines the current language of the system*.

Topic : `system/settings/languages/set`

Request topic : `system/settings/languages/set/request`

Request payload: 
```
{
    "language": "en"
}
```

Request fields:
- `language` (str): The ISO2 code of the current language to set

Response topic: `system/settings/languages/set/response`

Response payload:
```
{
    "language": "en"
}
```

Response fields:
- `language` (str): The ISO2 code of the current language effectively set

---------

## Graphical User Interface
 
This chapter presents the functions related to graphical interface management.
 
### Switch to another graphical interface
 
*Change the currently visible Domain*.
 
Request topic : `system/gui/switch/request`

Request payload: `{ "domain_name": "<domain name>" }`

Response topic: `system/gui/switch/response`

Response payload:
```
{
    "state": "accepted",
    "reason": ""
}
```

Response fields:
- `state` (str): `accepted` if the switch has been accepted, else `refused`.
- `domain_name` (str): The reason why the switch has been refused.

---------

## Notifications
 
This chapter presents the notifications sent by different components.
 
### A new file is available
 
*This notification is sent when a file has been copied or created on a disk, including the repository*.
 
Topic: `system/disks/new_file`

Payload:
```
{
    "disk": "disk1",
    "filepath", "/a/folder/my_file.txt",
    "source_footprint": "acd653c5a8b988cbdbabd65",
    "dest_footprint": "acd653c5a8b988cbdbabd65"
}
```

Fields:
- `disk` (str): The disk on which the file hase been created.
- `filepath` (str): The complete path of the file.
- `source_footprint` (str): The fingerprint of the original source file.
- `dest_footprint` (str): The fingerprint of the file after the copy. *It must match the source_footprint value*.
 
--------

### The state of disk changed
 
*A disk has been connected or disconnected from the system.
 
Topic : `system/disks/state`

Payload:
```
{
    "disk": "disk1",
    "state": "connected"
}
```

Fields:
- `disk` (str): The name of the disk which state has changed.
- `state`  (str): The new state of the disk.

The disks states are:
- `connected`: The disk is currently connected
- `disconnected`: The disk is currently disconnected
- `mounted`: An archive file is currently mounted
- `unmounted`: The archive file has been unmounted
 
--------

### The GUI is ready
 
*When the GUI is ready, the splash screen must be removed.*
 
Topic: `system/workflow/gui_ready`
 
Payload: `{}`

---------

### A file has been deleted

*A file has been deleted after a call to `delete_file`*

Topic: `system/disks/deleted_file`

Payload: 
```
{
    "disk": "disk1",
    "filepath": "/my/file.ext"
}
```

---------

### A setting has been changed

*A setting has been changed*

Topic: `system/settings/changed`

Payload: 
```
{
    "key": "<the setting name>",
    "value": "<the setting value>"
}
```

---------

## Debugging

This chapiter gives details about the debugging facilities.

### Ping a Domain

*Pings a Domain like ICMP does.*

Topic : `system/debugging/ping`

Request topic : `system/debugging/ping/<domain name>/request`

Request payload: `{}`

Request payload:
```
{
    "id": 1,
    "source": "my-domain",
    "data": "ad6452fbc4a56",
    "sent_at": 1234567891239.123
}
```

Request fields:
- `id` (int): The unique and increasing ID of the request
- `source` (str): The domain of the querying domain. The queried domain will respond to this domain.
- `data` (str): Random data sent for debugging.
- `sent_at` (float): Timestamp in milliseconds when the request was sent.

Response topic: `system/debugging/ping/<domain name>/response`

Response payload:
```
{
    "id": 1,
    "source": "my-domain",
    "data": "ad6452fbc4a56",
    "sent_at": 1234567891239.123
}
```

Response fields:
- `id` (int): The unique and increasing ID of the request
- `source` (str): The domain of the querying domain. The queried domain will respond to this domain.
- `data` (str): Random data sent for debugging.
- `sent_at` (float): Timestamp in milliseconds when the request was sent.

## Topology

This chapter describes the topology query functions.

### Get my config

*Requests the topology configuration relevant to the calling Domain. The response includes the domain's `direct_mount` settings, screen parameters, languages, and PCI blacklist. It is a one-shot query: the requester sends the request and subscribes to the response topic.*

Request topic: `system/topology/my_config/request`

Request payload: `{}` or `{ "domain_name": "<domain name>" }`

Request fields:
- `domain_name` (str, optional): If set, the response is filtered to the given domain only (the `domains` list contains only that domain's entry). The `direct_mount_domains` list is **never** filtered: it always contains every domain that has `direct_mount` enabled.

Response topic: `system/topology/my_config/response`

Response payload:
```
{
    "product_name": "Saphir",
    "use_usb": true,
    "repository_disabled": false,
    "domains": [
        {
            "name": "sys-usb",
            "domain_type": 1,
            "direct_mount": null
        },
        {
            "name": "myapp-gui",
            "domain_type": 2,
            "direct_mount": { "mode": "rw" }
        }
    ],
    "direct_mount_domains": [ "myapp-gui" ],
    "screen": {
        "width": 1920,
        "height": 1080,
        "rotation": 0,
        "enabled": true,
        "default_focus": "myapp-gui"
    },
    "languages": [ "en", "fr" ],
    "default_language": "en",
    "pci_blacklist": [ "00:1f.2" ]
}
```

Response fields:
- `product_name` (str): The product name from the topology.
- `use_usb` (bool): Whether the USB subsystem is enabled.
- `repository_disabled` (bool): Whether the local storage (the repository) is disabled.
- `domains` (list): The list of domains (all of them, or only the requested one if the request was filtered).
  - `name` (str): The domain name.
  - `domain_type` (int): 1 = core, 2 = business.
  - `direct_mount` (object or null): The direct mount configuration, or null if not enabled.
    - `mode` (str): `"ro"` for read-only, `"rw"` for read-write.
- `direct_mount_domains` (list): The names of **all** the domains that have `direct_mount` enabled (never filtered, used by `sys-usb` to open its SFTP channels).
- `screen` (object): Screen configuration.
  - `width` (int): Screen width in pixels.
  - `height` (int): Screen height in pixels.
  - `rotation` (int): Screen rotation (0, 90, 180, 270).
  - `enabled` (bool): Whether the screen is enabled.
  - `default_focus` (str): The domain name that has the default focus.
- `languages` (list): The list of supported languages.
- `default_language` (str): The default language.
- `pci_blacklist` (list): List of blacklisted PCI bus IDs.

## Notes
 
This chapter gives additional information.
 
### Repository
 
The repository can be referenced as `__repository__`.
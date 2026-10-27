This page is dedicated to the developers of Safecor.

## Requirements

Safecor is developed with a few technologies:
- The API, controllers and services are developped in [Python 3](https://python.org/).
- The system base is [Alpine Linux](https://alpinelinux.org/). 
- Some scripts are developped in `shell` language.
- Tests apps are developped with [Qt](https://qt.io/) and particularly [PySide (Qt for Python)](https://wiki.qt.io/Qt_for_Python/)

## Setup the developer's environment

A developer's environement can be setup on Windows, GNU/Linux or MacOS. It uses tools that operate on all these operational systems.

You can develop directly on an `Alpine Linux` environment. In this case you can skip the `Docker` section.

### Source code management

The source code is maintained on [Github](https://github.com/). At least a `git` command line should be installed on your environement. Otherwise, graphical tools like `Github Desktop` can be used.

#### Synchronize offline repository

The best way to work with an offline repository and sync it with the main repository is to use git commands:

```
# Initialize the offline repository
$ git init --bare /external/storage/safecor.git

# Synchronize the offline repository (official -> offline)
$ cd safecor_dir
$ git push /external/storage/safecor.git main

# Synchronize the official repository (offline -> official)
$ cd safecor_dir
$ git pull /external/storage/safecor.git main
```

### Coding tools

The source code is provided with a default configuration for [Visual Studio Code](https://code.visualstudio.com/). The usage of VSCode is not mandatory, any code editor can be used to edit shell scripts and python code.

Test unittests are coded in Python using the module `unittests` and can be executed from the command line.

### Qt environment

In order to code on the tests and diag apps, the [Qt](https://download.qt.io/) environment is necessary.

### Build environment on Docker

The build environment is necessary to calculate the checksums of the Alpine packages and build the packages for local tests.

A build environment requires an `Alpine Linux` setup. This can be done in a virtual machine or a Docker. This section documents the Docker environment as the scripts and images are provided for Docker and this can be done on Windows, GNU/Linux and MacOS.

First of all you need to install Docker, preferably with [Docker desktop](https://www.docker.com/products/docker-desktop/).

The only image required is an official Alpine Linux image `alpine-latest`. It will downloaded automatically by the setup script.

Once Docker is setup on your system, you have to run the script `setup/docker/create-dev-image.sh`. You may have to adapt the `DOCKER_PATH` variable in the script to match your environment.

At the end of the script execution, you will have a new image named `safecor-dev`. This is the image that will be used for all the tasks, it is prepared with all the necessary tools.

### Versionning

A package version has 3 digits: `Release.Major.Minor`. For example: `1.2.0`.

The packages versioning must follow these rules:

| Digit | Trigger |
|--|--|
| Release | This digit is incremented when the package embeds a new release, with major changes on the architecture of the product it embed. |
| Major | This digit is incremented each time the content of the package is modified. If the digit `Release` is incremented, `Major` is reset to `0`. |
| Minor | This digit is increment each time and only when the package configuration files are modified (`APKBUILD`, installation scripts, ...) |

## Miscellaneous

Different aspects of the development and integration of Safecor.

### Splash screen

In Alpine Linux, a splash screen is automatically shown when a file named `fbsplash[0-9].ppm` is present on the root of a device mounted in `/media`, which includes the initramfs. An additional `fbsplash[0-9].cff` can be provided to configure the image aspect (see [fbsplash busybox](https://github.com/brgl/busybox/blob/master/miscutils/fbsplash.c)).

## Notes

This sections contains different notes for the developers...

### 9p file transfert performance

Measured between a USB HDD on `sys-usb` and the storage on `Dom0`:

| command | mount msize | tool options | file size | Duration | Rate | Result |
|--|--|--|--|--|--|--|
| cp (coreutils) | 65 535 | - | 2 277 091 816 | 21,2s | 107 MB/s | Success |
| cp (coreutils) | **131 072** | - | 2 277 091 816 | 18,35s | **124 MB/s** | Success |
| cp (coreutils) | 262 144 | - | 2 277 091 816 | 18,5s | 123 MB/s | Success -> Failure? |
| cp (coreutils) | 524 288 | - | 2 277 091 816 | - | - | Failure |
||||||||
| cp (Busybox) | 65 535 | - | 2 277 091 816 | 18,71s | 121 MB/s | Success |
| cp (Busybox) | 131 072 | - | 2 277 091 816 | 18,45s | 123 MB/s | Success |
| cp (Busybox) | 262 144 | - | 2 277 091 816 | 18,53s | 123 MB/s | Success |
| cp (Busybox) | 524 288 | - | 2 277 091 816 | 18,4s | 124 MB/s | Success |
| cp (Busybox) | 32 768 | - | 2 277 091 816 | 36,2s | 63 MB/s | Success |
||||||||
| dd (coreutils) | 65 535 | bs=512 | 2 277 091 816 | *minutes* | - | Success |
| dd (coreutils) | 65 535 | bs=1M | 2 277 091 816 | 18,05s | 126 MB/s | Success |
| dd (coreutils) | 65 535 | bs=4M | 2 277 091 816 | 19,02s | 120 MB/s | Success |
| dd (coreutils) | 131 072 | bs=512 | 2 277 091 816 | *minutes* | - | Failure |
| dd (coreutils) | 131 072 | bs=1M | 2 277 091 816 | 18,02s | 126 MB/s | Success |
| dd (coreutils) | 131 072 | bs=4M | 2 277 091 816 | 18,32s | 124 MB/s | Success |
| dd (coreutils) | 262 144 | bs=4M | 2 277 091 816 | - | - | Failure |
| dd (coreutils) | 262 144 | bs=1M | 2 277 091 816 | - | - | Failure |
| dd (coreutils) | 262 144 | bs=512 | 2 277 091 816 | *minutes* | - | Failure |
||||||||
| rsync | 131 072 | - | 2 277 091 816 | - | - | Failure |
| rsync | 131 072 | - | 2 277 091 816 | - | - | Failure |
| rsync | *default* | - | 2 277 091 816 | - | - | Failure |
| rsync | 262 144 | - | 2 277 091 816 | - | - | Failure |
||||||||
| python routine | 131 072 | chunk size = 131 072 | - | - | Failure |
| python routine | 131 072 | chunk size = 65 536 | 23,5s | 97 MB/s | Success |
| python routine | 131 072 | chunk size = 32 768 | - | - | Failure |
| python routine | 32 768 | chunk size = 32 768 | 45,6s | 50 MB/s | Failure |

*Measured on a Durabook R8 Core i7*

Kernel optimizations:
- free page cache: `# echo 3 > /proc/sys/vm/drop_caches`
- reduce cache pressure: `# sysctl vm.vfs_cache_pressure=200`
- increase compaction proactiveness: `# sysctl vm.compaction_proactiveness=80`
- reserve minimum available RAM: `# sysctl vm.min_free_kbytes=131072`

**Best configuration for `sys-usb`**:
- `msize = 131 072`
- `vm.vfs_cache_pressure=200`
- `vm.compaction_proactiveness=100`
- `vm.min_free_kbytes=102400`

### Domain disk usage optimization

Resources usage after boot on Domain with only vanilla ISO:
- RAM used: 86 MB
- Disk used: 11.4 MB

After safecor-lib install:
- RAM used: 70.8 MB
- Disk used: 58.2 MB
- /usr/: 54 MB (+4 MB with ncdu for analysis)
  - lib/python/: 33.6 MB

After safecor-gui-base install:
- RAM used: 87 MB
- Disk used: 373.7 MB
  - /usr/: 361.3 MB
    - lib/: 338.8 MB
      *- libLLVM.so.19.1: 153.6 MB -> MESA*
      *- gallium-pipe/: 83 MB -> MESA*
      *- libgallium-24.2.8.so: 37 MB -> MESA*
      - python3.12/: 33.6 MB

After safecor-gui-base without MESA DRI:
- RAM used: 68 MB
- Disk used: 330 MB
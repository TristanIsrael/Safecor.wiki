This page describes how to boot from an ISO image

*This guide is based on [this page](https://wiki.alpinelinux.org/wiki/How_to_make_a_custom_ISO_image_with_mkimage).*

## Create an `mkimg` script

Safecor provides a generic script `mkimg.safecor.sh` to help creating an ISO from your product. This script is located in the `setup/iso` directory.

You can define the following variables:

| Name | Description | Default value |
|--|--|--|
| `profile_abbrev` | A single word identifying the product | `safecor` |
| `title` | The title (an extended name) of the product | `Safecord` |
| `desc` | A description of the product (can be multilined) | `ISO image for Safecor apps` |
| `kernel_cmdline` | Options to pass to the Linux kernel | `"$kernel_cmdline autodetect_serial=no"` |
| `apks` | The list of APK packages that will be installed on the system after the boot. | `rng-tools xen xen-hypervisor syslinux` |
| `apkovl` | The name of the script that will create the overlay file | none |
| `hostname` | The name that will be defined for the host after the boot. | `alpine` |
| `boot_addons` | The list of APK packages that will be installed in the initramfs and will be available during the boot process | none |

**The variables `kernel_cmdline`, `apks` and `boot_addons` must preserve their current value when overloaded. For example: `apks="$apks my_apk"`**

Here is an example of mkimg script:
```
profile_diag() {
    profile_safecor

    profile_abbrev="diag"
    title="Safecor Diag"
    desc="Diagnostic app for Safecor"
    kernel_cmdline="$kernel_cmdline autodetect_serial=no"
    apks="$apks safecor-diag"
    apkovl="genapkovl-diag.sh"
    hostname="safecor-diag"
    boot_addons=""   
}
```

### Splash screen

Safecor's `mkimg` script provides a default splash screen "Built on Safecor". You can provide an additional splash that will be shown later during the boot process. See [Integration](Integration.md#splash-screen) for more details.

## Create an overlay script

## Compile the ISO image

First of all clone the Alpine git repository.

```
# Fetch aports git repository
$ git clone --depth=1 https://gitlab.alpinelinux.org/alpine/aports.git
```

Then gather all your scripts and splash image in the `aports/scripts` directory.

Here is a typical compilation script:

```
# Install build packages
$ sudo apk add abuild alpine-conf xorriso squashfs-tools grub alpine-sdk wget mtools imagemagick

# Build ISO
$ mkdir -pv ~/tmp
$ cd aports/scripts
TMPDIR=~/tmp ./mkimage.sh --tag v3.22 --outdir ~/iso --arch x86_64 --repository https://www.alefbet.net/github/safecor --repository http://dl-cdn.alpinelinux.org/alpine/v3.22/main --repository http://dl-cdn.alpinelinux.org/alpine/v3.22/community --profile your_package --hostkeys --workdir ~/tmp
mv ~/iso/alpine-your_package-v3.22-x86_64.iso ~/iso/your_package-x86_64.iso
rm -rf ~/tmp
```

The ISO file will be available in the folder ~/iso

## Application integration

To autostart the application at the enf of the operational system boot you should consider integrate it in the OpenRC `inittab` configuration file:

```
# /etc/inittab

::sysinit:/sbin/openrc sysinit
::sysinit:/sbin/openrc boot
::wait:/sbin/openrc default

# Stuff to do for the 3-finger salute
::ctrlaltdel:/sbin/reboot

# Stuff to do before rebooting
::shutdown:/sbin/openrc shutdown

# Third-party application integration
::once:/bin/sh -c 'your application start command'
```

This way, the app will be started as soon as the system has finished booting.

*Please notice that in our example we removed the consoles so no user can connect to the system to use a shell.*

## App example

An example of an application provided as an ISO is the [Diagnostic app](Diagnostics.md).
openvision-core-plugin [![Build Status](https://travis-ci.org/OpenVisionE2/openvision-core-plugin.svg?branch=master)](https://travis-ci.org/OpenVisionE2/openvision-core-plugin) [![License: GPL v2](https://img.shields.io/badge/License-GPL%20v2-blue.svg)](https://www.gnu.org/licenses/old-licenses/gpl-2.0.en.html)
======================

Open Vision core plugin

### Edision eMMC recovery backups

For osmio4k/osmio4kplus/osmini4k, enable the eMMC recovery backup option
and run the backup from slot 1. Use an ext4 backup destination: creating
the partition table temporarily requires an image larger than FAT32 permits.

The rootfs is built with 1 KiB blocks and checked with `e2fsck -f -n`
before inclusion in `emmc.img`. Its filesystem is 499 MiB, rather than the partition's
1854 MiB: this leaves 12 MiB for boot/kernel and a 1 MiB safety margin
below the USB limit, without relying on minimum-size estimation to fit.
The GPT partition sizes are unchanged. If the files do not fit, creation
fails instead of dropping files or truncating the filesystem.
The copied filesystem's `.resizerootfs` marker is removed so Edision's
first-boot script can expand it to fill the restored partition again.
Neither this step nor boot-file preparation changes the running image.
The complete file must be **smaller than 512 MiB**: USB flashing on an
osmio4kplus was observed to stop writing at that exact offset despite
reporting success. This is separate from FAT32's 4 GiB file size limit.
If creation, verification or the size check fails, the plugin reports
the error and creates only an ofgwrite backup; it does not omit user files to fit.
After packaging and cleanup, the job reports the recovery failure instead
of reporting full success. The separate ofgwrite ZIP is retained; it is
not a USB recovery image.
Failure to prepare or safely unmount a temporary image stops the backup.

The resulting recovery image can be extracted onto a FAT32 USB flash
drive. Its GPT describes all four slots, but only slot 1 contains an
image; this is not a backup of the other slots. The copied boot image
selects slot 1 without changing the receiver's active boot partition.
Restoring a recovery image may destroy the other slots, so back them up
separately before USB flashing.

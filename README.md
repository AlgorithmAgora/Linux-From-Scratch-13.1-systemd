# Linux From Scratch 13.1 — x86_64 Base System

## Project Purpose

This project provides a prebuilt Linux From Scratch 13.1 base system for the x86_64 architecture. Its purpose is to give developers a starting point for further customization, software integration, and the development of their own Linux distributions without having to repeat the entire initial LFS build process.

This system is an intermediate development base, not a complete general-purpose distribution for end users. Its software selection, configuration, services, and application layer can be adapted to the requirements of a particular project.

The release bundle contains an archive of the packages and utilities used during the build, a final LFS filesystem backup, and a bootable ISO image. The backup preserves the system state used to prepare the ISO and can be restored for further development or inspection. The ISO can be booted directly without first restoring the filesystem backup.

This document describes the purpose of each artifact, how to restore the backup, and how to boot the ISO. Run restoration commands as root or with `sudo`, and verify the target device before making any changes.

## Choosing a Starting Point

The final backup is intended to restore the last saved system state before the ISO was prepared. Use it when you need to reproduce that configuration, inspect the filesystem, or continue development from the existing LFS base.

The packages-and-tools archive contains materials used to build the system. It can be used to review the build inputs, repeat individual steps, and inspect the versions that were used. This archive is not an installed system and does not replace a filesystem backup.

The bootable ISO is intended for running and testing the completed system. For changes to the system configuration or software selection, use the filesystem backup as the starting point instead of attempting to modify the ISO directly.

## Bundle Contents

The filenames below are suggested names. If the distributed files use different names or extensions, replace the names in the commands with the actual filenames.

| File | Description | Intended use |
|---|---|---|
| `lfs-13.1-packages-and-tools.tar.xz` | Archive of source packages, patches, and additional utilities used during the preparation and build of LFS | Reviewing build inputs, repeating build stages, or checking the versions used |
| `lfs-13.1-final-backup.tar.xz` | Final filesystem backup created before preparation of the bootable ISO | Restoring the system state used as the basis for the final image |
| `lfs-13.1-x86_64.iso` | Bootable ISO image of the LFS system for x86_64 | Booting the system in a virtual machine or on compatible physical hardware |

The filesystem backup and the ISO image serve different purposes. A filesystem backup is used to restore or inspect a filesystem tree. The ISO is used to boot a computer. A filesystem archive should not be treated as a bootable image.

## Requirements

### Archives and Filesystem Backup

Viewing and extracting the archives requires a Linux system with GNU `tar`. Restoring a filesystem requires administrator privileges, a target partition with a suitable filesystem, and enough free space for the extracted contents.

First, identify the actual file formats:

```sh
file lfs-13.1-packages-and-tools.tar.xz
file lfs-13.1-final-backup.tar.xz
```

A filename extension alone does not prove the file format. If `file` does not identify the files as XZ-compressed tar archives, use the instructions applicable to the formats actually reported.

### Bootable ISO

The confirmed target architecture of the image is **x86_64 (AMD64 / Intel 64)**. The computer or virtual machine must support the 64-bit x86_64 architecture.

The firmware mode must match the boot structure of the ISO. The x86_64 label alone does not confirm that both legacy BIOS and UEFI boot are supported. Use the firmware mode in which the image was tested. Do not enable EFI in the virtual machine settings until UEFI boot support has been confirmed for the ISO.

To boot the ISO in VirtualBox:

1. Create a virtual machine with a Linux type and a 64-bit architecture.
2. Attach `lfs-13.1-x86_64.iso` to the virtual optical drive.
3. Select BIOS or EFI firmware according to the boot mode actually supported by the image.
4. Make sure the optical drive is ahead of the virtual hard disk in the boot order.
5. Start the virtual machine and select the ISO as the boot device if prompted.

The resources used for the Debian build environment in VirtualBox (10 GB RAM and 6 virtual CPUs) describe the build environment. They are not confirmed minimum requirements for booting the completed ISO.

## Working with the Packages and Utilities Archive

You can inspect the archive contents without extracting it:

```sh
tar -tf lfs-13.1-packages-and-tools.tar.xz | less
```

To extract it into a separate directory:

```sh
mkdir -p ./lfs-13.1-materials
tar -xpf lfs-13.1-packages-and-tools.tar.xz \
  -C ./lfs-13.1-materials
```

After extraction, inspect the directory structure and verify that the expected source archives, patches, and additional tools are present. Do not extract an unfamiliar archive directly into `/`, `/usr`, or `/usr/local`.

If the archive contains LFS source materials, those files are not installed automatically. They are source files for building software, not prebuilt Debian binary packages.

## Restoring the LFS Filesystem Backup

### Important: Archive vs. Disk Image

Files in `.tar`, `.tar.xz`, or `.tar.gz` format cannot be attached directly with `mount`. They are archives of files and directories. Restore their contents by extracting them into an already-mounted target filesystem.

Files such as `.img` may contain a partition table and a filesystem. Such disk images can be attached through a loop device. Always identify the actual file format with `file` before attempting a restore.

### Method 1: Restore a `.tar.xz` Backup

First, inspect the archive structure:

```sh
tar -tf lfs-13.1-final-backup.tar.xz | less
```

Determine whether the archive contains the LFS root directory itself or an additional top-level directory. This determines the correct extraction location.

Prepare a separate target partition for the restore. The device name below is only an example and must be replaced with the actual device:

```sh
lsblk -f
sudo mkdir -p /mnt/lfs-restore
sudo mount /dev/DEVICE /mnt/lfs-restore
findmnt /mnt/lfs-restore
```

Verify that `/mnt/lfs-restore` is mounted from the intended target partition. Then restore the archive contents:

```sh
sudo tar --numeric-owner --same-owner --same-permissions \
  -xpf lfs-13.1-final-backup.tar.xz \
  -C /mnt/lfs-restore
```

The `--numeric-owner`, `--same-owner`, and `--same-permissions` options preserve numeric ownership information and permissions. This is particularly important for a Linux system tree. Extraction must be performed with administrator privileges.

Check the result and unmount the filesystem cleanly:

```sh
sync
findmnt /mnt/lfs-restore
sudo umount /mnt/lfs-restore
```

If the filesystem is busy, identify the processes using the mount point and resolve the cause. Do not force an unmount before understanding why it is busy.

**Important:** Do not run `mkfs` on a partition that contains data you need. Formatting destroys the existing contents of the selected partition. Use a separate target partition or virtual disk for an independent restore.

### Method 2: Attach a Backup in `.img` Format

Use this method only if `file` identifies the backup as a raw disk image. It is not intended for `.tar.xz` archives.

Attach the image to an available loop device:

```sh
LOOP=$(sudo losetup --find --show --partscan lfs-backup.img)
echo "$LOOP"
lsblk "$LOOP"
```

If the image contains a partition table, `lsblk` will display its partitions, for example `/dev/loop0p1`. Mount the required partition:

```sh
sudo mkdir -p /mnt/lfs-image
sudo mount /dev/loop0p1 /mnt/lfs-image
```

If there is no partition table and the filesystem is located directly on the loop device, use the device stored in `LOOP`:

```sh
sudo mount "$LOOP" /mnt/lfs-image
```

After use, unmount the filesystem and detach the loop device:

```sh
sync
sudo umount /mnt/lfs-image
sudo losetup -d "$LOOP"
```

Do not run both `mount` commands in sequence. Select only the method that matches the output of `lsblk`.

### Method 3: Attach a Backup in `.qcow2` Format

If the backup uses the QCOW2 format, you can attach it in Linux with `qemu-nbd`, provided by the `qemu-utils` package.

```sh
sudo modprobe nbd max_part=8
sudo qemu-nbd --connect=/dev/nbd0 lfs-backup.qcow2
lsblk /dev/nbd0
```

After inspecting the partition layout, mount the required partition. For example:

```sh
sudo mkdir -p /mnt/lfs-image
sudo mount /dev/nbd0p1 /mnt/lfs-image
```

When finished, unmount the filesystem and disconnect the NBD device:

```sh
sync
sudo umount /mnt/lfs-image
sudo qemu-nbd --disconnect /dev/nbd0
```

This procedure applies only to QCOW2 images. If the backup uses another format, do not use these commands without adapting them to the actual format.

## Final Backup Before ISO Creation

The final backup is intended to restore the filesystem state that was used before the bootable ISO was prepared. It provides a way to return to that state if subsequent modifications to the image or system are unsuccessful.

This backup does not replace the ISO. Use the ISO to boot the virtual machine. Use the filesystem backup to restore the corresponding filesystem tree.

## First Boot and Default Credentials

Use the following default account to log in after boot:

| Setting | Value |
|---|---|
| Username | `admin` |
| Password | `admin` |

The credentials are case-sensitive.

Change the password after the first login:

```sh
passwd
```

The default credentials are intended for initial access only. Do not leave the `admin` password unchanged on a system connected to an untrusted network or accessible to other users. Do not expose the system to a network or enable remote access before changing the password.

## ISO Verification and Integrity Checks

Identify the ISO format:

```sh
file lfs-13.1-x86_64.iso
```

To inspect the El Torito boot records, if `xorriso` is installed:

```sh
xorriso -indev lfs-13.1-x86_64.iso -report_el_torito plain
```

To calculate SHA-256 checksums locally:

```sh
sha256sum lfs-13.1-x86_64.iso
sha256sum lfs-13.1-packages-and-tools.tar.xz
sha256sum lfs-13.1-final-backup.tar.xz
```

Compare the resulting values with the checksums published below. A checksum calculated locally records the current state of a file; by itself, it does not verify the file's origin or authenticity.

## Operational Recommendations

1. Verify the file type and contents before restoring an archive or image.
2. Keep the original archives and backup unchanged. Create working copies for experiments.
3. Before formatting, modifying a partition table, or restoring a system tree, verify the target device with `lsblk` and `findmnt`.
4. Do not restore a backup over the currently running root filesystem.
5. After restoration, verify ownership, permissions, mount points, and boot configuration.
6. Keep at least one additional copy of important archives and backups on a separate physical storage device.

## Artifact and Format Notes

The descriptions above are based on the stated purpose of the three release artifacts. Before publishing the repository, replace the suggested filenames with the actual filenames and confirm the format of the filesystem backup. Use the `.tar.xz` restore procedure only for tar archives, and use the `.img` or `.qcow2` procedures only for images of the corresponding formats.

## SHA-256 Checksums

Use the following checksums to verify the integrity of downloaded release files.

| File | SHA-256 |
|---|---|
| `lfs-13.1-packages-and-tools.tar.xz` | `6BDF7117CB46FDD61C2D88287821B5737F1A12624BC412EA0EAB4E0C0DCA8F99` |
| `lfs-13.1-final-backup.tar.xz` | `DD91E9C059AB243EE4A710C1F8F652393FF2756436D0142936849535AED81D74` |
| `lfs-13.1-x86_64.iso` | `9647954AE13C19F2A051335D7888F0919AA5DCCEFB356D9266331F4B5BFDF0B7` |

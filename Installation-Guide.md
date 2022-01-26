Everest is a source based linux distribution that aims to provide flexibility and ease of use.

**Preface**

This distro aims to provide advanced users with a system that adapts to their needs, and as such is not recommended for beginners.

Note that this tutorial follows the OpenRC installation.

Note that installation will typically take longer than binary distributions. This is completely normal and should be expected.

Note that this distribution does not come with any package manager. It is recommended to configure one now (for homebrew, `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` should be run as the root user.)

**First Steps**

Partition your disks accordingly, using `fdisk`, `cfdisk`, `parted`, etc.

**UEFI**

efi system partition - at least 300 MB - /mnt/boot

root - rest of device - /mnt

---

**BIOS**

root - whole device - /mnt - bootable flag set

---

Make filesystems on the drives. For instance:

`mkfs.vfat -F32 /dev/efi-partition`

`mkfs.ext4 /dev/root-partition`

You can also use filesystems such as Btrfs or XFS.

Mount the drives to their appropriate mount points.

---

**Installation**


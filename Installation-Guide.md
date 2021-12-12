Everest is a linux distro based off of the busybox coreutils and the linux-zen kernel.

**Preface**

This distro aims to provide advanced users with a system that adapts to their needs, and as such is not recommended for beginners.

Note that this tutorial follows the systemd installation.

**First Steps**

Acquire the iso of your choice from this repository and flash it to a USB, then boot to the USB.

Set the keymap (if needed)

Verify the boot mode

`ls /sys/firmware/efi/efivars`

If the command returns an error, you are not running in UEFI.

Ping a website to test the connection

**Disk Partitioning**

List all drives using

`lsblk`

Then run cfdisk on your target drive. For instance:

`cfdisk /dev/sda`

Partition your drives accordingly:


BIOS

(optional) swap     more than 512 mb

root     rest of the drive


UEFI

efi     more than 300 mb

(optional) swap     more than 512 mb

root     rest of the drive


Ensure the boot flag is set (if you are running BIOS)

Make filesystems on the new partitions. For example:

`mkfs.ext4 /dev/root_partition`

`mkfs.vfat -F32 /dev/efi_partition`

`mkswap /dev/swap_partition`

Mount the drives, and create mount points as needed.

`mount /dev/root_partition /mnt`

`mount /dev/efi_partition /mnt/boot/efi`

`swapon /dev/swap_partition`

**Installation**

Edit the mirrors if needed, located in /etc/ups/mirrors

Install the base system

`glacier-base /mnt base linux linux-firmware`

base-devel and a text editor may be useful

Note that different kernel packages can be installed. For instance, Linux Zen provides more performance, while Linux Hardened provides more securiry.

**Configuration**

Generate the fstab file

`genfstab -U /mnt >> /mnt/etc/fstab`

It may be a good idea to check this file for errors.

Enter the chroot environment

`everest-chroot /mnt`

Set the timezone

`ln -sf /usr/share/zoneinfo/Region/City /etc/localtime`

Generate /etc/adjtime

`hwclock --systohc`

Edit /etc/locale.gen and uncomment the locales you will need. Then generate the locales

`locale-gen`

Create /etc/locale.conf and add the following line

`LANG=en_US.UTF-8`

Make the keyboard layout persistent if needed

Set your hostname (in this example we will be using vim as our editor)

`vim /etc/hostname`

`my_hostname`

Add the following to /etc/hosts

`127.0.0.1     localhost
::1     localhost
127.0.1.1     my_hostname.localhost`

Install a bootloader (in this example we will be using GRUB)

`glacier -F grub`

Run the appropriate installation commands. In addition, install the package that reflects your CPU

`intel-ucode`

`amd-ucode`

Exit chroot

`exit` OR ctrl + d

Unmount the drives

Reboot the system. Remember to remove the installation media or else you will be put back into the installation.
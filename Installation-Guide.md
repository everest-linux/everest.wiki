Everest is a linux distro based off of the busybox coreutils and the linux-zen kernel.

**Preface**

This distro aims to provide advanced users with a system that adapts to their needs, and as such is not recommended for beginners.

**First Steps**

Acquire the iso of your choice from this repository and flash it to a USB, then boot to the USB.

Set the keymap (if needed)

Verify the boot mode

`ls /sys/firmware/efi/efivars`

If the command returns an error, you are not running in UEFI.

Ping a website to test the internet connection.

List all drives using

`lsblk`

Then run cfdisk on your target drive. For instance:

`cfdisk /dev/sda`

Partition your drives accordingly:


`**BIOS**

(optional) swap     more than 512 mb

root     rest of the drive


**UEFI**

efi     more than 300 mb
(optional) swap     more than 512 mb
root     rest of the drive

`
Ensure the boot flag is set (if you are running BIOS)
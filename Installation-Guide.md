This page outlines the steps required to install Everest.

# Prerequisites

Everest may be installed using the following methods:

**ISO** - Can be flashed to a USB and booted to, however can be less flexible in some cases.

**rootfs tarball (RECOMMENDED)** - The way Everest was intended to be installed. Provides the most flexibility, but issues can arise if you do not have a rescue USB.

Note that whatever option you choose, you will still need the rootfs tarball.

Note that in case you do not have the experience to install Summit, you can always run `setup-everest`.

# First Steps

Create a disk partition for your root filesystem, and a boot partition or any other partitions you may want to make.

Create a valid filesystem on the root filesystem drive. (Ext4 is recommended, however if you are ok with extra configuration, Btrfs, XFS, or even ZFS are great options.)

Mount the root filesystem drive to /mnt/everest (create this directory with `mkdir` if it does not exist)

Create the "EV" variable with `export EV=/mnt/everest`. Call the variable later with $EV. This will save you some typing in some cases.

# Unpacking Tarball

To install Everest, you will need the installation tarball. These can be found on the releases page (https://github.com/everest-linux/everest/releases). It is always recommended to use the latest stable tarball for installation. You can use testing tarballs, but be aware these may contain bugs that have not been fixed yet.

While focused to /mnt/everest (`cd $EV`), run the following command to unpack the tarball:

`tar xpvf everestlinux-summit-X.X.X-systemd.tar.xz --xattrs-include='*.*' --numeric-owner`

Enter the chroot environment:
```
chroot "$EV" /usr/bin/env -i   \
    HOME=/root                  \
    TERM="$TERM"                \
    PS1='[Everest Chroot] \u:\w \$ ' \
    PATH=/usr/bin:/usr/sbin     \
    /bin/bash --login
```
Entering chroot allows you to install packages to the new root system.

# Installing System Packages

Now that we are inside the chroot environment, we can install packages to the new root system.

Before we start installing packages, creating `/etc/make.conf` is recommended. This is so if your CPU has a thread count greater than 1, you can utilize more.
```
# /etc/make.conf

MAKEFLAGS=-jX
```

The following symbols will identify packages:
```
(!) Vital system package, should not be omitted
(S) Source based package
(B) Binary based package
(L) Package installation takes a long time
```
**Glacier**

This package contains the Glacier package manager, which manages installed packages on the system. It uses wget and tar as its backends, both of which are included in the tarball.

To install Glacier, run the following commands:
```
cd /tmp
git clone https://github.com/everest-linux/glacier
cd glacier
chmod +x INSTALL-GLACIER.sh
./INSTALL-GLACIER.sh
chmod +x UPDATE-GLACIER.sh
./UPDATE-GLACIER.sh
```

_Note: Glacier is independent from the package management system and as such is not managed. You will need to run UPDATE-GLACIER.sh any time there is an update. It is recommended to change the name of the script to UPDATE-GLACIER (`cp UPDATE-GLACIER.sh UPDATE-GLACIER`) and move it to /bin (`mv UPDATE-GLACIER /bin`)_

**(S) Man-pages**

This packages contains 2,000+ manpages for the system.

To install man-pages:
```
glacier-install
[ ? ] Enter package name: 
man-pages
```
---
**(!) (S) Iana-Etc***

This package contains vital information for networking.

To install Iana-Etc:
```
glacier-install
[ ? ] Enter package name:
iana-etc
```
---
**(!) (S) (L) libgcc**

This package contains a library for the GCC compiler.

To install libgcc:
```
glacier-install
[ ? ] Enter package name:
libgcc
```
---
**(!) (S) (L) musl**

This package contains the standard C library.

To install musl:
```
glacier-install
[ ? ] Enter package name:
musl
```
---
**(!) (S) busybox**

This package contains common UNIX utilities packaged in a single binary.

To install busybox:
```
glacier-install
[ ? ] Enter package name:
busybox
```
---
**(!) (S) vim

This package contains a text editor.

To install vim:
```
glacier-install
[ ? ] Enter package name:
vim
```
---
**(!) (S) (L) Linux**

This package contains the Linux kernel.

**You will need to cache the package to install it.**

To install Linux:
```
glacier-cache
[ ? ] Enter package name:
linux
```
Once the package is cached, unpack the archive and run `make mrproper`. This ensures the source tree is clean. Run `make menuconfig` to edit your kernel's configuration file. From here, any configurations desired can be enabled or disabled.

_Note: The IPv6 protocol is highly recommended by systemd developers._
```
Networking support --->
     Networking options --->
      <*> The IPv6 protocol [CONFIG_IPV6]
```
See [this page from LFS](https://linuxfromscratch.org/lfs/view/stable-systemd/chapter10/kernel.html) which describes other necessary kernel options.

Compile the kernel by running `make`

If you enabled module support, run `make modules_install`

_Warning: If you intend on dual booting and are using an external boot partition, you will need to run the following command from the HOST SYSTEM:_ `mount --bind /boot /mnt/ev/boot`

Run the following command to change the kernel image: `cp -iv arch/x86/boot/bzImage /boot/vmlinuz-X.XX.X-everest-systemd`

Install the system map file: `cp -iv System.map /boot/System.map-5.16.9`

Save your current configuration file: `cp -iv .config /boot/config-X.XX.X`

Install documentation:
```
install -d /usr/share/doc/linux-5.16.9
cp -r Documentation/* /usr/share/doc/linux-X.XX.X
```

If you wish to retain the kernel's source tree: `chown -R 0:0 /path/to/linux-X.XX.X`

_Warning: Some documentation for the kernel recommends symlinking /usr/src/linux to the kernel source tree. This is specific to 2.6 kernels and MUST NOT BE CREATED, as it can cause conflicts with Glacier._

_Warning: The headers in /usr/include should ALWAYS be the ones against which Glibc was compiled. They should NEVER be replaced by either the raw kernel headers or the sanitized headers of any other kernel._

Create /etc/modprobe.d/usb.conf, which will ensure USB modules are started in the correct order, with the following command:
```
install -v -m755 -d /etc/modprobe.d
cat > /etc/modprobe.d/usb.conf << "EOF"
# Begin /etc/modprobe.d/usb.conf

install ohci_hcd /sbin/modprobe ehci_hcd ; /sbin/modprobe -i ohci_hcd ; true
install uhci_hcd /sbin/modprobe ehci_hcd ; /sbin/modprobe -i uhci_hcd ; true

# End /etc/modprobe.d/usb.conf
EOF
```

# Configuring the system

Now we must configure the system.

For easy access to the root account, it is recommended to install `sudo` or `doas`. This will remove the need to log in as root with `su` and will require only invoking `sudo` or `doas`.

In the case of `sudo`, the following line will need to be uncommented from `/etc/sudoers`:
```
%wheel    ALL=(ALL) ALL
```
In the case of `doas`, the `/etc/doas.conf` file will need to be created, containing the following:
```
permit :wheel
```

Create `/etc/hostname` and enter your desired hostname.

Create `/etc/hosts` and enter the following:
```
127.0.0.1     localhost
::1     localhost
127.0.1.1     localdomain     hostname
```
Install a bootloader capable of booting a Linux system (such as `grub`)

In the case of GRUB, install `os-prober` and `efibootmgr` (for UEFI), then install it to the system:
```
grub-install /dev/sdx # for MBR
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=grub # for UEFI
```
Power off the system and remove the USB
This page outlines the steps required to install Everest.

# First Steps

Create a disk partition for your root filesystem, and a boot partition or any other partitions you may want to make.

Create a valid filesystem on the root filesystem drive.

Mount the root filesystem drive to /mnt/everest (create this directory with `mkdir` if it does not exist)

Create the "EV" variable with `export EV=/mnt/everest`. Call the variable later with $EV. This will save you some typing in some cases.

# Unpacking Tarball

To install Everest, you will need the installation tarball. These can be found on the releases page (https://github.com/everest-linux/everest/releases). It is always recommended to use the latest stable tarball for installation. You can use testing tarballs, but be aware these may contain bugs that have not been fixed yet.

While focused to /mnt/everest (`cd $EV`), run the following command to unpack the tarball:

`tar -xpf  everestlinux-summit-X.X.X-systemd-rc.tar.xz`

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

The following symbols will identify packages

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

**Man-pages**

This packages contains 2,000+ manpages for the system.
Everest is a source based linux distribution that aims to provide flexibility and ease of use.

# Preface

This distro aims to provide advanced users with a system that adapts to their needs, and as such is not recommended for beginners.

Note that this tutorial follows the OpenRC installation.

Note that installation will typically take longer than binary distributions. This is completely normal and should be expected.

Note that this distribution does not come with any package manager. It is recommended to configure one now (for homebrew, `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` should be run as the root user.)

The installation will be broken down into these steps:

- Step 1: Disk preparation

- Step 2: Unpacking the toolchain tarball

- Step 3: Entering chroot

- Step 4: Installing the base system

- Step 5: Configuring the base system

- Step 6: Making the system bootable

# First Steps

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

# Installation

This step is the longest. You will need to compile the system from source.

**man-pages**

Download the man-pages [tarball](https://www.kernel.org/pub/linux/docs/man-pages/) or clone the repository with `git clone https://git.kernel.org/pub/scm/docs/man-pages/man-pages`. Compile it using `make prefix=/usr install`

**glibc**

Download the glibc [tarball](http://ftp.gnu.org/gnu/glibc/). Fix a security problem with `sed -e '/NOTIFY_REMOVED)/s/)/ \&\& data.attr != NULL)/' \`, and `-i sysdeps/unix/sysv/linux/mq_notify.c`.

Ensure FHS compliance: `patch -Np1 -i ../glibc-2.34-fhs-1.patch`

Create a build directory: `mkdir -v build`

Change into the build directory: `cd build`

Ensure _ldconfig_ and _sln_ are installed to /usr/sbin: `echo "rootsbindir=/usr/sbin" > configparms`

Prepare for the build:

     `../configure --prefix=/usr                            \

                  --disable-werror                         \

                  --enable-kernel=3.2                      \

                  --enable-stack-protector=strong          \

                  --with-headers=/usr/include              \

                  libc_cv_slibdir=/usr/lib`

Remove the ` marks.

Compile glibc: `make`

Test the libraries: `make check`

Note that a few failed tests may be ignored.

If warned about no /etc/ld.so.conf file: `touch /etc/ld.so.conf`

Fix the makefile: `sed '/test-installation/s@$(PERL)@echo not running@' -i ../Makefile`

Install: `make install`

Fix the path to the executable: `sed '/RTLDLIST=/s@/usr@@g' -i /usr/bin/ldd`

Install the configuration file and runtime for _nscd_:

`cp -v ../nscd/nscd.conf /etc/nscd.conf`

`mkdir -pv /var/cache/nscd`


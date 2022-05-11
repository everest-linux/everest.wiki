**This page lists general recommendations after installing the base distro**

---

# Administration

**Users/Groups**

The base Everest installation leaves you with only the root (superuser) account. It is strongly recommended to create a non-privileged user. Remaining logged into the root account for prolonged periods of time is insecure, as it exposes you to potential attacks. If you need the root account, consider installing `sudo` or `doas`.

For sudo, uncomment the line permitting `%wheel`. This is located in `/etc/sudoers`.

For doas, add the following to `/etc/doas.conf`: `permit :wheel`

---

# Package Management

It is recommended to learn the inner workings of Glacier, and all the commands associated with it.

Additionally, it is a good idea to keep Glacier up to date. The newest version can be fetched at https://github.com/everest-linux/glacier

---

# Boot

**Microcode**

The behavior of your processor may be unexpected. Install `intel-microcode` or `amd-microcode` to correct this.

---

**Dual Boot**

If you wish to set up dual boot on your system, you will need to install`os-prober`. Make sure the drive you wish to add to GRUB is mounted, then remake grub.cfg: `rm -rf /boot/grub/grub.cfg && grub-mkconfig -o /boot/grub/grub.cfg`

---

# Graphical User Interface

**Display Server**

Xorg and Wayland are display servers that allow graphical applications to run. Install either `xorg` or `wayland` to get started.

---

**Display Drivers**

Most AMD/Intel graphics cards work well on Linux right out of the box. For better performance, `amdvlk` can be installed.

Nvidia cards are a hit or miss on linux, and generally are a headache to configure at first, however work 99% of the time once configured.

Most users will want to use the proprietary Nvidia driver (`nvidia`), however if you wish to use the open source Nouveau driver, install `nouveau`.

---

**Desktop Environments**

Desktop Environments are collections of software, notably a window manager, a panel, file manager, terminal, themes, icons, and a text editor. Most users will feel familiar with these.

Some recommended options are Xfce, LXDE, LXQt, KDE Plasma, and GNOME. Desktop environments tend to take up more resources than Window managers.

---

** Window Managers**

Users interested in minimalism may prefer to install a standalone window manager. These are generally more customizable than desktop environments and take up less resources.

---

**Display Managers**

Most desktop environments include a display manager, a program that automatically starts the desktop and manages logins.

Window managers will not need a display manager and will simply be started through running `startx`.

A preconfigured build of dwm, slstatus, and dmenu are currently available through Glacier.
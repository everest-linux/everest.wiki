**This page lists general recommendations after installing the base distro**

---

# Administration

**Users/Groups**

The base Everest installation leaves you with only the root (superuser) account. It is strongly recommended to create a non-privileged user. Remaining logged into the root account for prolonged periods of time is insecure, as it exposes you to potential attacks. If you need the root account, consider installing _sudo_ or _doas_.

**OpenRC Management**

The default init system on Everest is OpenRC (although a systemd edition of the distro is available). It would be a good idea to learn how to configure and use it to your liking.

---

# Package Management

Everest does not come with a package manager. For most users, they may want to configure one, such as _Homebrew_. Homebrew can also be configured before installation if you wish to have your base system updated through _Homebrew_.

_scratchpkg_, from Venom Linux, is a more advanced source based package manager, but takes time to get used to.
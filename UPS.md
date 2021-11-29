UPS (unified packaging system) is the package manager for Everest. It is designed to be as simple as possible, while still providing a powerful interface.

**Fetch**

The fetch flag is used to download packages. For instance, if we wanted to download Xfce:

`ups -F xfce`

**Update**

As a rolling release distribution, it is vital that you update your system regularly. The update flag is tasked with updating. If we wanted to update our system, we would run:

`ups -U`

**Sync**

Sync is a flag usually paired with update. This is useful for updating your mirror list located at /etc/ups/mirrorlist. To update the system AND sync your repositories, run:

`ups -Us`

**Uninstall**

If you wish to remove a package, the uninstall flag can be used. If we wanted to uninstall python, we would use:

`ups -X python`
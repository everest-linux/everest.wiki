_NOTE: At this time Everest currently uses GNU Guix as its temporary package manager, however we are currently developing our own package manager, Glacier._

This page will make more sense when Glacier is released

**Installing packages**

Installing packages should be fairly straightforward.

`# glacier -F packagename`

**Updating packages**

You can update your system in multiple ways, however only one is recommended for regular use.

To upgrade a package (or all packages)

`# glacier -U <packagename optional>`

To sync repositories

`# glacier -S`

To sync and upgrade all packages

`# glacier -Us`

**Removing packages**

Removing packages should also be very straightforward

`# glacier -X packagename`

**Querying packages**

To query a package installed on your system

`# glacier -Q packagename`

For instance, if we ran `glacier -Q glibc`, it should output `glibc 2.35-2`
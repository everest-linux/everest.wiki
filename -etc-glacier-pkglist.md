/etc/glacier/pkglist acts as a master list of all packages installed on the system. By default, anything installed with Glacier will be reflected here, however manually adding a package here allows it to be managed with Glacier.

An example of a Glacier pkglist:

`# Glacier Master Package List`

`# This file allows different source packages to be managed with Glacier.`

`# Only experienced users should edit this file directly.`

`glacier.pkg-source-firefox.tgz`

`glacier.pkg-binary-brave.tgz`

`glacier.pkg-snap-/var/lib/snapd/spotify`
Everest is a source based linux distribution that aims to provide flexibility and ease of use.

**Preface**

This distro aims to provide advanced users with a system that adapts to their needs, and as such is not recommended for beginners.

Note that this tutorial follows the systemd installation.

Note that installation will typically take longer than binary distributions. This is completely normal and should be expected.

Note that this distribution does not come with any package manager. It is recommended to configure one now (for homebrew, `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` should be run as the root user.)

**First Steps**

Partition your disks accordingly, using `fdisk`, `cfdisk`, `parted`, etc.
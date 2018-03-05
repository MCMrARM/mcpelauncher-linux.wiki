Welcome to the mcpelauncher-linux wiki!

_**Note**: This is a work in progress, so feel free to edit with helpful tips - but be sure to note if the tip is for everybody or only for a specific piece of hardware or distro_

## Recommended distros
This launcher requires either a 32-bit installation or a 64-bit installation with the ability to acquire necessary 32-bit packages.

- Ubuntu 16.04 or greater (16.04 with additional steps to install a recent cmake. Newer versions may not need this additional step.)
- Linux Mint 18 or greater
- Debian 9 
- Arch Linux
- Manjaro Linux
- Antergos
- CentOS/Red Hat
- Fedora 25 or greater

## Installation
Use these pages to aid in the installation of mcpelauncher and it's dependencies:
- [Requirements](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Requirements-for-installation)
- [Installation Guide](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Compiling)

## Submitting a bug

If you think you found a bug then please, first search and if noting comes up be sure to include;
- Minecraft version & complete APK name 
- Launcher source branch
- CPU make/model
- GFX card make/model
- Driver version
- Linux distribution 

It may not be needed, but it speeds up the debugging process not having to ask for these details.

# TODOs for this wiki:

- [ ] Describe update procedure (must be updated and must use `sudo make install`)
- [ ] Update requirements for Arch, RedHat/CentOS and Fedora
- [ ] Add requirements for other major distros (if any)
- [ ] Update and restyle the wiki, to make it user friendly
- [ ] Address all the new common bugs in _Bugs and Workarounds_
- [ ] Separate macOS compiling and running procedures from requirements

# Testing procedure

The procedure outlined here has been tested using this vagrant box;

`vagrant init boxcutter/ubuntu1604-desktop`

As well as a physical Linux Mint 18 box, with an i5 and a GTX 970.
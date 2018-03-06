Welcome to the mcpelauncher-linux wiki!

## Recommended OSes

This launcher requires either a 32-bit OS or a 64-bit OS with multiarch support.

- Ubuntu 16.04 or greater
- Linux Mint 18 or greater
- Debian 9
- elementary OS 0.4 or greater
- Deepin
- Arch Linux
- Manjaro Linux
- Antergos Linux
- Fedora 25 or greater
- macOS

## Table of Contents

- [Requirements](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Requirements-for-installation)
- [Compiling](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Compiling)
- [Updating](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Updating-Minecraft)
- [Bugs and workarounds](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Bugs-&-Workarounds)
- [Tips and tricks](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Useful-Tips-&-Tricks)

## Submitting a bug

Before submitting a bug please search for it in the issue tracker to avoid duplicates.

When submitting a bug, include:
- Minecraft version & complete APK name 
- Launcher source branch
- CPU brand and model
- GPU brand and model
- Graphics drivers you are using, and their version
- Linux distribution
- If you think it's necessary, your PC/laptop brand and model

# Testing procedure

The procedures described in this wiki have been tested using:

- A Vagrant box: `vagrant init boxcutter/ubuntu1604-desktop`
- A physical Linux Mint 18 installation, with an Intel i5 and a Nvidia GeForce GTX 970 GPU.
- A physical Xubuntu 16.04 64-bit installation, with an Intel Pentium E5300 and a Nvidia GeForce 9400GT GPU.

# TODOs for this wiki:

- [x] Describe update procedure (must be updated and must use `sudo make install`)
- [ ] Update requirements for Arch, RedHat/CentOS and Fedora
- [ ] Add requirements for other major distros (if any)
- [ ] Update and restyle the wiki, to make it user friendly
- [ ] Address all the new common bugs in _Bugs and Workarounds_
- [x] Separate macOS compiling and running procedures from requirements
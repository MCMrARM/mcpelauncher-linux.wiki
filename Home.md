# This is a legacy repository, go to [https://github.com/minecraft-linux/mcpelauncher-manifest/wiki](https://github.com/minecraft-linux/mcpelauncher-manifest/wiki)

Welcome to the mcpelauncher-linux wiki!

## In this Wiki

- [Requirements for installation](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Requirements-for-installation)
  - [Debian and Debian-based distributions](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Requirements-for-installation#debian-and-debian-based-distributions-such-as-ubuntu-linux-mint-elementary-os-deepin)
    - [Installing the required dependencies](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Requirements-for-installation#installing-the-required-dependencies)
    - [Ubuntu 16.04 - Installing CMake 3.7.1](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Requirements-for-installation#ubuntu-1604---installing-cmake-371)
  - [Arch Linux and Arch based distributions](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Requirements-for-installation#arch-linux-and-arch-based-distributions-manjaro-linux-antergos-linux)
    - [Enabling multilib support](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Requirements-for-installation#enabling-multilib-support)
    - [Installing the required dependencies](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Requirements-for-installation#installing-the-required-dependencies-1)
  - [Fedora](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Requirements-for-installation#fedora)
  - [macOS](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Requirements-for-installation#macos)
- [Compiling](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Compiling)
  - [Compiling on Linux](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Compiling#compiling-on-linux)
    - [Starting mcpelauncher-linux](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Compiling#starting-mcpelauncher-linux)
  - [Compiling on macOS](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Compiling#compiling-on-macos)
    - [Starting mcpelauncher-linux](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Compiling#starting-mcpelauncher-linux-1)
- [Updating Minecraft](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Updating-Minecraft)
  - [Updating Minecraft version](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Updating-Minecraft#updating-minecraft-version)
  - [Updating mcpelauncher-linux](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Updating-Minecraft#updating-mcpelauncher-linux)
- [Bugs & Workarounds](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Bugs-&-Workarounds)
  - [No sound](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Bugs-%26-Workarounds#no-sound)
  - [Changing resolution changes the UI size](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Bugs-%26-Workarounds#changing-resolution-changes-the-ui-size)
  - [MCPE doesn't start (or lags, heavy lags) under nvidia-340 drivers or similar ones](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Bugs-%26-Workarounds#mcpe-doesnt-start-or-lags-heavy-lags-under-nvidia-340-drivers-or-similar-ones)
- [Useful Tips & Tricks](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Useful-Tips-&-Tricks)
  - [Creating a desktop shortcut for non installed builds](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Useful-Tips-%26-Tricks#creating-a-desktop-shortcut-for-non-installed-builds)
  - [Running mcpelauncher in current working directory (useful for beta builds)](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Useful-Tips-%26-Tricks#running-mcpelauncher-in-current-working-directory-useful-for-beta-builds)
  - [User data folder](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Useful-Tips-%26-Tricks#user-data-folder)
  - [Changing your skin (if you encounter issues when changing it normally)](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Useful-Tips-%26-Tricks#changing-your-skin-if-you-encounter-issues-when-changing-it-normally)
  - [Bypass Xbox Live sign-in](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Useful-Tips-%26-Tricks#bypass-xbox-live-sign-in)
  - [Backup your worlds manually](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Useful-Tips-%26-Tricks#backup-your-worlds-manually)
  - [Manually create a .mcworld file](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Useful-Tips-%26-Tricks#manually-create-a-mcworld-file)
  - [Import a .mcworld manually](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Useful-Tips-%26-Tricks#import-a-mcworld-manually)
  - [Import a resource pack manually](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Useful-Tips-%26-Tricks#import-a-resource-pack-manually)
  - [Switch between fullscreen and windowed mode](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Useful-Tips-%26-Tricks#switch-between-fullscreen-and-windowed-mode)
- [Dedicated Server](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Dedicated-Server)
  - [Server Properties](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Dedicated-Server#server-properties)
    - [Default `server.properties`](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Dedicated-Server#default-serverproperties)
    - [Supported properties](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Dedicated-Server#supported-properties)
    - [Example of a custom `server.properties` file](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Dedicated-Server#example-of-a-custom-serverproperties-file)

## Recommended OSes

This launcher requires either a 32-bit OS or a 64-bit OS with multiarch support.

- Ubuntu 16.04 or greater
- Linux Mint 18 or greater
- Debian 9 or Unstable
- elementary OS 0.4 or greater
- Deepin
- Arch Linux
- Manjaro Linux
- Antergos Linux
- Fedora 25 or greater
- OpenSUSE Tumbleweed
- macOS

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
- [ ] Update requirements for Arch and Fedora
- [ ] Add requirements for other major distros (if any)
- [x] Update and restyle the wiki, to make it user friendly
- [ ] Address all the new common bugs in _Bugs and Workarounds_
- [x] Separate macOS compiling and running procedures from requirements
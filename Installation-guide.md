_**Note**: this is a work in progress, feel free to edit with helpfull tips - but be sure to note if the tip is for everybody of only for a specific cpu/gfx card/distro_


# Preparation and required packages

### Debian based systems ( Ubuntu, Linux Mint, etc )

Make sure your system is up to date
```
sudo apt update 
sudo apt upgrade
```

```
sudo dpkg --add-architecture i386

sudo apt install git cmake  zlib1g-dev:i386 libncurses5-dev:i386 libgles2-mesa-dev gcc-multilib g++-multilib zlib1g-dev:i386 libx11-dev:i386 linux-libc-dev:i386 uuid-dev:i386 libpng-dev:i386 libx11-dev:i386 libxext6:i386 
```

The mcpelauncher-linux [README](https://github.com/MCMrARM/mcpelauncher-linux/blob/master/README.md) states
> You'll also need to install 32-bit version of the graphic drivers (nvidia drivers ask you about that at installation, so you may need to reinstall/reconfigure them; if you use mesa you'll need to install the libgles2-mesa-dev:i386 and libegl1-mesa-dev:i386 packages)

For nvidia it seems the easiest way is to go to the "driver manager" / "proprietary drivers" and change to another driver version > apply > back to the original driver version > apply.

For mesa ( Intel and AMD gfx ) the listed packages are
```
sudo apt install libgles2-mesa-dev:i386 libegl1-mesa-dev:i386
```
If this complains about unmet dependencies try this instead ( source : 
[#62 - comment](https://github.com/MCMrARM/mcpelauncher-linux/issues/62#issuecomment-242860044) )
```
sudo apt install libmirclient-dev:i386 libmircommon-dev:i386 libxkbcommon-dev:i386 libmirclient-dev:i386 libwayland-dev:i386 libwayland-egl1-mesa:i386 libegl1-mesa-drivers libegl1-mesa-dev:i386 libegl1-mesa:i386
```

## Google-Play-API dependencies
```
sudo apt install libcurl4-openssl-dev libprotobuf-dev libprotoc-dev protobuf-compiler protobuf-c-compiler
```

### Arch Linux

... ?

### Redhat / Centos

... ?

# Obtaining a valid APK
you will need a x86 apk - the easiest way is to use the [Google Play downloader tool](https://github.com/MCMrARM/Google-Play-API) 

_please note that at the time of this writing the one linked in the readme of mcpelauncher-linux is the OLD defunct version!_

```
git clone https://github.com/MCMrARM/Google-Play-API.git
cd Google-Play-API
cmake .
make
./gplaydl -tos -a com.mojang.minecraftpe
```

### for Ubuntu 16.04 users;

You can get a recent enough cmake with out breaking your system by doing a local compile of it;

```
wget "https://cmake.org/files/v3.7/cmake-3.7.1.tar.gz"
tar xvzf cmake-3.7.1.tar.gz 
cd cmake-3.7.1/
./bootstrap 
make

```

now go to where ever you cloned Goole-Play-API and type

```
(path to where you extracted cmake)/bin/cmake .
make

```

and that compiles & links


- [ ] TODO: tidy up the above
- [ ] TODO: add commandline with parameteres to skip tos and download mincecraft directly

# Getting the Launcher source

`git clone https://github.com/MCMrARM/mcpelauncher-linux.git -b 1.1`

_NOTE: the -b 1.1 at the end this is needed to get the 1.1 branch untill it is made the master_

- [ ] TODO: Describe who / when you need the files from issue #94 
- [ ] TODO: Step by step guide to compile the apk downloader, launcher, creating symlinks ( https://github.com/MCMrARM/mcpelauncher-linux/issues/76#issuecomment-295476059 ) and other hoops required

# Creating a desktop shortcut

If you attempt to create a launcher directly to 'mcpelauncher' it will fail to launch
but you can create a small script like this;

```
#!/bin/bash
cd `dirname $0`
./mcpelauncher
```
In the same directory and call it 'minecraft' and link to that.


- [ ] TODO: Describe update procedure
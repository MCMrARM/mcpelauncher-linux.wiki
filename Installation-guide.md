**This document is entirely too busy and should be split up into smaller pages for easier maintenance**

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

sudo apt install git cmake  zlib1g-dev:i386 libncurses5-dev:i386 libgles2-mesa-dev gcc-multilib g++-multilib zlib1g-dev:i386 libx11-dev linux-libc-dev:i386 uuid-dev:i386 libpng-dev:i386 libx11-dev:i386 libxext6:i386 
```
( README.md has a bug where libx11-dev:i386 is mentioned twice instead of libx11-dev )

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
sudo apt install libmirclient-dev:i386 libmircommon-dev:i386 libxkbcommon-dev:i386 libmirclient-dev:i386 libwayland-dev:i386 libwayland-egl1-mesa:i386 libegl1-mesa-drivers libegl1-mesa-dev:i386 libegl1-mesa:i386 libgles2-mesa-dev:i386 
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


# Getting the Launcher source


```
git clone https://github.com/MCMrARM/mcpelauncher-linux.git 
cd mcpelauncher-linux
cmake .
make
```
_NOTE: if you are using nvidia's proprietary drivers you may need to create some symbolic links in order for EGL/GLES to be detected see here [#76 - comment](https://github.com/MCMrARM/mcpelauncher-linux/issues/76#issuecomment-295476059)_

_NOTE: on my vagrant test box using mesa cmake complained about missing EGL, but the compile was successfull_



### Copying the compiled files

If you want you can keep the files where they are now, but chances are you will want to recompile later and still keep a working copy of the launcher.

The files and dirs that you need to copy to a new directory are;
* libs/
* extract.sh
* mcpelauncher
* LICENSE

You don't need the LICENSE to run but the GPL requires that it be included if you distribute the files.

now copy the APK you aquired earlier to this dir and run the extract.sh script ( `./extract.sh _filename.apk_` ) if all goes well you should be able to launch minecraft next.
I recommend you do this from a terminal window the first few times incase you run into errors and need to provide the debug output.


## Bugs and work arounds

### illegal hardware instruction
Your cpu may be too old, try using the lib from [#94](https://github.com/MCMrARM/mcpelauncher-linux/issues/94)

### No audio
it has been suggested that installing "pulseaudio:i386" fixes this issue ( source [#132 - comment](https://github.com/MCMrARM/mcpelauncher-linux/issues/132#issuecomment-314865795)

# Usefull tips and tricks


## Creating a desktop shortcut

If you attempt to create a launcher directly to 'mcpelauncher' it will fail to launch
but you can create a small script like this;

```
#!/bin/bash
cd `dirname $0`
./mcpelauncher
```
In the same directory and call it 'minecraft' and link to that.

## Changing skin

Changing skins require manually editing a file.
Navigate to the subfolder `data/user/minecraftpe` ( this wont exist untill you've run the launcher once )
and put your skin as custom.png in this folder.
Now edit the options file ( `options.txt` ) using your favorite editor 

Find the lines;

```
game_skintypefull:Standard_Alex
game_lastcustomskinnew:
```

and change them to 

```
game_skintypefull:Standard_Custom
game_lastcustomskinnew:Standard_Custom
```
_NOTE:This seems to always use the Steve model - I've no idea how to get it to use the Alex model_

## Bypass xbox signin

There are some reports that people can't close the xbox popup as the game crashes.
You can have it not be shown by editing the `options.txt` file 
Like this:
```
game_haseverloggedintoxbl:0
game_haschosennottosignintoxbl:1
```
(find the similar lines and alter the numbers)

## Updating to a new version of minecraft

There is little reason to first delete the old files, but if you feel you must, this will do that;

```
rm -fr assets
rm libs/libminecraftpe.so
```

Now simply put the new apk in the launcher dir and once again run `./extract.sh _filename.apk_`

be sure to use the correct apk version.

This can also be used to go back to an older version of minecraft - as always back up your world first!

## Backing up worlds

Your worlds lives in `data/current/games/com.mojang/minecraftWorlds`

Each world has it's own folder the folder names are random you see the world name in the file named 'levelname.txt' inside each folder.

either zip or copy them else were to create a backup, later you can restore you backup by replacing the folder.

## Export world ( .mcworld )
Zip the contents of a world folder ( not the folder it self ) and rename the resulting file as 'yourworldname.mcworld'

Now you can share your world with other devices.

## Import a .mcworld
Surprisingly the import world file browser works perfectly;
![Import button](http://i.imgur.com/sV8TgpQ.png)

## Fullscreen

press F11 to switch between fullscreen and windowed mode - the client will remember what state it was in last and launch in the same next time.

## Known bugs

- you can't log into xbox live
- changing skins via the UI will crash the game
- changing resolution will mess up the UI size. Go to  settings > video  and pull the "gui scale" slide back and forth to fix this ( untill next resolution change )

the gui scale can also be specified at launch using the `--scale #` parameter where # is an integer (?), some experimentation may be required to find a number that suits you ( --scale 3 works for 4k fullscreen )

## Submitting a bug

If you think you found a bug then please, first search and if noting comes up be sure to include;
- Minecraft version & complete APK name 
- Launcher source branch
- Cpu make/model
- Gfx make/model
- Driver version
- Linux distribution 

It may not be needed, but it speeds up the debugging process not having to ask for these details.

- [ ] TODO: Describe update procedure

# Testing procedure

The procedure outlined here has been tested using this vagrant box;

`vagrant init boxcutter/ubuntu1604-desktop`

as well as a physical Linux Mint 18 box, with an i5 and a gtx 970
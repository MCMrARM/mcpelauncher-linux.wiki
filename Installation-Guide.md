_**Note**: This is a work in progress, so feel free to edit with helpful tips - but be sure to note if the tip is for everybody or only for a specific piece of hardware or distro_


## [Preparation and required packages](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Pre-Requisites-For-Installation)

# Obtaining a valid APK
you will need a x86 apk - the easiest way is to use the [Google Play API tool](https://github.com/MCMrARM/Google-Play-API) 


```
git clone https://github.com/MCMrARM/Google-Play-API.git
cd Google-Play-API
cmake .
make
./gplaydl -tos -a com.mojang.minecraftpe
```

### For Ubuntu 16.04 users;

You can get a recent enough cmake with out breaking your system by doing a local compile of it;

```
wget "https://cmake.org/files/v3.7/cmake-3.7.1.tar.gz"
tar xvzf cmake-3.7.1.tar.gz 
cd cmake-3.7.1/
./bootstrap 
make

```

Now go to where ever you cloned Goole-Play-API, and type

```
(path to where you extracted cmake)/bin/cmake .
make

```

and that compiles & links.


# Getting the Launcher source


```
git clone https://github.com/MCMrARM/mcpelauncher-linux.git 
cd mcpelauncher-linux
cmake .
make
```
_NOTE: if you are using nvidia's proprietary drivers you may need to create some symbolic links in order for EGL/GLES to be detected see here [#76 - comment](https://github.com/MCMrARM/mcpelauncher-linux/issues/76#issuecomment-295476059)_

_NOTE: On my vagrant test box using mesa, cmake complained about missing EGL, but the compile was successful_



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

### Illegal hardware instruction
If receiving this error, your hardware may be too old. Try using these [libraries](http://mrarm.io/download/mcpelauncher_libs_amd.zip). Extract them into the /libs folder of your mcpe-launcher installation. (Taken from [#94](https://github.com/MCMrARM/mcpelauncher-linux/issues/94)).

### No audio
It has been suggested that installing `pulseaudio:i386` fixes this issue, as stated in [#132](https://github.com/MCMrARM/mcpelauncher-linux/issues/132#issuecomment-314865795).

### Changing resolution changes the UI size
Go to  settings > video  and pull the "GUI scale" slider back and forth to fix this (until next resolution change).
 
The GUI scale can also be specified at launch using the `--scale #` parameter where # is an integer (?); some experimentation may be required to find a number that suits you (--scale 3 works for 4k fullscreen).


# Useful tips and tricks


## Creating a desktop shortcut

If you attempt to create a launcher directly to 'mcpelauncher', it will fail to launch
but you can create a small script like this;

```
#!/bin/bash
cd `dirname $0`
./mcpelauncher
```
In the same directory and call it 'Minecraft' and link to that.

## Changing your skin

Changing skins requires manually editing a file.
Navigate to the sub-folder `/data/user/minecraftpe` (This wont exist until you've run the launcher at least once.)
and put your skin as custom.png in this folder.
Now edit the options file (`options.txt`) using your favorite editor 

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
_NOTE: This seems to always use the Steve model - It's currently unknown how to use the Alex model_

## Bypass Xbox Live sign-in

There are some reports that people can't close the Xbox Live popup, as the game crashes upon attempting.
You can have it not be shown by editing the `options.txt` file 
Like this:
```
game_haseverloggedintoxbl:0
game_haschosennottosignintoxbl:1
```
(Find the similar lines and alter the numbers.)

## Updating to a new version of minecraft

There is little reason to first delete the old files, but if you feel you must, this will do that;

```
rm -fr assets
rm libs/libminecraftpe.so
```

Now simply put the new apk in the launcher directory and once again run `./extract.sh _filename.apk_`

Be sure to use the correct apk version.

This can also be used to go back to an older version of minecraft - as always back up your world first!

## Backing up worlds

Your worlds are located in `/data/current/games/com.mojang/minecraftWorlds`.

Each world has it's own folder the folder names are random you see the world name in the file named 'levelname.txt' inside each folder.

Either zip or copy them elsewhere to create a backup, which you can later restore by replacing the folder with the contents of the zip archive.

## Export world ( .mcworld )
Zip the contents of a world folder ( not the folder it self ) and rename the resulting file as 'yourworldname.mcworld'

Now you can share your world with other devices.

## Import a .mcworld
Surprisingly the import world file browser works perfectly;
![Import button](http://i.imgur.com/sV8TgpQ.png)

## Fullscreen

press F11 to switch between fullscreen and windowed mode - the client will remember what state it was in last and launch in the same next time.

## Known bugs

- Inability log into xbox live
- Changing skins via the UI will crash the game

## Submitting a bug

If you think you found a bug then please, first search and if noting comes up be sure to include;
- Minecraft version & complete APK name 
- Launcher source branch
- CPU make/model
- GFX card make/model
- Driver version
- Linux distribution 

It may not be needed, but it speeds up the debugging process not having to ask for these details.

- [ ] TODO: Describe update procedure
- [ ] TODO: Add requirements for other major distros 

# Testing procedure

The procedure outlined here has been tested using this vagrant box;

`vagrant init boxcutter/ubuntu1604-desktop`

As well as a physical Linux Mint 18 box, with an i5 and a GTX 970.
## [Preparation and required packages](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Pre-Requisites-For-Installation)


# Getting the Launcher source


```
git clone https://github.com/MCMrARM/mcpelauncher-linux.git 
cd mcpelauncher-linux
cmake .
make
```
_NOTE: If you are using nvidia's proprietary drivers you may need to create some symbolic links in order for EGL/GLES to be detected see here [#76 - comment](https://github.com/MCMrARM/mcpelauncher-linux/issues/76#issuecomment-295476059)_

_NOTE: On my vagrant test box using mesa, cmake complained about missing EGL, but the compile was successful_



### Copying the compiled files

If you want you can keep the files where they are now, but chances are you will want to recompile later and still keep a working copy of the launcher.

The files and dirs that you need to copy to a new directory are;
* libs/
* extract.sh
* mcpelauncher
* LICENSE

You don't need the LICENSE to run but the GPL requires that it be included if you distribute the files.

Now copy the APK you aquired earlier to this directory and run the extract.sh script ( `./extract.sh _filename.apk_` ) and if all goes well, you should be able to launch Minecraft next.
I recommend you do this from a terminal window the first few times in case you run into errors and need to provide the debug output.

## [Bugs & Workarounds](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Bugs-&-Workarounds)

## [Useful tips and tricks](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Useful-Tips-&-Tricks)

## [Updating Minecraft](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Updating-Minecraft) 

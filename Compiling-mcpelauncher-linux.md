## [Don't skip the requirements section! Click here if you accidentally did it](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Pre-Requisites-For-Installation)

## Compiling

Simply run these commands and you are good to go.

```
$ git clone https://github.com/MCMrARM/mcpelauncher-linux # Get the source
$ cd mcpelauncher-linux
$ git submodule init && git submodule update # Get the gplaydl submodule
$ ./download_icon.sh
$ ./setup_bin_libs.sh
$ ./setup_cef.sh # This command must be issued only if you want to do a CEF build
$ mkdir build/ && cd build/
$ cmake ..
$ make -j$(nproc) # This will use all cores on your system
$ sudo make install # This will install mcpelauncher in your system
```

## Starting mcpelauncher-linux

If you installed mcpelauncher-linux in your system you can find it in your applications menu, under the Games section.

You can also start it by typing `mcpelauncher` in a terminal.


If you didn't install it in your system, change directory to your build directory, then run `./mcpelauncher` in a terminal.


That should do the job. If you have any issues, open an issue ticket and we'll be happy to help you!

[Bugs & Workarounds](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Bugs-&-Workarounds)

[Useful tips and tricks](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Useful-Tips-&-Tricks)

[Updating Minecraft](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Updating-Minecraft) 

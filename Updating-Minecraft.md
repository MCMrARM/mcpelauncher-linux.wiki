__NOTE: This applies ONLY to mcpelauncher when installed via `sudo make install`__

## Updating Minecraft version

If you have a complete build of mcpelauncher-linux, simply type `mcpelauncher setup` in your terminal, then follow the on-screen instructions

If you don't have a complete build of mcpelauncher-linux, you MUST have an updated x86 APK of Minecraft. Then type this command in your terminal:

```
$ mcpelauncher extract /path/to/apk.apk
```

## Updating mcpelauncher-linux

If you still have the source files, then delete everything in `<source files directory>/build` and type in a terminal __with the working directory set in the `build` folder__:
```
git pull # this pulls repo changes
git submodule update # this updates gplaydl as long as you are using it to make a complete build of mcpelauncher-linux
cmake ..
sudo make install
```

If you don't have the source files anymore, then you might want to follow the [installation guide](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Compiling).
# This is a legacy repository, go to [https://github.com/minecraft-linux/mcpelauncher-manifest/wiki](https://github.com/minecraft-linux/mcpelauncher-manifest/wiki)

# Table of Contents
- [No sound](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Bugs-%26-Workarounds#no-sound)
- [Changing resolution changes the UI size](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Bugs-%26-Workarounds#changing-resolution-changes-the-ui-size)
- [MCPE doesn't start (or lags, heavy lags) under nvidia-340 drivers or similar ones](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Bugs-%26-Workarounds#mcpe-doesnt-start-or-lags-heavy-lags-under-nvidia-340-drivers-or-similar-ones)

# No sound

If you can't hear anything in the game, chances are that FMOD isn't communicating with PulseAudio. To fix this, you should install the 32 bit Pulse library.

On Debian-based distributions, this can easily be done issuing this command:
```console
$ sudo apt install libpulse0:i386
```

# Changing resolution changes the UI size
Go to Settings > Video Settings and pull the "GUI scale" slider back and forth to fix this (until next resolution change).
 
The GUI scale can also be specified at launch using the `--scale` parameter; some experimentation may be required to find a number that suits you (`--scale 3` works for 4k fullscreen).

# MCPE doesn't start (or lags, heavy lags) under nvidia-340 drivers or similar ones

The best way to workaround this bug is to install mcpelauncher on your system using the command `sudo make install`, if you didn't do it yet, and then edit `/usr/local/share/mcpelauncher/bin/start_mcpelauncher.sh`

Find this line:
```
export LD_LIBRARY_PATH="${DIR}:${LD_LIBRARY_PATH}"
```

Replace it with this:
```
export LD_LIBRARY_PATH="${DIR}:/usr/lib32/nvidia-340:${LD_LIBRARY_PATH}" # replace 340 with your driver version if you have to
```

This tells LD to load your nVidia 32 bit libs instead of the MESA ones.
### No audio
It has been suggested that installing `pulseaudio:i386` fixes this issue, as stated in [#132](https://github.com/MCMrARM/mcpelauncher-linux/issues/132#issuecomment-314865795).

### Changing resolution changes the UI size
Go to  settings > video  and pull the "GUI scale" slider back and forth to fix this (until next resolution change).
 
The GUI scale can also be specified at launch using the `--scale #` parameter where # is an integer (?); some experimentation may be required to find a number that suits you (--scale 3 works for 4k fullscreen).

### MCPE doesn't start (or lags, heavy lags) under nvidia-340 drivers or similar ones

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
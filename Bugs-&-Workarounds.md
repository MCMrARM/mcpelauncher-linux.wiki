### Illegal hardware instruction
If receiving this error, your hardware may be too old. Try using these [libraries](http://mrarm.io/download/mcpelauncher_libs_amd.zip). Extract them into the /libs folder of your mcpe-launcher installation. (Taken from [#94](https://github.com/MCMrARM/mcpelauncher-linux/issues/94)).

### No audio
It has been suggested that installing `pulseaudio:i386` fixes this issue, as stated in [#132](https://github.com/MCMrARM/mcpelauncher-linux/issues/132#issuecomment-314865795).

### Changing resolution changes the UI size
Go to  settings > video  and pull the "GUI scale" slider back and forth to fix this (until next resolution change).
 
The GUI scale can also be specified at launch using the `--scale #` parameter where # is an integer (?); some experimentation may be required to find a number that suits you (--scale 3 works for 4k fullscreen).


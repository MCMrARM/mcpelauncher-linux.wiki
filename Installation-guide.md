_**Note**: this is a work in progress, feel free to edit with helpfull tips - but be sure to note if the tip is for everybody of only for a specific cpu/gfx card/distro_

# Obtaining a valid APK
you will need a x86 apk - the easiest way is to use the [Google Play downloader tool](https://github.com/MCMrARM/Google-Play-API) 

_please note that at the time of this writing the one linked in the readme of mcpelauncher-linux is the OLD defunct version!_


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
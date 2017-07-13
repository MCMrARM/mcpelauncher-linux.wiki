Make sure your system is up to date...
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

For mesa ( Intel and AMD GFX ) the listed packages are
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


## Installing an updated cmake (Ubuntu 16.04)  
You can get a recent enough cmake without breaking your system by doing a local compile of it;

```
wget "https://cmake.org/files/v3.7/cmake-3.7.1.tar.gz"
tar xvzf cmake-3.7.1.tar.gz 
cd cmake-3.7.1/
./bootstrap 
make

```

Now go to where ever you cloned Google-Play-API, and type

```
(path to where you extracted cmake)/bin/cmake .
make

```

and that compiles & links.

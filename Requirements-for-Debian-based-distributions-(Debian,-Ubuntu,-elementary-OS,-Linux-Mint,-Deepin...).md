## Installing the required dependencies

Firstly, you should make sure that your system is updated.
```console
$ sudo apt update && sudo apt upgrade
```

If your system is based on 64 bit architecture then you must add i386 architecture to dpkg
```console
$ sudo dpkg --add-architecture i386
$ sudo apt update
```

Now you can install the necessary packages to build mcpelauncher-linux. If you want a minimal build (No Xbox Live and no first time setup/Google Play APK download) do:
```console
$ sudo apt install git cmake gcc-multilib g++-multilib zlib1g-dev:i386 libx11-dev:i386 libzip-dev:i386 libpng-dev:i386 libcurl4-openssl-dev:i386 libssl-dev:i386 libgles2-mesa-dev:i386 libudev-dev:i386 libevdev-dev:i386
```

If you also want Xbox Live compatibility, then install those packages as well (CEF build):
```console
$ sudo apt install libgtk2.0-0:i386 libgtkglext1:i386 libasound2:i386 libnss3:i386 libxss1:i386 libgconf2-4:i386 libxtst6:i386 libudev1:i386
```

If you also want the ability to log in to Google Play and download the necessary APK from there at first launch, then install those packages as well (Google Play supported build):
```console
$ sudo apt install protobuf-compiler libprotobuf-dev:i386
```

In some systems installing those packages isn't enough; if you have issues with dependencies there are a few more ([source comment](https://github.com/MCMrARM/mcpelauncher-linux/issues/62#issuecomment-242860044))
```console
$ sudo apt install libmirclient-dev:i386 libmircommon-dev:i386 libxkbcommon-dev:i386 libmirclient-dev:i386 libwayland-dev:i386 libwayland-egl1-mesa:i386 libegl1-mesa-drivers libegl1-mesa-dev:i386 libegl1-mesa:i386 libgles2-mesa-dev:i386 
```

## Ubuntu 16.04 - Installing CMake 3.7.1
You can get a _recent enough_ cmake without breaking your system by doing a local compile of it.

```console
$ wget "https://cmake.org/files/v3.7/cmake-3.7.1.tar.gz"
$ tar xvzf cmake-3.7.1.tar.gz 
$ cd cmake-3.7.1/
$ ./bootstrap 
$ sudo make install
$ cd ..
$ rm -r ./cmake-3.7.1/ # we need to clean up
$ rm cmake-3.7.1.tar.gz
```

[Compiling](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Compiling)
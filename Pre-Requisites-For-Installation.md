## [Debian-based (Debian, Ubuntu, Mint)](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Requirements-For-Debian-Based-(Debian,-Ubuntu,-Mint))

## [Arch Linux](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Requirements-For-Arch-Linux) 

## [Redhat / CentOS](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Requirements-For-Redhat-&-CentOS)

## [Fedora](https://github.com/MCMrARM/mcpelauncher-linux/wiki/Requirements-For-Fedora)

# Obtaining a valid APK
You will need a x86 apk - the easiest way is to use the [Google Play API tool](https://github.com/MCMrARM/Google-Play-API) 


```
git clone https://github.com/MCMrARM/Google-Play-API.git
cd Google-Play-API
cmake .
make
./gplaydl -tos -a com.mojang.minecraftpe
```

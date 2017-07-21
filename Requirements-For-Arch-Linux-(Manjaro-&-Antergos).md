### Enable multilib & update
First, make sure you have the multilib repository enabled in your `pacman.conf`
>This isn't necessary for Manjaro users  

`sudo nano /etc/pacman.conf`  

Uncomment the multilib repository and then save (ctrl + x).

Next, make sure your system is up-to-date...  

`sudo pacman -Syu`

# Necessary packages
Now use this command to install the required packages
```
sudo pacman -S cmake gcc-multilib lib32-zlib lib32-ncurses gts libglvnd lib32-libglvnd multilib-devel lib32-libxext lib32-libx11 lib32-libpng lib32-util-linux lib32-glibc  
```
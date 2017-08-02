## Creating a desktop shortcut

If you attempt to create a launcher directly to 'mcpelauncher', it will fail to launch
but you can create a small script like this;

```
#!/bin/bash
cd `dirname $0`
./mcpelauncher
```
In the same directory and call it 'Minecraft' and link to that.

## Changing your skin

Changing skins requires manually editing a file.
Navigate to the sub-folder `/data/user/minecraftpe` (This wont exist until you've run the launcher at least once.)
and put your skin as custom.png in this folder.
Now edit the options file (`options.txt`) using your favorite editor 

Find the lines;

```
game_skintypefull:Standard_Alex
game_lastcustomskinnew:
```

and change them to these for the Steve model

```
game_skintypefull:Standard_Custom
game_lastcustomskinnew:Standard_Custom
```

or these for the Alex model

```
game_skintypefull:Standard_CustomSlim
game_lastcustomskinnew:Standard_CustomSlim
```

## Bypass Xbox Live sign-in

There are some reports that people can't close the Xbox Live popup, as the game crashes upon attempting.
You can have it not be shown by editing the `options.txt` file 
Like this:
```
game_haseverloggedintoxbl:0
game_haschosennottosignintoxbl:1
```
(Find the similar lines and alter the numbers.)

## Backing up worlds

Your worlds are located in `/data/current/games/com.mojang/minecraftWorlds`.

Each world has it's own folder the folder names are random you see the world name in the file named 'levelname.txt' inside each folder.

Either zip or copy them elsewhere to create a backup, which you can later restore by replacing the folder with the contents of the zip archive.

## Export world ( .mcworld )
Zip the contents of a world folder ( not the folder it self ) and rename the resulting file as 'yourworldname.mcworld'

Now you can share your world with other devices.

## Import a .mcworld
Surprisingly the import world file browser works perfectly;
![Import button](http://i.imgur.com/sV8TgpQ.png)

## Fullscreen

Press F11 to switch between fullscreen and windowed mode - the client will remember what state it was in last and launch in the same next time.

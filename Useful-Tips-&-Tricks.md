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

and change them to 

```
game_skintypefull:Standard_Custom
game_lastcustomskinnew:Standard_Custom
```
_NOTE: This seems to always use the Steve model - It's currently unknown how to use the Alex model_

## Bypass Xbox Live sign-in

There are some reports that people can't close the Xbox Live popup, as the game crashes upon attempting.
You can have it not be shown by editing the `options.txt` file 
Like this:
```
game_haseverloggedintoxbl:0
game_haschosennottosignintoxbl:1
```
(Find the similar lines and alter the numbers.)

The dedicated server is configurable using a server.properties file with a syntax similar to the one used in the desktop Minecraft (`key=value`).

## Supported Properties
- `level-dir` (recommended to set) - name of the world in games/com.mojang/minecraftWorlds. An empty name will cause the world to be saved directly in the root worlds directory and can cause issues with saving.
- `level-name` - name of the world
- `level-generator` - the world generator (0 - old, 1 - infinite, 2 - flat)
- `level-seed` - world seed
- `difficulty` - difficulty level (default: 0 - peaceful)
- `gamemode` - default gamemode (default 0 - survial)
- `force-gamemode` - whether the gamemode should be enforced for existing players on join (default: false)
- `motd` - Message of the Day, displayed on the server list (has to be set for the server to be shown on the LAN world list, default: empty)
- `server-port` - port (default: 19132)
- `max-players` - maximal player count on the server (default: 20)
- `online-mode` - specifies whether Xbox Live login is required to join the server (default: true)
- `view-distance` - maximal supported view distance (default: 22)
- `player-idle-timeout` - timeout in minutes after which players will be disconnected. Unlike the desktop edition, this value supports real numbers; (default: 0 - no timeout)

## Example
```
level-dir=world
level-name=My World
motd=§eMy Minecraft server
max-players=100
gamemode=1
online-mode=false
```
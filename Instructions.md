Each line under `run` tells the portal to do one thing. Copy the lines you need into a [portal file](https://github.com/TRUEC0DER/truePortals/wiki/Portal-presets). Keep the quotes around text with spaces.

## Send a message or show a title

```yaml
run:
  - 'message text:"<green>Welcome, %player_name%!"'
  - 'title title:"<gold>Market" subtitle:"<gray>Shops are open"'
```

`message` appears in chat. `title` appears on screen. You can use the title, the subtitle or both.

[Text colors](https://docs.papermc.io/adventure/minimessage/format/) · [Player names and other placeholders](https://github.com/TRUEC0DER/truePortals/wiki/Placeholders)

## Run a command

```yaml
run:
  - 'command line:"say %player_name% entered the market"'
  - 'command as:player line:"/tportals help"'
```

The console runs commands by default. Add `as:player` to run a command with the player’s permissions.

## Teleport a player

```yaml
run:
  - 'destination world:hub x:12.5 y:72 z:-8.5 yaw:90 pitch:0'
```

Only `x`, `y` and `z` are required. Omit `world` to stay in the current world. Omit `yaw` and `pitch` to keep the direction the player is facing.

`destination` replaces the usual trip. If the world is unavailable, the player stays where they are. Later actions still run.

## Show particles

```yaml
run:
  - 'particle type:END_ROD count:36'
  - 'particle type:FLAME world:world x:11 y:67 z:10.5'
```

The first line outlines a [custom portal](https://github.com/TRUEC0DER/truePortals/wiki/Region-portals). The second shows a flame at one spot. For Nether and End portals, always include `world`, `x`, `y` and `z`.

`count` accepts 1 to 256 particles. The default is 24 for an outline and 1 for a single spot.

## Block travel or skip later actions

| Use | What happens |
| --- | --- |
| `cancel` | Block travel or activation and skip the remaining actions. |
| `cancel-event` | Block travel or activation and continue with the next action. |
| `stop` | Skip the remaining actions without blocking travel or activation. |

`cancel` and `stop` also skip later groups in the same section. Place a warning message **before** `cancel` so the player sees it.
````

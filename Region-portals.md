## Turn a doorway into a portal

Create `plugins/truePortals/portal/gate.yml`. This example outlines a doorway with particles and greets each player who enters.

```yaml
type: REGION
region:
  world: world
  min: [10, 64, 10]
  max: [11, 66, 10]

tick-interval: 10

actions:
  on-tick:
    - id: outline
      run:
        - 'particle type:END_ROD count:36'

  on-enter:
    - id: welcome
      run:
        - 'message text:"<light_purple>Welcome, %player_name%!"'
```

1. Set `world` to your world’s name.
2. Enter the lowest and highest block coordinates as `[x, y, z]`. Both ends count. The example is 2 blocks wide, 3 high and 1 deep.
3. Run `/tportals reload` and walk through the doorway.

Only players can use this portal. They see the greeting once when they walk or teleport in. To see it again, they must leave and re-enter.

To teleport players, add a [destination](https://github.com/TRUEC0DER/truePortals/wiki/Instructions#teleport-a-player) below the message. Pick a safe spot outside the box.

## Timers and particles

`tick-interval` sets how often `on-tick` runs for this portal. At normal server speed, `10` means twice a second and `20` means once a second. The default is `20`.

- **Pause the timer** by setting `tick-interval: 0` and reloading. Entry still works. Your group settings stay saved.
- **Hide only the outline** with `/tportals group gate on-tick outline disable`.

The timer runs once per portal file, even on an empty server. Use particles or console commands here. Put messages and teleports under `on-enter`.
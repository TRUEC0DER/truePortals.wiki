A **preset** is a file that tells truePortals what to do. Edit `plugins/truePortals/portal/nether.yml` for all Nether portals or `end.yml` for all End portals. Keep one file per type.

## Change where a portal leads

1. Find `id: redirect` under `on-enter`.
2. Set `world`, `x`, `y` and `z` to a safe spot in a loaded world.
3. Set `enabled: true` for `redirect` and `enabled: false` for `deny-entry`.
4. Save the file and run `/tportals reload`.

Here’s an example for `nether.yml`. For `end.yml`, use `type: END`.

```yaml
type: NETHER
actions:
  on-enter:
    - id: deny-entry
      enabled: false
      run:
        - 'title title:"<red>Portal closed"'
        - 'cancel'

    - id: redirect
      enabled: true
      run:
        - 'destination world:hub x:12.5 y:72 z:-8.5'
```

A **group** is a list of actions you can switch on or off together. `id` names the group. `run` lists its [actions](https://github.com/TRUEC0DER/truePortals/wiki/Instructions). Groups are on unless you set `enabled: false`.

The plugin reads enabled groups from top to bottom. Turn on `deny-entry` and players see “Portal closed”. The `cancel` line stops travel and skips `redirect`. Turn `deny-entry` off to send players to the hub again.

## When should an action run?

| Section | When it runs |
| --- | --- |
| `on-activate` | Someone lights a Nether portal or tries to put an Eye of Ender into an empty frame. |
| `on-enter` | The game tries to teleport a player or entity, or a player enters a custom portal. |
| `on-tick` | At a [regular interval](https://github.com/TRUEC0DER/truePortals/wiki/Region-portals#timers-and-particles), even when the portal is empty. |

> Test with a regular player. Operators can usually enter closed portals and skip custom destinations.
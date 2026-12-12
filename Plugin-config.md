## Install

1. Stop your Paper server and put the truePortals `.jar` file in `plugins/`.
2. Start the server and run `/tportals info`. You should see `nether` and `end`.

## Choose a file

All files are in `plugins/truePortals/`.

| To change… | Edit |
| --- | --- |
| Plugin settings | `config.yml` |
| [Nether and End portals](https://github.com/TRUEC0DER/truePortals/wiki/Portal-presets) | `portal/nether.yml` or `portal/end.yml` |
| [A custom portal](https://github.com/TRUEC0DER/truePortals/wiki/Region-portals) | Create `portal/gate.yml` |
| [Command messages](https://github.com/TRUEC0DER/truePortals/wiki/Plugin-messages) | `messages/lang_en.yml` or `messages/lang_ru.yml` |

Save your changes and run `/tportals reload`. If the plugin reports an error, the previous settings stay active.

## config.yml

```yaml
locale: en          # en for English, ru for Russian
update:
  check: true       # Check for updates at startup
  auto: false       # Download updates for the next restart if checks are on
works:
  players: true     # Apply entry rules to players
  entities: true    # Apply Nether and End entry rules to mobs and items
```

Keep `works.players` set to `true` to [block portal travel](https://github.com/TRUEC0DER/truePortals/wiki/Plugin-commands-and-permissions). Setting it to `false` makes players skip entry rules.

**Upgrading?** The old `portals`, `activation` and `destinations` settings are ignored. In each portal file, use `deny-entry` to block travel, `deny-activate` to block activation and `redirect` to change the destination.
````
A placeholder such as `%player_name%` inserts the player’s name into a message, title, subtitle or command.

```yaml
run:
  - 'message text:"Welcome, %player_name%! You entered %portal_id%."'
```

When Alex enters the portal defined in `gate.yml`, the message reads **Welcome, Alex! You entered gate.**

| Placeholder | What it shows |
| --- | --- |
| `%player_name%` | Player name |
| `%player_uuid%` | Unique player ID |
| `%player_world%` | Current world |
| `%player_x%`, `%player_y%`, `%player_z%` | Current block coordinates |
| `%portal_id%` | File name without `.yml` |
| `%portal_type%` | `NETHER`, `THE_END` or `REGION` |
| `%portal_trigger%` | `on-activate`, `on-enter` or `on-tick` |

Timers have no player. In `on-tick` commands, use the three portal values at the bottom of the table.

These values work without extra plugins. If you use **PlaceholderAPI**, its placeholders also work when a player is present.
## Close or reopen portals

Use this command to block travel through existing Nether portals.

```text
/tportals group nether on-enter deny-entry enable
```

To reopen them, switch the restriction off.

```text
/tportals group nether on-enter deny-entry disable
```

Replace `nether` with `end` for End portals. To prevent players from lighting new Nether portals, turn on the separate `deny-activate` group.

```text
/tportals group nether on-activate deny-activate enable
```

Changes are saved immediately. Press Tab for suggestions. You can also use a group number from `/tportals info`. For example, `/tportals group end on-enter #1 toggle` switches the first group on or off.

## Commands

| Command | What it does | Permission |
| --- | --- | --- |
| `/tportals` | Show help | `trueportals.commands.help` |
| `/tportals info` | Show portals, groups and timers | `trueportals.commands.info` |
| `/tportals group` | Change a group | `trueportals.commands.group` |
| `/tportals reload` | Apply file changes | `trueportals.commands.reload` |

Operators have these permissions by default. `/trueportals` also works.

## Let a player ignore a rule

| Permission | What the player can skip |
| --- | --- |
| `trueportals.except.portal` | Entry restrictions on all portals |
| `trueportals.except.portal.nether` | Entry and activation restrictions for `nether.yml`. Replace `nether` with another file name without `.yml`. |
| `trueportals.except.destination` | Custom destinations on all portals |

A player who can ignore a restriction skips the whole group containing `cancel` or `cancel-event`, including its messages. `trueportals.except.destination` skips only `destination`.

**Testing as an operator?** Operators normally skip entry restrictions and custom destinations. Try a regular player account.
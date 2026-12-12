## Change the language

Set `locale: en` for English or `locale: ru` for Russian in `plugins/truePortals/config.yml`. Run `/tportals reload`.

## Edit command messages

Open `messages/lang_en.yml` or `messages/lang_ru.yml` inside `plugins/truePortals/`.

| To change… | Find |
| --- | --- |
| Help text | `command-help` |
| Group status labels | `preset-commands` |
| Layout of `/tportals info` | `preset-info` |
| Permission errors | `not-perms` |
| Reload confirmation | `reload.info` |

For example, to show “On” and “Off”, edit these two lines under `preset-commands`.

```yaml
preset-commands:
  enabled: '<#9BC8AD>On'
  disabled: '<red>Off'
```

Keep names like `%group%` and `%status%` intact. Save, run `/tportals reload` and check `/tportals info`.

## Edit a portal’s welcome message

Open the portal’s own `.yml` file in `portal/`. Change the text in [`message` or `title`](https://github.com/TRUEC0DER/truePortals/wiki/Instructions#send-a-message-or-show-a-title) and reload. These messages stay in the language you write them in.
````

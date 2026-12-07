SimpleScore stores its configuration inside the `plugins/SimpleScore/` directory across three YAML files, plus an optional custom translations file.

## Configuration Files

| File | Purpose | Default File | Guide |
| --- | --- | --- | --- |
| `config.yml` | Core plugin settings, language, and per-world scoreboards | [configs/main.yml](https://github.com/RuiPereiraDev/SimpleScore/blob/main/bukkit/src/main/resources/configs/main.yml) | Below |
| `scoreboards.yml` | Scoreboard layouts, titles, scores, lines, and animations | [configs/scoreboards.yml](https://github.com/RuiPereiraDev/SimpleScore/blob/main/bukkit/src/main/resources/configs/scoreboards.yml) | [Scoreboards](Scoreboards) |
| `conditions.yml` | Reusable permission, numeric, and string conditions | [configs/conditions.yml](https://github.com/RuiPereiraDev/SimpleScore/blob/main/bukkit/src/main/resources/configs/conditions.yml) | [Conditions](Conditions) |

## Main Configuration (`config.yml`)

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | Integer | `4` | Internal config format version. Do not modify this value. |
| `language` | String | `en` | Built-in language for plugin messages (`en` for English, `pt` for Portuguese) or a custom locale code. |
| `checkForUpdates` | Boolean | `true` | Automatically checks GitHub for newer releases on startup and when running `/sb version`. |
| `worlds` | Map | *(see below)* | Optional mapping of world-name regular expressions to default scoreboard names. |
| `taskUpdateTime` | Integer | `1` | How often the scoreboard update task runs, in ticks (`20` ticks = 1 second). Minimum value is `1`. |
| `scoreboardTaskAsync` | Boolean | `true` | Whether the main scoreboard update task runs asynchronously off the main server thread. |

> [!WARNING]
> Changing `taskUpdateTime` or `scoreboardTaskAsync` requires a **full server restart**. All other options in `config.yml`, `scoreboards.yml`, and `conditions.yml` can be applied live with `/sb reload`.

## World Scoreboards (`worlds`)

The optional `worlds` section defines which scoreboard is displayed by default in each world. Keys are compiled as **case-insensitive Java regular expressions** and matched against the world name:

* **Pattern order matters:** Patterns are checked from top to bottom, and the **first matching pattern** is used. Place more specific patterns above general fallbacks.
* **Anchor exact names:** Regex patterns perform a partial match unless anchored with `^` and `$` (for example, `'world'` also matches `'world_nether'`, whereas `'^world$'` matches only `'world'`).
* **Single or multiple scoreboards:** Each pattern maps to either a single scoreboard name or a list of scoreboard names. When multiple scoreboards are listed, SimpleScore displays the **first scoreboard in the list** whose `conditions` the player meets.

```yaml
worlds:
  # Exact match for two arena worlds
  '^(pvp_arena_1|pvp_arena_2)$': [ 'pvp' ]

  # Matches any world starting with 'survival_': tries 'survival' first, falls back to 'economy'
  '^survival_\w+$': [ 'survival', 'economy' ]

  # Exact match for the End world (single-string shorthand)
  '^world_the_end$': 'worldTheEnd'

  # Catch-all fallback for all remaining worlds
  '[\w\s\-]*': [ 'default' ]
```

> [!TIP]
> Need to test a world regex before adding it? Try [regex101.com](https://regex101.com) with the Java flavor enabled.

## Custom Translations

SimpleScore includes built-in translations for English (`en`) and Portuguese (`pt`). You can override any plugin message—or add your own language—using a `messages.properties` file inside `plugins/SimpleScore/`:

1. Copy the default [messages.properties](https://github.com/RuiPereiraDev/SimpleScore/blob/main/core/src/main/resources/lang/messages.properties) file into `plugins/SimpleScore/` (for a specific locale such as Spanish with `language: es`, name the file `messages_es.properties`).
2. Edit only the keys you want to change. Any omitted keys automatically fall back to the built-in bundle.
3. Run `/sb reload` (or restart your server) to apply your changes.

Translation files are read as **UTF-8** and support `&` color codes and `&#RRGGBB` hex colors (see [Formatting](Formatting)).

> [!NOTE]
> Messages that contain argument placeholders such as `{0}` or `{1}` are formatted with Java's `MessageFormat`, which requires doubling literal apostrophes (`''`). For example: `cmd.info.other.header=&7{0}''s &eInformation&8:`.

```properties
# Example plugins/SimpleScore/messages.properties override
prefix=&8[&bMyServer&8]
cmd.toggle.shown=&aYour scoreboard is now visible.
cmd.toggle.hidden=&cYour scoreboard is now hidden.
```

## Related Pages

* [Scoreboards](Scoreboards) — Define titles, scores, static/animated lines, and per-line conditions.
* [Conditions](Conditions) — Configure permission, numeric, and string checks.
* [Formatting](Formatting) — Style lines with legacy codes, hex colors, MiniMessage, and `hideNumber`.

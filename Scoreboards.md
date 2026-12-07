Scoreboards are defined in `plugins/SimpleScore/scoreboards.yml`. Each top-level key is a unique scoreboard name that can be referenced in `config.yml`, [WorldGuard](WorldGuard) region flags, `/sb force`, or the [Developer API](Developer-API).

View the complete default file on GitHub: [configs/scoreboards.yml](https://github.com/RuiPereiraDev/SimpleScore/blob/main/bukkit/src/main/resources/configs/scoreboards.yml).

## Scoreboard Attributes

Each scoreboard must specify at least `titles` and `scores`. All other attributes are optional:

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `titles` | Line / List | *Required* | Title line(s) for the scoreboard. Supports a single string, a list of strings (animated), or a list of line objects. |
| `scores` | Map or List | *Required* | The sidebar score entries displayed under the title. |
| `conditions` | String or List | `[]` | Condition name(s) from `conditions.yml` that the player must meet to see this scoreboard. |
| `defaultHideNumber` | Boolean | `false` | Default `hideNumber` value for all scores in this scoreboard (Minecraft `1.20.3+` only). |
| `defaultVisibleFor` | Integer | `20` | Default duration, in ticks (`20` ticks = 1 second), each animated frame stays visible. Minimum `1`. |
| `defaultRenderEvery` | Integer | `10` | Default interval, in ticks, between placeholder re-evaluations for lines and frames. Minimum `1`. |

## Defining Scores (`scores`)

Minecraft displays sidebar entries sorted by their numeric score from **highest at the top** to **lowest at the bottom**. SimpleScore supports two formats for `scores`:

### Map Format (Simple)

Use the numeric score value directly as the YAML key. Each key maps to either a line shorthand or a score object with `lines`, optional `hideNumber`, and optional `conditions`:

```yaml
scores:
  3: '&7&m------------------'
  2: ' &bName: &f%player_name%'
  1:
    lines: ' &bHealth: &f%player_health%'
    hideNumber: false
    conditions: [ '!inCreativeMode' ]
  0: '&7&m------------------'
```

### List Format (Flexible)

Use a YAML list of score objects when you need **duplicate score numbers** (common when `defaultHideNumber: true`) or **dynamic placeholder scores**:

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `score` | Integer or String | *Required* | Numeric score value, or a placeholder that resolves to an integer (for example, `'%player_health%'`). If it cannot be parsed as an integer, the score is skipped. |
| `lines` | Line / List | *Required* | A single line shorthand, a list of frame strings, or a list of conditional line objects. |
| `conditions` | String or List | `[]` | Condition name(s) required for the player to see this score entry. |
| `hideNumber` | Boolean | `defaultHideNumber` | Whether to hide the right-side number for this score entry (Minecraft `1.20.3+` only). |

```yaml
scores:
  - score: 0
    lines: ''
    hideNumber: true
  - score: '%player_health%'
    conditions: [ '!inCreativeMode' ]
    lines: ' &cHP: &f%player_health%&7/&f%player_maxhealth%'
  - score: 0
    lines: ' &eplay.example.com'
```

## Scoreboard Line Types

Every `titles` entry and score `lines` entry resolves to one of three line types:

### Blank Line

Displays an empty row on the scoreboard with zero placeholder rendering cost.

* **Shorthand:** `''`
* **Object form:** `{ text: '', conditions: [ '...' ] }`

### Static Line

Displays fixed text (with optional placeholders) that refreshes every `renderEvery` ticks.

* **Shorthand:** `'&bPing: &f%player_ping%ms'`
* **Object form:**
  ```yaml
  text: '&bPing: &f%player_ping%ms'
  renderEvery: 20
  conditions: [ 'hasPermission' ]
  ```

### Animated Line

Cycles through a sequence of `frames`. Each frame displays for `visibleFor` ticks and re-renders placeholders every `renderEvery` ticks.

* **String-list shorthand** (all frames use `defaultVisibleFor` and `defaultRenderEvery`):
  ```yaml
  titles:
    - '&eFrame 1'
    - '&6Frame 2'
  ```
* **Object form** (supports `conditions` and per-frame timings):
  ```yaml
  - conditions: [ 'isLowHealth' ]
    frames:
      - text: '&7You are not in Creative Mode'
        visibleFor: 5
      - text: '&cYou are not in Creative Mode'
        visibleFor: 5
  ```

> [!IMPORTANT]
> **String List vs. Conditional Lines:** When `titles` or `lines` is a YAML list:
> * A list containing **only plain strings** is parsed as a **single animated line** (each string becomes a frame).
> * A list containing **at least one object** (with `text`, `frames`, `conditions`, etc.) is parsed as **conditional candidate lines** evaluated top-to-bottom—SimpleScore displays the **first line** whose conditions pass.

## Key Concepts

* **Minecraft Ticks:** `20` ticks = 1 second. For example, `visibleFor: 60` displays a frame for 3 seconds.
* **Condition Logic & Negation:** Every `conditions` list uses **AND** logic (all listed conditions must pass). Prefix any condition name with `!` to negate it (for example, `'!inCreativeMode'`). See [Conditions](Conditions) for all condition types.
* **Performance (`renderEvery`):** Controls how frequently SimpleScore re-evaluates placeholders on a visible line or frame. Lower values update faster at higher CPU cost; higher values such as `20` ticks (1 second) are ideal for stats like ping or online player count.

> [!TIP]
> You do not need to duplicate lines inside a scoreboard just to create a blank spacer when using `scores` in list format with `defaultHideNumber: true`—empty strings (`''`) are safely tracked as distinct `BlankLine` entries.

## Examples

### Simple Scoreboard

```yaml
default:
  titles: '&#54DAF4&lᴍ&#54CCED&lʏ&#54BEE6&lꜱ&#54B1DF&lᴇ&#54A3D8&lʀ&#5495D2&lᴠ&#5487CB&lᴇ&#547AC4&lʀ'
  scores:
    10: '&7&m●                        ●'
    9:  '  &9&lᴘʟᴀʏᴇʀ'
    8:  '    &7▪ &bɴᴀᴍᴇ &f%player_name%'
    7:  '    &7▪ &bʜᴇᴀʟᴛʜ &f%player_health%&7/&f%player_maxhealth%'
    6:  '    &7▪ &bʟᴇᴠᴇʟ &f%player_level%'
    5:  ''
    4:  '  &9&lꜱᴇʀᴠᴇʀ'
    3:  '    &7▪ &bʟᴀᴛᴇɴᴄʏ &f%player_ping%ms'
    2:  '    &7▪ &bᴏɴʟɪɴᴇ &f%server_online%&7/&f%server_maxplayers%'
    1:  '&7&m●                        ●'
    0:  '     &7&oplay.example.com     '
  defaultHideNumber: true
  defaultRenderEvery: 20
  conditions: [ ]
```

<details>
<summary>Complete Conditional & Animated Scoreboard Example</summary>

```yaml
worldTheEnd:
  titles:
    # Shown first if the player is not in creative mode and has low health
    - conditions: [ '!inCreativeMode', 'isLowHealth' ]
      text: '&c&l&oLow on Health'
    # Otherwise falls back to this animated title
    - frames:
        - text: '&eVisible for 20 ticks / 1 second'
          visibleFor: 20
        - text: '&aVisible for 60 ticks / 3 seconds'
          visibleFor: 60
  scores:
    - score: 100
      lines: ''
      hideNumber: true
    - conditions: [ 'inCreativeMode' ]
      score: 1
      lines: '&7You are in Creative Mode'
    - conditions: [ '!inCreativeMode' ]
      score: '%player_health%'
      lines:
        - conditions: [ 'isLowHealth' ]
          frames:
            - text: '&7You are not in Creative Mode'
              visibleFor: 5
            - text: '&cYou are not in Creative Mode'
              visibleFor: 5
        - '&7You are not in Creative Mode'
    - score: 0
      lines: ''
      hideNumber: true
  defaultHideNumber: false
  conditions: [ ]
```

</details>

<details>
<summary>Rotating Layout Scoreboard Example (Multi-Page)</summary>

```yaml
pvp:
  titles:
    - 'PvP Scoreboard'
    - 'Leaderboard'
  scores:
    - score: 0
      lines: ''
    - score: 0
      lines:
        - 'Player Stats:'
        - 'Top Player 1'
    - score: 0
      lines:
        - '  Kills: %player_kills%'
        - 'Top Player 2'
    - score: 0
      lines:
        - '  Deaths: %player_deaths%'
        - 'Top Player 3'
    - score: 0
      lines: ''
  defaultHideNumber: true
  # Switch every 200 ticks (10 seconds)
  defaultVisibleFor: 200
  defaultRenderEvery: 20
  conditions: [ ]
```

</details>

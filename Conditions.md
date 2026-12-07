Conditions are defined in `plugins/SimpleScore/conditions.yml` and let you control who sees a scoreboard, score, or individual line based on permissions, numbers, or placeholder text.

View the complete default file on GitHub: [configs/conditions.yml](https://github.com/RuiPereiraDev/SimpleScore/blob/main/bukkit/src/main/resources/configs/conditions.yml).

## How Conditions Work

Each top-level key in `conditions.yml` defines a named condition with a `type` (case-insensitive) and its required attributes. You then reference condition names in [Scoreboards](Scoreboards) under `conditions`:

* **AND logic:** When multiple conditions are listed on a scoreboard, score, or line, **all** of them must pass.
* **Negation:** Prefix any condition name with `!` in `scoreboards.yml` to invert its result (for example, `'!inCreativeMode'`).
* **Shorthand:** You can specify either a single string (`conditions: 'isLowHealth'`) or a list (`conditions: [ '!inCreativeMode', 'isLowHealth' ]`).

## Condition Types

| Type | Category | Purpose |
| --- | --- | --- |
| `HasPermission` | Permission | Checks whether the player has a Bukkit permission node |
| `GreaterThan` | Numeric / Ordered | Checks whether `input` is greater than (or equal to) `value` |
| `LessThan` | Numeric / Ordered | Checks whether `input` is less than (or equal to) `value` |
| `Equals` | String | Checks whether `input` equals `value` |
| `Contains` | String | Checks whether `input` contains `value` |
| `StartsWith` | String | Checks whether `input` starts with `value` |
| `EndsWith` | String | Checks whether `input` ends with `value` |

### Permission (`HasPermission`)

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `permission` | String | *Required* | The permission node to check. |
| `parsePermission` | Boolean | `false` | Whether placeholders in `permission` are resolved before checking. |

```yaml
hasVipPermission:
  type: HasPermission
  permission: 'simplescore.vip'

hasWorldPermission:
  type: HasPermission
  permission: 'simplescore.world.%player_world%'
  parsePermission: true
```

> [!NOTE]
> If [LuckPerms](https://modrinth.com/plugin/luckperms) is installed, SimpleScore listens for permission updates and automatically recalculates players' world and [WorldGuard](WorldGuard) region scoreboards without requiring them to rejoin.

### Numeric & Ordered Comparisons (`GreaterThan`, `LessThan`)

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `input` | String | *Required* | Left-hand value or placeholder to compare. |
| `value` | String | *Required* | Right-hand value or placeholder to compare against. |
| `parseInput` | Boolean | `true` | Whether placeholders in `input` are resolved before comparing. |
| `parseValue` | Boolean | `false` | Whether placeholders in `value` are resolved before comparing. |
| `orEqual` | Boolean | `false` | If `true`, turns the comparison into `>=` (`GreaterThan`) or `<=` (`LessThan`). |

When both sides parse as numbers (`Double`), SimpleScore compares them numerically; otherwise it falls back to lexicographical string comparison.

```yaml
isLowHealth:
  type: LessThan
  input: '%player_health%'
  value: 10

hasAtLeastTenLevels:
  type: GreaterThan
  input: '%player_level%'
  value: 10
  orEqual: true
```

### String Comparisons (`Equals`, `Contains`, `StartsWith`, `EndsWith`)

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `input` | String | *Required* | Text or placeholder to inspect. |
| `value` | String | *Required* | Text or placeholder to match against. |
| `parseInput` | Boolean | `true` | Whether placeholders in `input` are resolved before comparing. |
| `parseValue` | Boolean | `false` | Whether placeholders in `value` are resolved before comparing. |
| `ignoreCase` | Boolean | `false` | If `true`, performs a case-insensitive comparison. |

```yaml
inCreativeMode:
  type: Equals
  input: '%player_gamemode%'
  value: 'creative'
  ignoreCase: true

inNetherOrEnd:
  type: StartsWith
  input: '%player_world%'
  value: 'world_'
  ignoreCase: true
```

## Using Conditions in `scoreboards.yml`

```yaml
vip_lobby:
  # Visible only to players with the 'hasVipPermission' condition
  conditions: [ 'hasVipPermission' ]
  titles: '&6&lVIP Lobby'
  scores:
    3:
      lines: '&cLow health warning!'
      conditions: [ '!inCreativeMode', 'isLowHealth' ]
    2:
      lines:
        - conditions: [ 'inCreativeMode' ]
          text: '&aCreative Mode'
        - '&7Survival Mode'
    1: '&7Online: &f%server_online%'
```

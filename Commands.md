Manage SimpleScore in-game or from the server console using `/simplescore` or its shorthand alias `/sb`.

All subcommands support tab completion for subcommand names, online visible players, configured scoreboard names, `on`/`off`, and `none`.

* `<argument>` — Required argument
* `[argument]` — Optional argument
* `a|b` — Choose one of the listed options

## Commands

| Command (Player / Admin) | Console Usage | Description | Permission |
| --- | --- | --- | --- |
| `/sb help` | `/sb help` | Lists all subcommands you have permission to run | `simplescore.cmd.help` |
| `/sb reload` | `/sb reload` | Reloads configs, translations, and online player scoreboards | `simplescore.cmd.reload` |
| `/sb version` | `/sb version` | Shows the current version and checks for updates | `simplescore.cmd.version` |
| `/sb info [player]` | `/sb info <player>` | Displays active scoreboard, provider, priority, and hide state | `simplescore.cmd.info` |
| `/sb toggle [on\|off\|player [on\|off]]` | `/sb toggle <player> [on\|off]` | Shows, hides, or toggles scoreboard visibility | `simplescore.cmd.toggle` |
| `/sb force <scoreboard\|none\|player <scoreboard\|none>>` | `/sb force <player> <scoreboard\|none>` | Forces a specific scoreboard (or clears it with `none`) | `simplescore.cmd.force` |

### Command Notes & Examples

* **`/sb reload`:** Reloads `config.yml`, `scoreboards.yml`, `conditions.yml`, and translation files live, then refreshes all online players while preserving valid forced scoreboards. Note that `taskUpdateTime` and `scoreboardTaskAsync` in `config.yml` require a full server restart.
* **`/sb info [player]`:** Useful for diagnosing why a scoreboard is visible, overridden, or hidden. Sample output:
  ```text
  [SimpleScore] Player Information:
  - Scoreboard: default
    - Provider: SimpleScore/world
    - Priority: Low
  - IsHidden: false
  ```
  When hidden by one or more providers, `IsHidden` is `true` and an additional `HiddenBy` line lists the hiding providers.
* **`/sb toggle`:** Uses SimpleScore's own provider hide lock, meaning it coexists cleanly with other plugins hiding the scoreboard via the [Developer API](Developer-API). Toggle state is **per-session** and resets when the player disconnects or the server restarts.
* **`/sb force`:** Assigns the named scoreboard at `Priority.Highest`, overriding world (`Low`) and [WorldGuard](WorldGuard) region (`Normal`) scoreboards. Pass `none` (for example, `/sb force none` or `/sb force Steve none`) to clear the forced scoreboard. Forced scoreboards are **per-session**, and the scoreboard's own `conditions` are still evaluated at render time.
* **`/sb version`:** Prints the running plugin version and, when `checkForUpdates: true` in `config.yml`, asynchronously checks GitHub for newer releases.

## Permissions

| Permission | Default | Description | Inherits / Grants |
| --- | --- | --- | --- |
| `simplescore.*` | `op` | Grants all SimpleScore permissions | Grants `simplescore.cmd.*` |
| `simplescore.cmd.*` | `op` | Grants access to all SimpleScore commands | Grants all `simplescore.cmd.*` subcommands |
| `simplescore.cmd.help` | `true` | Allows running `/sb help` | — |
| `simplescore.cmd.reload` | `op` | Allows running `/sb reload` | — |
| `simplescore.cmd.version` | `op` | Allows running `/sb version` | — |
| `simplescore.cmd.info` | `op` | Allows viewing your own scoreboard info | — |
| `simplescore.cmd.info.other` | `op` | Allows viewing other players' scoreboard info | Grants `simplescore.cmd.info` |
| `simplescore.cmd.toggle` | `op` | Allows toggling your own scoreboard | — |
| `simplescore.cmd.toggle.other` | `op` | Allows toggling other players' scoreboards | Grants `simplescore.cmd.toggle` |
| `simplescore.cmd.force` | `op` | Allows forcing a scoreboard for yourself | — |
| `simplescore.cmd.force.other` | `op` | Allows forcing a scoreboard for other players | Grants `simplescore.cmd.force` |

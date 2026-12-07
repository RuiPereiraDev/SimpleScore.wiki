SimpleScore integrates automatically with [WorldGuard](https://modrinth.com/plugin/worldguard) (**v6 and v7**) and registers a custom `scoreboard` region flag on load.

## Setting Region Scoreboards

Set the `scoreboard` flag on any WorldGuard region to the name of a scoreboard defined in `scoreboards.yml`:

```text
/rg flag spawn scoreboard default
```

You can list multiple scoreboards separated by commas. SimpleScore displays the **first scoreboard in the list** whose [Conditions](Conditions) the player meets:

```text
/rg flag spawn scoreboard worldTheEnd,default
```

To remove the flag and revert to the world's default scoreboard, run the command with no scoreboard value:

```text
/rg flag spawn scoreboard
```

## Priority & Hiding Behavior

SimpleScore evaluates scoreboard sources using [Priority](Developer-API#priority) levels:

1. **World scoreboard (`config.yml`):** `Priority.Low`
2. **WorldGuard region (`scoreboard` flag):** `Priority.Normal`
3. **Forced scoreboard (`/sb force`):** `Priority.Highest`

While a player is inside a region with the `scoreboard` flag set, the region entry overrides the `config.yml` world scoreboard (while still yielding to `/sb force` or higher-priority [Developer API](Developer-API) entries).

> [!TIP]
> **Hiding the scoreboard inside a region:** Because an active `scoreboard` flag registers at `Priority.Normal`, setting the flag to a non-existent name (such as `/rg flag spawn scoreboard none`)—or listing scoreboards whose conditions the player does not meet—explicitly masks the lower-priority world scoreboard while the player is inside that region.

If [LuckPerms](https://modrinth.com/plugin/luckperms) is installed, permission changes automatically re-evaluate a player's region scoreboards in real time.

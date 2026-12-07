Placeholders let you display live player and server data in scoreboard titles, lines, dynamic `score` values, and [Conditions](Conditions).

> [!NOTE]
> By default, placeholders are evaluated **asynchronously**. If a third-party placeholder interacts with a plugin that is not thread-safe, set `scoreboardTaskAsync: false` in `config.yml` and restart your server.

## PlaceholderAPI Integration

SimpleScore hooks into [PlaceholderAPI](https://modrinth.com/plugin/placeholderapi) automatically when installed, allowing you to use thousands of community placeholders in real time. Browse available placeholders on the [PlaceholderAPI Placeholder List](https://wiki.placeholderapi.com/users/placeholder-list/).

When PlaceholderAPI is installed, external placeholders are resolved **before** SimpleScore's built-in placeholders.

> [!TIP]
> Looking to style placeholders with `<gradient>` or `<rainbow>` tags? See [MiniMessage (Paper & Folia)](Formatting#minimessage-paper--folia) on the [Formatting](Formatting) page.

## Built-in Placeholders

If you do not need PlaceholderAPI, SimpleScore includes 15 built-in placeholders (matched case-insensitively):

| Placeholder | Description |
| --- | --- |
| `%player_name%` | The player's username |
| `%player_displayname%` | The player's current display name |
| `%player_uuid%` | The player's Unique ID (UUID) |
| `%player_level%` | The player's current XP level |
| `%player_gamemode%` | The player's current GameMode (`Survival`, `Creative`, `Adventure`, `Spectator`) |
| `%player_health%` | The player's health rounded to the nearest integer |
| `%player_maxhealth%` | The player's maximum health rounded to the nearest integer |
| `%player_hearts%` | The player's health displayed as a 10-heart `&c`/`&0` `❤` bar |
| `%player_ping%` | The player's current latency in milliseconds |
| `%player_kills%` | The player's total player-kill count |
| `%player_deaths%` | The player's total death count |
| `%player_world%` | The name of the world the player is currently in |
| `%player_world_online%` | The number of online players in the same world as the player |
| `%server_online%` | The total number of players online on the server |
| `%server_maxplayers%` | The server's maximum player capacity |

## SimpleScore Placeholders (PlaceholderAPI Expansion)

When [PlaceholderAPI](https://modrinth.com/plugin/placeholderapi) is installed, SimpleScore automatically registers its own expansion (no eCloud download required) exposing the following placeholders for use in other plugins:

| Placeholder | Description |
| --- | --- |
| `%simplescore_scoreboard%` | Name of the player's currently active scoreboard, or `none` if none is assigned |
| `%simplescore_isHidden%` | `true` if the player's scoreboard is currently hidden by any provider (such as `/sb toggle`), otherwise `false` |

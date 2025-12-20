## Placeholders

> [!NOTE]
> By default, placeholders are processed **asynchronously**. Some placeholders may not work as expected if they interact with plugins that aren't thread-safe. You can toggle this via the `scoreboardTaskAsync` option in the main configuration file.

SimpleScore fully supports [PlaceholderAPI](https://modrinth.com/plugin/placeholderapi), allowing you to retrieve and display information from thousands of other plugins in real time or create a set of conditions that players must meet to see a particular scoreboard.
You can find a list of placeholders [here](https://wiki.placeholderapi.com/users/placeholder-list/).

It also supports [MiniMessage](https://docs.papermc.io/adventure/minimessage/format/) on modern versions of [Paper](https://papermc.io/software/paper) and [Folia](https://papermc.io/software/folia) that come with [Adventure](https://docs.papermc.io/adventure/).

### Built-in Placeholders

If you prefer to keep things light, SimpleScore includes several internal placeholders:
| Placeholder                | Description                                                    |
| ---------------------------| ---------------------------------------------------------------|
| `%player_name%`            | The player's username.                                         |
| `%player_displayname%`     | The player's current display name.                             |
| `%player_uuid%`            | The player's Unique ID (UUID).                                 |
| `%player_level%`           | The player's current XP level.                                 |
| `%player_gamemode%`        | The player's GameMode (Creative, Survival, etc.).              |
| `%player_health%`          | The player's health rounded to the nearest integer.            |
| `%player_maxhealth%`       | The player's maximum health rounded to the nearest integer.    |
| `%player_hearts%`          | The player's health displayed using the "❤" symbol.           |
| `%player_ping%`            | The player's current ping in milliseconds.                     |
| `%player_kills%`           | The player's total kills count.                                |
| `%player_deaths%`          | The player's total deaths count.                               |
| `%player_world%`           | The name of the world the player is currently in.              |
| `%player_world_online%`    | The number of players in the same world as the player.         |
| `%server_online%`          | The total number of players online on the server.              |
| `%server_maxplayers%`      | The server's maximum player capacity.                          |
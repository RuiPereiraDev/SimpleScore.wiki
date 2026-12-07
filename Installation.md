Install SimpleScore on your Minecraft server in a few steps.

## Requirements

* **Java:** Java 8 or newer.
* **Server:** Spigot, [Paper](https://papermc.io/software/paper), Purpur, [Folia](https://papermc.io/software/folia), or a compatible Bukkit fork running Minecraft `1.8`–`26.3`.
* **Required Dependencies:** None. SimpleScore v4+ communicates directly over Netty and does **not** require ProtocolLib.

## Download

Download the latest release from any of the official platforms:

* [Modrinth](https://modrinth.com/plugin/simplescore)
* [Hangar (PaperMC)](https://hangar.papermc.io/r4g3baby/SimpleScore)
* [SpigotMC](https://www.spigotmc.org/resources/23243/)
* [GitHub Releases](https://github.com/RuiPereiraDev/SimpleScore/releases/latest)

## Installation Steps

1. **Stop** your server if it is currently running.
2. Place the downloaded `SimpleScore-<version>.jar` file into your server's `plugins/` directory.
3. **Start** your server to generate the default configuration files inside `plugins/SimpleScore/`:
   * `config.yml` — Main settings and per-world scoreboard mapping.
   * `scoreboards.yml` — Scoreboard layouts, titles, scores, and animations.
   * `conditions.yml` — Reusable permission, numeric, and string conditions.
4. Edit the configuration files to fit your server (see [Configuration](Configuration)), then run `/sb reload` in-game or from the console to apply changes.

## Optional Integrations

SimpleScore automatically detects and hooks into the following plugins if they are installed:

| Plugin | Integration | Documentation |
| --- | --- | --- |
| [PlaceholderAPI](https://modrinth.com/plugin/placeholderapi) | Enables thousands of external placeholders in scoreboards and conditions, and registers SimpleScore's `%simplescore_*%` placeholders | [Placeholders](Placeholders) |
| [WorldGuard](https://modrinth.com/plugin/worldguard) (v6 & v7) | Registers the custom `scoreboard` region flag to show or hide scoreboards per region | [WorldGuard](WorldGuard) |
| [LuckPerms](https://modrinth.com/plugin/luckperms) | Automatically re-evaluates world and region scoreboards when a player's permissions change | [Conditions](Conditions) |

> [!IMPORTANT]
> **Upgrading from SimpleScore v3:** SimpleScore v4 introduced a new configuration format (`version: 4`) and removed the ProtocolLib dependency. Before upgrading from v3, back up your existing `plugins/SimpleScore/` folder and delete or move the old `config.yml`, `scoreboards.yml`, and `conditions.yml` files so SimpleScore can generate the v4 defaults.

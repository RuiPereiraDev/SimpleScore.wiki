Answers to common questions and troubleshooting steps for SimpleScore.

## A PlaceholderAPI placeholder shows raw `%...%` text or throws async errors

1. Verify that [PlaceholderAPI](https://modrinth.com/plugin/placeholderapi) is installed and that you have downloaded and reloaded the required eCloud expansion (for example, `/papi ecloud download Player` followed by `/papi reload`).
2. By default, SimpleScore evaluates placeholders asynchronously (`scoreboardTaskAsync: true` in `config.yml`). If a third-party plugin's placeholder accesses non-thread-safe server state and fails or prints async warnings in console, set `scoreboardTaskAsync: false` in `config.yml` and **restart your server**.

## Score numbers on the right side are not hiding

`defaultHideNumber` and `hideNumber` use Minecraft's blank number format, which was introduced in **Minecraft `1.20.3`**. On servers or clients running `1.20.2` or older, score numbers cannot be hidden and the setting is ignored.

## Lines are cut off, or hex colors and MiniMessage tags show literally

Scoreboard capabilities depend on your Minecraft version and server software:

* **Lines cut off at 32 characters:** Minecraft `1.8`–`1.12` enforces a 32-character limit on titles and lines (including color codes). Upgrade to `1.13+` for unlimited line length.
* **`&#RRGGBB` hex colors show literally:** RGB hex colors require Minecraft `1.16` or newer.
* **`<gradient>` / MiniMessage tags show literally:** MiniMessage requires a modern [Paper](https://papermc.io/software/paper) or [Folia](https://papermc.io/software/folia) server with Adventure included. On Spigot, use `&` or `&#RRGGBB` codes instead.

See [Formatting](Formatting) for the full version compatibility matrix.

## A list of lines is animating instead of switching conditionally

In `scoreboards.yml`, SimpleScore distinguishes between an animated line and a list of conditional lines by inspecting the list items:

* A list containing **only strings** (`- 'Line A'`, `- 'Line B'`) is treated as a **single animated line**.
* A list containing **at least one object** (with keys such as `text`, `frames`, or `conditions`) is treated as **conditional lines**, displaying the first line whose conditions pass.

See [Scoreboards](Scoreboards#scoreboard-line-types) for examples of both.

## My scoreboard is not showing in a world or WorldGuard region

1. Run `/sb info` (or `/sb info <player>`) to see which scoreboard, provider, and priority are active, and whether the scoreboard is hidden.
2. In `config.yml` under `worlds`, remember that regex patterns are checked **top-to-bottom** and match partially unless anchored with `^...$`. Make sure a broader pattern above isn't matching first.
3. Check the `conditions` on the scoreboard and verify the player satisfies all of them in `conditions.yml`.
4. If [WorldGuard](WorldGuard) is installed and the region has the `scoreboard` flag set, note that a region flag overrides the world scoreboard (`Priority.Normal` > `Priority.Low`)—if none of the region's listed scoreboards match or pass conditions, the world scoreboard stays hidden inside that region.

## Changes to `taskUpdateTime` or `scoreboardTaskAsync` did not apply after `/sb reload`

`taskUpdateTime` and `scoreboardTaskAsync` are startup-only settings in `config.yml`. Perform a **full server restart** after changing them.

## Is SimpleScore compatible with other scoreboard plugins or ProtocolLib?

Yes. Starting in SimpleScore v4, the plugin sends per-player scoreboard packets directly via Netty and **no longer requires ProtocolLib**. Other plugins can integrate cleanly without conflicts using the [Developer API](Developer-API) (`hideScoreboard` / `Provider` / `Priority`).

## Do players need to rejoin after LuckPerms permission changes?

No. When [LuckPerms](https://modrinth.com/plugin/luckperms) is installed, SimpleScore automatically listens for permission recalculations and updates affected players' world and WorldGuard region scoreboards in real time.

## Do `/sb toggle` and `/sb force` persist after logging out or restarting?

No. Both `/sb toggle` and `/sb force` apply for the current online session only and reset when the player disconnects or the server restarts.

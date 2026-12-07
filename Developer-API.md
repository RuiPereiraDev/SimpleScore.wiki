Integrate your Bukkit, Spigot, Paper, or Folia plugin with SimpleScore using the platform-agnostic `simplescore-api` module.

For full class and method documentation, browse the [SimpleScore API Reference (Dokka)](https://simplescore.ruipereira.dev).

## Adding SimpleScore API to Your Project

> [!NOTE]
> The examples below target `v4.4.0`. Check [GitHub Releases](https://github.com/RuiPereiraDev/SimpleScore/releases/latest) for the latest release tag.

### Gradle (Kotlin DSL)

```kotlin
repositories {
    maven("https://jitpack.io") {
        name = "jitpack.io"
    }
}

dependencies {
    compileOnly("com.r4g3baby.simplescore:simplescore-api:v4.4.0")
}
```

### Gradle (Groovy DSL)

```groovy
repositories {
    maven {
        name = 'jitpack.io'
        url = 'https://jitpack.io'
    }
}

dependencies {
    compileOnly 'com.r4g3baby.simplescore:simplescore-api:v4.4.0'
}
```

### Apache Maven

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.r4g3baby.simplescore</groupId>
        <artifactId>simplescore-api</artifactId>
        <version>v4.4.0</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

### `plugin.yml`

Declare SimpleScore as a hard or soft dependency in your plugin's `plugin.yml`:

```yaml
depend: [SimpleScore]
# Or, if SimpleScore integration is optional:
# softdepend: [SimpleScore]
```

## Obtaining the `Manager`

SimpleScore initializes and registers `Manager<Player>` during `onLoad()`. You can retrieve it either through `Manager.getInstance()` or Bukkit's `ServicesManager`:

```kotlin
import com.r4g3baby.simplescore.api.Manager
import org.bukkit.Bukkit
import org.bukkit.entity.Player

// Option 1: Static singleton accessor
val manager: Manager<Player> = Manager.getInstance()

// Option 2: Bukkit ServicesManager (returns null if SimpleScore is not loaded)
@Suppress("UNCHECKED_CAST")
val serviceManager = Bukkit.getServicesManager().load(Manager::class.java) as Manager<Player>?
```

<details>
<summary>Java Equivalent</summary>

```java
import com.r4g3baby.simplescore.api.Manager;
import org.bukkit.Bukkit;
import org.bukkit.entity.Player;

// Option 1: Static singleton accessor
Manager<Player> manager = Manager.getInstance();

// Option 2: Bukkit ServicesManager (returns null if SimpleScore is not loaded)
@SuppressWarnings("unchecked")
Manager<Player> serviceManager = (Manager<Player>) Bukkit.getServicesManager().load(Manager.class);
```

</details>

## Core Concepts

### `Provider`

A `Provider(plugin, context)` identifies who owns a scoreboard entry or hide request on a `Viewer`. Using a dedicated `Provider` (and optional context via `provider.withContext("minigame")`, formatted as `MyPlugin/minigame`) guarantees that your plugin never overwrites entries or hide locks owned by SimpleScore or other plugins.

### `Priority`

When multiple providers set a scoreboard on the same `Viewer`, the entry with the highest `Priority` wins (ties are broken by the most recently set entry):

| Priority | Typical Usage |
| --- | --- |
| `Priority.Lowest` | Background or lowest-precedence fallback scoreboards |
| `Priority.Low` | SimpleScore's per-world scoreboards (`SimpleScore/world`) |
| `Priority.Normal` | Default priority; used by [WorldGuard](WorldGuard) region flags (`SimpleScore/region`) |
| `Priority.High` | Temporary overrides (such as minigames or arenas) |
| `Priority.Highest` | Critical overrides; used by `/sb force` (`SimpleScore`) |

### `Viewer`

Look up an online player's `Viewer<Player>` via `manager.getViewer(player.uniqueId)`:

* **`viewer.setScoreboard(scoreboard, provider, priority)`** — Registers a scoreboard for `provider`. Passing `null` as `scoreboard` keeps the entry active and **explicitly masks** lower-priority scoreboards.
* **`viewer.removeScoreboard(provider)`** — Removes `provider`'s entry completely, allowing lower-priority scoreboards (such as world or region scoreboards) to show again.
* **`viewer.hideScoreboard(provider)` / `viewer.showScoreboard(provider)`** — Tracks hide requests independently per provider. The scoreboard stays hidden until every hiding provider calls `showScoreboard` (so hiding via your plugin will not undo `/sb toggle`, and vice versa).

## Usage Examples

### Displaying a Configured Scoreboard

```kotlin
import com.r4g3baby.simplescore.api.Manager
import com.r4g3baby.simplescore.api.scoreboard.data.Priority
import com.r4g3baby.simplescore.api.scoreboard.data.Provider
import org.bukkit.entity.Player

val manager: Manager<Player> = Manager.getInstance()
val provider = Provider("MyPlugin", "arena")

fun showArenaScoreboard(player: Player) {
    val viewer = manager.getViewer(player.uniqueId) ?: return
    val scoreboard = manager.getScoreboard("pvp") ?: return
    viewer.setScoreboard(scoreboard, provider, Priority.High)
}

fun clearArenaScoreboard(player: Player) {
    val viewer = manager.getViewer(player.uniqueId) ?: return
    viewer.removeScoreboard(provider)
}
```

<details>
<summary>Java Equivalent</summary>

```java
import com.r4g3baby.simplescore.api.Manager;
import com.r4g3baby.simplescore.api.scoreboard.Scoreboard;
import com.r4g3baby.simplescore.api.scoreboard.data.Priority;
import com.r4g3baby.simplescore.api.scoreboard.data.Provider;
import com.r4g3baby.simplescore.api.scoreboard.data.Viewer;
import org.bukkit.entity.Player;

private final Manager<Player> manager = Manager.getInstance();
private final Provider provider = new Provider("MyPlugin", "arena");

public void showArenaScoreboard(Player player) {
    Viewer<Player> viewer = manager.getViewer(player.getUniqueId());
    if (viewer == null) return;

    Scoreboard<Player> scoreboard = manager.getScoreboard("pvp");
    if (scoreboard == null) return;

    viewer.setScoreboard(scoreboard, provider, Priority.High);
}

public void clearArenaScoreboard(Player player) {
    Viewer<Player> viewer = manager.getViewer(player.getUniqueId());
    if (viewer != null) {
        viewer.removeScoreboard(provider);
    }
}
```

</details>

### Temporarily Hiding the Scoreboard

```kotlin
val cutsceneProvider = Provider("MyPlugin", "cutscene")

fun enterCutscene(player: Player) {
    manager.getViewer(player.uniqueId)?.hideScoreboard(cutsceneProvider)
}

fun exitCutscene(player: Player) {
    manager.getViewer(player.uniqueId)?.showScoreboard(cutsceneProvider)
}
```

<details>
<summary>Java Equivalent</summary>

```java
private final Provider cutsceneProvider = new Provider("MyPlugin", "cutscene");

public void enterCutscene(Player player) {
    Viewer<Player> viewer = manager.getViewer(player.getUniqueId());
    if (viewer != null) {
        viewer.hideScoreboard(cutsceneProvider);
    }
}

public void exitCutscene(Player player) {
    Viewer<Player> viewer = manager.getViewer(player.getUniqueId());
    if (viewer != null) {
        viewer.showScoreboard(cutsceneProvider);
    }
}
```

</details>

### Registering a Dynamic Scoreboard

You can build and register custom `Scoreboard<Player>` implementations dynamically using only `simplescore-api` via `manager.addScoreboard(scoreboard)`, and unregister them on disable with `manager.removeScoreboard(scoreboard)`. Scoreboards defined in `scoreboards.yml` take precedence over dynamic scoreboards with the same name in `getScoreboard` and across `/sb reload`.

```kotlin
import com.r4g3baby.simplescore.api.Manager
import com.r4g3baby.simplescore.api.scoreboard.Scoreboard
import com.r4g3baby.simplescore.api.scoreboard.ScoreboardLine
import com.r4g3baby.simplescore.api.scoreboard.ScoreboardScore
import com.r4g3baby.simplescore.api.scoreboard.VarReplacer
import com.r4g3baby.simplescore.api.scoreboard.condition.Condition
import com.r4g3baby.simplescore.api.scoreboard.effect.TextEffect
import org.bukkit.entity.Player

class SimpleLine(
    override val uid: String,
    private val text: String,
    private val renderEvery: Int = 20
) : ScoreboardLine<Player> {
    override val textEffects: List<TextEffect> = emptyList()
    override val conditions: List<Condition<Player>> = emptyList()
    private var tick = 0

    override fun tick() {
        tick = (tick + 1) % renderEvery
    }

    override fun shouldRender(): Boolean = tick == 0

    override fun currentText(viewer: Player, varReplacer: VarReplacer<Player>): String {
        return applyEffects(varReplacer.replace(text, viewer))
    }
}

class SimpleScore(
    override val uid: String,
    private val scoreValue: Int,
    line: ScoreboardLine<Player>,
    override val hideNumber: Boolean = false
) : ScoreboardScore<Player> {
    override val value: String = scoreValue.toString()
    override val lines: List<ScoreboardLine<Player>> = listOf(line)
    override val conditions: List<Condition<Player>> = emptyList()

    override fun getValueAsInteger(viewer: Player, varReplacer: VarReplacer<Player>): Int = scoreValue

    override fun getLine(viewer: Player, varReplacer: VarReplacer<Player>): ScoreboardLine<Player>? {
        return lines.firstOrNull { it.canSee(viewer, varReplacer) }
    }
}

class SimpleScoreboard(
    override val name: String,
    override val titles: List<ScoreboardLine<Player>>,
    override val scores: List<ScoreboardScore<Player>>
) : Scoreboard<Player> {
    override val conditions: List<Condition<Player>> = emptyList()

    override fun tick() {
        titles.forEach(ScoreboardLine<Player>::tick)
        scores.forEach { it.lines.forEach(ScoreboardLine<Player>::tick) }
    }

    override fun getTitle(viewer: Player, varReplacer: VarReplacer<Player>): ScoreboardLine<Player>? {
        return titles.firstOrNull { it.canSee(viewer, varReplacer) }
    }

    override fun getScores(viewer: Player, varReplacer: VarReplacer<Player>): List<ScoreboardScore<Player>> {
        return scores.filter { it.canSee(viewer, varReplacer) }
    }
}

val manager: Manager<Player> = Manager.getInstance()
val customScoreboard = SimpleScoreboard(
    name = "custom",
    titles = listOf(SimpleLine("t1", "&b&lCustom Board")),
    scores = listOf(
        SimpleScore("s1", 2, SimpleLine("l1", "&7Player: &f%player_name%")),
        SimpleScore("s2", 1, SimpleLine("l2", "&7Ping: &f%player_ping%ms"))
    )
)

// Register the dynamic scoreboard (then assign it to a Viewer)
manager.addScoreboard(customScoreboard)

// Later, when shutting down or removing it
manager.removeScoreboard(customScoreboard)
```

<details>
<summary>Java Equivalent</summary>

```java
import com.r4g3baby.simplescore.api.Manager;
import com.r4g3baby.simplescore.api.scoreboard.Scoreboard;
import com.r4g3baby.simplescore.api.scoreboard.ScoreboardLine;
import com.r4g3baby.simplescore.api.scoreboard.ScoreboardScore;
import com.r4g3baby.simplescore.api.scoreboard.VarReplacer;
import com.r4g3baby.simplescore.api.scoreboard.condition.Condition;
import com.r4g3baby.simplescore.api.scoreboard.effect.TextEffect;
import org.bukkit.entity.Player;

import java.util.Collections;
import java.util.List;

public final class SimpleLine implements ScoreboardLine<Player> {
    private final String uid;
    private final String text;
    private final int renderEvery;
    private int tick = 0;

    public SimpleLine(String uid, String text, int renderEvery) {
        this.uid = uid;
        this.text = text;
        this.renderEvery = renderEvery;
    }

    @Override public String getUid() { return uid; }
    @Override public List<TextEffect> getTextEffects() { return Collections.emptyList(); }
    @Override public List<Condition<Player>> getConditions() { return Collections.emptyList(); }

    @Override public void tick() { tick = (tick + 1) % renderEvery; }
    @Override public boolean shouldRender() { return tick == 0; }

    @Override
    public String currentText(Player viewer, VarReplacer<Player> varReplacer) {
        return applyEffects(varReplacer.replace(text, viewer));
    }
}

public final class SimpleScore implements ScoreboardScore<Player> {
    private final String uid;
    private final int scoreValue;
    private final List<ScoreboardLine<Player>> lines;
    private final boolean hideNumber;

    public SimpleScore(String uid, int scoreValue, ScoreboardLine<Player> line, boolean hideNumber) {
        this.uid = uid;
        this.scoreValue = scoreValue;
        this.lines = Collections.singletonList(line);
        this.hideNumber = hideNumber;
    }

    @Override public String getUid() { return uid; }
    @Override public String getValue() { return Integer.toString(scoreValue); }
    @Override public List<ScoreboardLine<Player>> getLines() { return lines; }
    @Override public boolean getHideNumber() { return hideNumber; }
    @Override public List<Condition<Player>> getConditions() { return Collections.emptyList(); }

    @Override public Integer getValueAsInteger(Player viewer, VarReplacer<Player> varReplacer) { return scoreValue; }

    @Override
    public ScoreboardLine<Player> getLine(Player viewer, VarReplacer<Player> varReplacer) {
        return lines.stream().filter(line -> line.canSee(viewer, varReplacer)).findFirst().orElse(null);
    }
}

public final class SimpleScoreboard implements Scoreboard<Player> {
    private final String name;
    private final List<ScoreboardLine<Player>> titles;
    private final List<ScoreboardScore<Player>> scores;

    public SimpleScoreboard(String name, List<ScoreboardLine<Player>> titles, List<ScoreboardScore<Player>> scores) {
        this.name = name;
        this.titles = titles;
        this.scores = scores;
    }

    @Override public String getName() { return name; }
    @Override public List<ScoreboardLine<Player>> getTitles() { return titles; }
    @Override public List<ScoreboardScore<Player>> getScores() { return scores; }
    @Override public List<Condition<Player>> getConditions() { return Collections.emptyList(); }

    @Override
    public void tick() {
        titles.forEach(ScoreboardLine::tick);
        scores.forEach(score -> score.getLines().forEach(ScoreboardLine::tick));
    }

    @Override
    public ScoreboardLine<Player> getTitle(Player viewer, VarReplacer<Player> varReplacer) {
        return titles.stream().filter(line -> line.canSee(viewer, varReplacer)).findFirst().orElse(null);
    }

    @Override
    public List<ScoreboardScore<Player>> getScores(Player viewer, VarReplacer<Player> varReplacer) {
        return scores.stream().filter(score -> score.canSee(viewer, varReplacer)).toList();
    }
}

Manager<Player> manager = Manager.getInstance();
Scoreboard<Player> customScoreboard = new SimpleScoreboard(
    "custom",
    List.of(new SimpleLine("t1", "&b&lCustom Board", 20)),
    List.of(
        new SimpleScore("s1", 2, new SimpleLine("l1", "&7Player: &f%player_name%", 20), false),
        new SimpleScore("s2", 1, new SimpleLine("l2", "&7Ping: &f%player_ping%ms", 20), false)
    )
);

// Register the dynamic scoreboard (then assign it to a Viewer)
manager.addScoreboard(customScoreboard);

// Later, when shutting down or removing it
manager.removeScoreboard(customScoreboard);
```

</details>

> [!TIP]
> Keep each `ScoreboardScore.uid` unique and **7 characters or fewer** if you support Minecraft `<1.20.3`. Legacy and teams protocol handlers encode each character into a 16-character team name (`2n + 2 <= 16`).

## Optional: Using `simplescore-core` Built-in Implementations

> [!NOTE]
> `simplescore-api` contains only public interfaces—this is all you need to manage viewers, display configured scoreboards, or implement `Scoreboard`, `ScoreboardScore`, `ScoreboardLine`, `Condition`, and `TextEffect` directly. If you prefer to instantiate SimpleScore's built-in `Scoreboard`, `ScoreboardScore`, `StaticLine`, `AnimatedLine`, `BlankLine`, or `FillEffect` classes programmatically without writing your own implementations, you can optionally add `com.r4g3baby.simplescore:simplescore-core:v4.4.0` as a `compileOnly` (Gradle) or `provided` (Maven) dependency. Note that `simplescore-core` is an internal module without public API stability guarantees, and because SimpleScore relocates `kotlin.*` in its shaded JAR, Kotlin callers must pass every constructor argument explicitly rather than relying on Kotlin default parameters.

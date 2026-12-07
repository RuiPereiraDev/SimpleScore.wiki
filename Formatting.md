SimpleScore supports legacy `&` color codes on every Minecraft version, `&#RRGGBB` hex colors on `1.16+`, MiniMessage on modern Paper and Folia servers, and hidden score numbers on `1.20.3+`.

## Legacy Color & Formatting Codes

Use `&` followed by a color or formatting character (case-insensitive, so `&a` and `&A` behave identically):

| Code | Color | Code | Color / Format |
| --- | --- | --- | --- |
| `&0` | Black | `&8` | Dark Gray |
| `&1` | Dark Blue | `&9` | Blue |
| `&2` | Dark Green | `&a` | Green |
| `&3` | Dark Aqua | `&b` | Aqua |
| `&4` | Dark Red | `&c` | Red |
| `&5` | Dark Purple | `&d` | Light Purple |
| `&6` | Gold | `&e` | Yellow |
| `&7` | Gray | `&f` | White |
| `&k` | Obfuscated | `&n` | Underline |
| `&l` | **Bold** | `&o` | *Italic* |
| `&m` | ~~Strikethrough~~ | `&r` | Reset |

```yaml
titles: '&b&lSimpleScore'
```

## RGB / Hex Colors (1.16+)

On Minecraft `1.16` and newer, use `&#RRGGBB` to apply any 24-bit RGB color:

```yaml
titles: '&#54DAF4&lSimple&#547AC4&lScore'
```

## MiniMessage (Paper & Folia)

On modern versions of [Paper](https://papermc.io/software/paper) and [Folia](https://papermc.io/software/folia) that include [Adventure](https://docs.papermc.io/adventure/), SimpleScore automatically parses [MiniMessage](https://docs.papermc.io/adventure/minimessage/format/) tags such as `<gradient>`, `<rainbow>`, `<#RRGGBB>`, and `<bold>`.

Legacy `&` codes and `&#RRGGBB` hex codes are converted into MiniMessage tags automatically before deserializing, so you can safely mix MiniMessage formatting with legacy-formatted placeholders:

```yaml
titles: '<gradient:#54DAF4:#545EB6><bold>MyServer</bold></gradient>'
scores:
  2: '<aqua>Player:</aqua> <white>%player_name%</white>'
  1: '<gray>Hearts:</gray> %player_hearts%'
```

> [!NOTE]
> MiniMessage requires Adventure (`MiniMessage`), which is bundled with modern Paper and Folia servers. On standard Spigot servers without Adventure, MiniMessage tags render as plain text—use `&` and `&#RRGGBB` codes instead.

## Hiding Score Numbers (1.20.3+)

On Minecraft `1.20.3` and newer, you can hide the red score numbers on the right side of the sidebar:

* Set `defaultHideNumber: true` on a scoreboard in `scoreboards.yml` to hide numbers for all scores by default.
* Set `hideNumber: true` or `hideNumber: false` on individual scores to override `defaultHideNumber`.

Older servers and clients (`<1.20.3`) do not support blank number formats and ignore this setting.

## Minecraft Version Compatibility

| Minecraft Version | Line Length Limit | Colors & Styling | Score Numbers |
| --- | --- | --- | --- |
| `1.8 – 1.12` | 32 characters (including color codes) for titles and lines | Legacy `&` codes only | Always shown |
| `1.13 – 1.15` | Unlimited | Legacy `&` codes only | Always shown |
| `1.16 – 1.20.2` | Unlimited | Legacy `&`, `&#RRGGBB` hex, and MiniMessage (Paper/Folia) | Always shown |
| `1.20.3 – 26.3` | Unlimited | Legacy `&`, `&#RRGGBB` hex, and MiniMessage (Paper/Folia) | Can be hidden (`hideNumber`) |

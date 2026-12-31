# Levelhead for Legacy Fabric

An unofficial port of [Sk1er's Levelhead](https://sk1er.club/mods/level_head) from Forge to
[Legacy Fabric](https://legacyfabric.net/), for Minecraft 1.8.9. On Hypixel it shows players' network
level, or another stat, above their heads, in chat and in the tab list.

It is not made or supported by Sk1er LLC. It uses the same web service as the original
(`api.sk1er.club`), so stats, purchases and Custom Levelheads work only while that service does.

## Installing

Put the jar in the `mods` folder of a Legacy Fabric 1.8.9 instance. Only Fabric Loader is needed:
no Legacy Fabric API, Essential or Kotlin.

## Using it

| Command | What it does |
| --- | --- |
| `/levelhead` | Opens the settings |
| `/levelhead reauth` | Logs in again and reloads your purchases |
| `/levelhead dumpcache` | Forgets all loaded stats and fetches them again |
| `/levelhead limit` | Shows connection details, for troubleshooting |

Settings are saved in `config/levelhead-legacyfabric.json`. The first time, they are imported from the
Forge mod's `config/levelhead.json` if there is one.

## Differences from the Forge mod

- The settings screen uses plain Minecraft buttons instead of Essential's interface.
- It logs in to Levelhead only on Hypixel, not on every server you join, and does so in the background.
- Nearby players are looked up in batches twice a second instead of one request per player.
- Other players keep their Custom Levelhead when you change your own colors or prefix.

## Privacy

To prove who you are, the mod uses the same Mojang session check as joining a server. Your access token
goes only to Mojang. Sk1er's service receives your name and UUID and those of the players around you.
If a name in chat is not in the tab list, its UUID is looked up at `api.mojang.com`.

## Building

Needs JDK 21 or newer to run Gradle. The mod itself runs on Java 8.

```
./gradlew build
```

The jar ends up in `build/libs`.

## License

GPL-3.0, like the original. Based on [Levelhead](https://github.com/Sk1erLLC/Levelhead) by Sk1er LLC,
boomboompower, FalseHonesty, Sychic and contributors.

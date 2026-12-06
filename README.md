# No Mod Bedwars

Play Bedwars on your own Vanilla Minecraft Server (Java) without having to download separate mods, maps, or alternate Minecraft distributions.

## Compatibility

* **Supported Version:** Minecraft Java Edition **1.13.2** (`pack_format: 1`).
* **Incompatible Versions:** Not compatible with Minecraft **1.14+** (villager NBT changes), **1.17+** (`/replaceitem` removed), **1.20.2+** (status effect NBT changes), **1.20.5+** (item NBT replaced by data components), or **1.21+** (datapack folder renames). Running on modern vanilla versions requires migrating the datapack and world entities/signs.

## Prerequisites

* A working **Minecraft Java Edition 1.13.2** [Vanilla Minecraft Server instance](https://www.minecraft.net/en-us/download/server) (and matching 1.13.2 clients) with world folder contents you are willing to overwrite or delete.
* A download of the Fully Working Vanilla Bed Wars map found [linked from Planet Minecraft](https://www.planetminecraft.com/project/fully-working-vanilla-bed-wars-no-mods/) and re-hosted here.

## Steps

1. Extract the Fully Working Vanilla Bed Wars map.
2. Copy or move the contents into the world folder found within your Vanilla Minecraft Server instance, overwriting any existing world data stored there.  Note that you'll need to back up or save any existing world data should you want to retain and restore it.
3. Start the server and have players join.
4. Teleport to a platform located at approximately `0, 133, 0` and `/setworldspawn` to make sure that players spawn in the correct location.
5. Find a sign on the platform that says "Right click to \[Start Game\]", right-click on it, and type `/` to pick your team.

Help, the mod will not load and I'm getting the error:

```
Incompatible mod set!
net.fabricmc.loader.impl.FormattedException: Mod resolution encountered an incompatible mod set!
A potential solution has been determined:
	 - Install fabric, any version.
```

* Please install the latest version of [Fabric API](https://www.curseforge.com/minecraft/mc-mods/fabric-api) for your respective Minecraft version.

Why aren't vanilla biomes generating correctly when using the Beta Vanilla preset (1.19 and later)?

* Vanilla biomes aren't officially supported by the mod. There are significant issues in getting them to generate properly with the tight integration of vanilla biome placement, surface generation, and noise methods.

Can you add a Beta 1.8+ terrain generator?

* Sorry, I am not interested in adding post-b1.7 terrain generators.

Can you write a Fabric equivalent of the Beta Days gameplay mod?

* I certainly would like to see such a mod, but I do not have time to write it myself.

The [insert notable seed here] seed does not work!

* Please note that with seeds for versions Alpha 1.2 (used to create the 'pack.png' screenshot) and newer, you will want to use the Beta world type.  For other Alpha seeds, like the 'Skull on Fire' or Herobrine seeds, you will want to use the Alpha world type.

Why do some things like ores or trees do not generate in the same places they did in their original version?

* While this mod features backports of some old features like larger fancy oak trees, noise-based tree decoration, and the old clay generator, the focus is more on bringing modern features to classic terrain, so the mod uses vanilla feature (trees, ores, plants, etc.) decorators whenever possible.

* You may also notice anachronistic features like tall grass in older world types; this is to make older world types survival-friendly as the mod does not alter gameplay.  Feel free to use the provided data pack files to modify the biomes to your liking.

Can you add Forge support?

* No, I don't have plans to add Forge support.

Do the Far Lands generate for the Beta and Alpha world types?

* Yes. Try the command `/tp 12550800 ~ ~`.
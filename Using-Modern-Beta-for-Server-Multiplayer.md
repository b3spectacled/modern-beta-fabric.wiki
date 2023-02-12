**Modern Beta can be used server-side only; clients don't need the mod to connect to Modern Beta servers!**

If you have Modern Beta client-side and are connecting to a server with Modern Beta or original Beta generation, you can use the fixed seed rendering options to render correct Beta biome and sky colors.  See [Rendering Settings](https://github.com/b3spectacled/modern-beta-fabric/wiki/1.19-Rendering-Settings) for more info.

### For Versions for Minecraft 1.19.x and later

Create a world in single-player with desired data pack settings, then move the world to your server, remembering to make sure the world folder name is the same as the one specified in `server.properties`.

If you wish to use the mod out-of-the-box, go to `server.properties` and set `level-type` to `modern_beta\:modern_beta` and `level-seed` to your desired seed.

### For Versions for Minecraft 1.18.x and earlier

In `server.properties`, set `level-type` to `modern_beta` and `level-seed` to your desired seed.

Set Modern Beta world type to `beta`, `skylands`, `alpha`, `infdev_611`, `infdev_415`, `infdev_227`, `indev`, `classic_0_30`, `beta_islands`, or `pe` in `config/modern_beta/generator_config.json`. Set Modern Beta biome type to `beta`, `single`, `vanilla`, or `pe` in `config/modern_beta/biome_config.json`.

Other generation options can be set in `config/modern_beta/generator_config.json` and `config/modern_beta/biome_config.json`.  See [Generator Settings](https://github.com/b3spectacled/modern-beta-fabric/wiki/1.17-Generator-Settings) and [Biome Settings](https://github.com/b3spectacled/modern-beta-fabric/wiki/1.17-Biome-Settings) for more info.

***

_Updated as of v5.1 (1.19.3)_
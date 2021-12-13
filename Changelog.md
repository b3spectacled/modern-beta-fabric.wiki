### 2.8.1
* Fix crash when customizing Classic or Indev worlds.

### 2.8
* Updated world creation GUI.
    * World type specific settings are now in a separate settings menu, like biome settings.
    * To address reduced information density, a preview of the settings is shown as a tooltip when hovering over the Settings option.
    * Beta/PE biome settings are once again shown in a simple list.
* The 'generateOceans' setting has been moved from being stored in world settings to biome settings. Previous worlds should remain compatible (back-ups are still recommended).
* The 'renderLowClouds' option has been replaced with a full slider to adjust cloud height.
* Improved player spawning behavior. Players are now spawned at the correct world height. Check out 'gargamel' for an example of this!
* Fixed an issue with stone basin generation for some Infdev world types.
* Find the updated data pack below.

### 2.7.1
* Removed debug code that was left in the previous release.
* Fixed sea level issue with Classic 0.30 terrain generator.

### 2.7
* Added Infdev 20100420 world type, which generates terrain that is distinct from both the Infdev 20100415 and Infdev 20100611 world types.
* Added Classic 0.30 world type, based on the Minecraft c0.30-3 client.  Indev Normal is the default biome for this world type.
* Added Infdev 420 biomes, normal and winter-themed. The normal biome is the default for the Infdev 20100420 world type.
* Added Infdev 611 biomes, normal and winter-themed. The normal biome replaces the Alpha biome as the default biome for the Infdev 20100611 world type.
* Expanded climate sampling for Beta, Beta Islands, and Pocket Edition world types. These world types can now sample the built-in temperature and downfall values, otherwise just used for biome tinting, of biomes for world generation when using the Single and Vanilla biome types.
    * Added a new 'sampleClimate' option in the GUI for single player worlds and generation config for servers.
    * When disabled, the world will generate original, unaffected terrain with biomes simply overlaid like in other world types.
* Vanilla deep ocean biomes are now also injected in bodies of water at least 16 blocks deep when using the vanilla biome type. This fixes monuments not generating when using this biome type since deep oceans would not generate before.
* Renamed 'count_infdev_noise' decorator to 'count_infdev_415_noise', to distinguish itself from the new decorators added for the Infdev 420 and 611 biomes for tree generation.
* Removed more anachronistic surface decorations from Infdev 415 biomes (i.e. flowers, cacti, etc.).
* Fixed ore compatibility with the TechReborn 1.17 beta.
* Find the updated data pack below.

### 2.6
* Compressed mod icon.
* Updated mod filename.

### v2.5.1
* Fix potential spawn finding crash when generating small (128x128) Indev worlds.

### v2.5.0
* Added monument generation, for Beta, PE, and vanilla biome types.
  * Added config option for server generation.
  * Added a generation toggle in the world creation screen.  Since they are ill-suited for the shallow waters of Beta and Alpha worlds, the option is set to Off by default for all world types except for Infdev 611 and Beta Islands.  You can toggle the option to generate them for Beta and other world types, but be prepared to travel for thousands of blocks.
  * Please note that the /locate command currently does not work for ocean structures like monuments and Ocean Shrines.
* Find the updated data pack below.

### v2.4.1
* Fixed Savanna biomes having incorrect mob spawns.
* Find the updated biome/feature datapack below.

### v2.4.0
* Cloth Config is no longer an included dependency to reduce mod size.  If you do not have it, then download it [here](https://www.curseforge.com/minecraft/mc-mods/cloth-config/).
* Added option to render clouds at the old y108 height.
* Small changes to the features generated in all biomes, mostly tweaked to be a little more faithful to their original respective versions.  The most notable changes:
	* Infdev 20100227 biomes no longer generate trees.
	* Beta Swampland biome no longer generate dead shrubs.
	* Various blob types (dirt, gravel, etc.) no longer generate in older classic biomes.
* Improved Beta/PE player spawn locators.

### v2.3.0
* Added terrain and biome generation port of MCPE v0.6.0 alpha.
  * MCPE terrain generation code of this era is largely identical to that in JE Beta.  The notable differences are the Mersenne Twister algorithm being used for PRNG and Perlin noise for climate noisemap generation instead of Simplex noise.
  * The MCPE biome provider can interface with the Beta chunk generator and vice-versa to generate slightly different terrain due to the distinct climate noisemaps.
  * Use 'pe' as the world and biome type if generating on a server.
  * Includes port of MCPE player spawn algorithm, should place you within the original 256 block bounds of the world.
* Added 16 biomes emulating MCPE v0.6.0 alpha look and feel. 11 biomes based on original code, and 5 vanilla-style ocean biomes to fill out bodies of water.
* Added a proper port of the Indev player spawn algorithm, should lead to less oddly placed player spawns and Indev houses.
* Added a new config file for compatibility options.
  * Currently the only option is a list of biomes you can specify should override the old surface builders (i.e. when generating vanilla or modded biomes).
* Config file options are better organized now.
* Improved internal heightmap handling.
* Removed icebergs from Beta Frozen Ocean biome.
* 'Fixed Seed' option can now be set with strings (e.g. Glacier instead of 1772835215).
* Fixed old Fancy Oak tree feature name, previously 'oak_fancy_oak', now 'old_fancy_oak'.
* Relicensed under MIT.

### v2.2.0
* All world/biome generation settings relevant to a world/biome type are now saved to the level file, instead of just the ones that are modified from the defaults.
* Server world creation updated to be consistent with client world creation. Instead of specifying the Modern Beta world type in the server.properties 'level-type' field, users should now set 'level-type' to 'modern_beta' and set the Modern Beta world type through the 'worldType' field in the Modern Beta generation config file.
* Added an explicit in-game warning if the user has Hydrogen installed. Currently, there is a conflict between Modern Beta and Hydrogen if the 'generateOceans' option is enabled, so the option is disabled in this case.
* Fixed Beta biome colors not working if generating a Beta world for a non-Overworld dimension.
* Fixed ocean feature generation for Indev worlds.
* Fixed server world creation issue.

### v2.1.1
* Ocean Shrines no longer blow up Superflat worlds on second load.

### v2.1.0
* [1.17] Added amethyst geodes to Alpha, Infdev, and Indev biomes.
* Added option 'generateOceanShrines' to toggle generation of Ocean Shrines when relevant.
* [1.17] Moved goat spawns from Beta Taiga to Beta Tundra.
* Removed sandstone generation from Alpha and Infdev world types.
* Spruced up world creation GUI, added some text colors, tooltips to some options for clarity.
* Updated mod metadata, with additional credits.
* Some small optimizations.

### v2.0.0
* Major version change, worlds made under previous versions are incompatible.
* Added Infdev 20100611 terrain generator, with the Alpha 1.1.2_01 biome as the default single biome.
* Added rendering option for old fog colors, which was previously hardcoded for just the Beta biome type.
* Added generation options for Beta Islands world type to allow better control of the size of the center island.
  * centerIslandRadius: Control the radius, in chunks, of the center spawn island.
  * centerIslandFalloff: Control the transition of the center island into ocean.  Higher values -> more abrupt transition.
  * generateOuterIslands: Toggle generation of outer islands.
* Removed bamboo generation from the Beta Rainforest biome.
* Fixed biome colors for some old biomes.
* Updated data pack.

### v1.1.1
* Improved structure generation for Infdev 20100227 and Indev worlds.
* Improved surface generation for Infdev 2010227 worlds when using vanilla biomes.
* Moved Infdev 2010227 flower generation out of raw generation and adapted as a feature specific to Infdev 227 biomes.
* Adjusted classic water color.
* Fixed various issues with Infdev 20100227 and Indev terrain generators.
* Updated data pack.

### v1.1.0
* Major GUI and Biome provider changes/improvements/fixes:
   * Reworked World Customization GUI, all Modern Beta world types stuffed into single MC World Type, titled "Modern Beta".
   * Players are no longer restricted to Sky, Classic, Winter, and Plus biome presets. These presets have been removed and replaced with a Single biome option; for any world type, you can now pick any biome though the Buffet biome customization interface.
   * Players can now customize which biomes generate for the Beta biome type. You can pick any biome through the Buffet biome customization interface to generate in place of a particular Beta biome.
   * Players can now customize land and ocean biome sizes for the Vanilla biome type.
   * Players can now pick any biome type for Indev worlds. Indev themes still apply for various time/weather effects. Snowy Indev theme has been removed.
   * Configuration has now been split into multiple files under config/modern_beta.
* Added a new custom world type: Beta Islands
   * Based on The End terrain generation, accurate Beta terrain gen but generating as large island chains separated by expansive oceans!
   * Players start on a medium-sized island(s) centered on 0/0. Go out far enough and you'll discover large island chains.
   * Players can adjust various settings governing the generation of the center and outer islands, see below:
* Added several settings for the Beta Islands world type:
   * centerOceanLerpDistance: Length of transition from center ocean to outer islands in chunks.
   * centerOceanRadius: Center ocean radius in chunks.
   * centerIslandFalloff: Controls how quickly the center island transitions into ocean, effectively controlling center island size.
   * outerIslandNoiseScale: Controls outer island/ocean size. Higher values means more Beta terrain will be exposed and larger oceans.
   * outerIslandNoiseOffset: Controls the proportion of the outer islands/ocean. Higher values means more Beta terrain will be exposed.
* Improved surface generation for certain vanilla biomes, notably Mountain and Badlands biomes.
* Adjusted tall grass density to more accurately reflect Beta 1.7.3 generation.
* Adjusted mob spawns for most biomes, removed fish from non-ocean biomes.
* Reworked how features generate on Indev worlds; Indev Edge biomes no longer generate.
* Find the updated data pack for this release below.

### v1.0.8
* Fixed Beta Taigas not snowing properly.
* Added Tech Reborn compatibility to non-vanilla Biome types.

### v1.0.7
* Added old clay generator, clay veins generate more rarely.
* Added option to render game version in top-left corner.
* Updated various text strings.
* Fixed terrain pattern generation.

### v1.0.6
* Fog colors changed to be more accurate for Beta biome type (more of the sky color is sampled).
* Mushroom Fields now properly generate when using Vanilla/Modded biome type, uncommonly generating in the middle of jungles.

### v1.0.5
* Added "useFixedSeed" rendering config option, enable to use fixed seed for Beta biome coloration (no longer have to set fixed seed option to seed other than 0 to use).
* Reversed Indev house doorway to face spawn position.
* Fixed ocean shrines not generating when using the Vanilla/Modded biome type.

### v1.0.4
* Updated vanilla biome colors for Beta biomes.
* Small optimizations for Beta climate sampling.
* Updated data pack.

### v1.0.3
* Improved modded ore compatibility for custom biome types, though not completely guaranteed (Vanilla/Modded biome type should always be compatible). Astromine's ores now work, while other mods, like Tech Reborn, may not due to how each mod injects ores. Please create an issue on the mod's Github page if you encounter a possible incompatibility.
* Fixed issue where Modern Beta's biomes would not work with the Buffet biome option. Using these world types with the mod's biomes is not recommended as many of the generator features depend on their respective world type.
* "Fixed" server bug caused by MC-195468. Server owners should no longer have to restart their server after creating a world with this mod.
* Re-implemented (mostly) original player spawning behavior. Players will now spawn on beaches (or deserts) for the Beta, Alpha, and Infdev 20100415 world types, like in the old days.
* Indev Hell theme now generates podzol for the topsoil block.
* Updated Ocean Shrine structure salt, to avoid generation collisions with modded structures.
* Various internal changes for the above fixes, updated data pack.

### v1.0.2
* Fixed default biome type not being correctly set for SP worlds.
* Added generateOceans option for all infinite world types, only applies to Beta and Vanilla biome types.
* Added basic structure starts to Sky Dimension biome.

### v1.0.1
* Fixed issue where biome type config would not be correctly read for server world creation.
* Changed Alpha/Infdev surface generation to be more accurate.

### v1.0.0
* Release v1.0!
* Added Infdev 20100227 world type
* All infinite world types now share the same selection of biome types (Beta, Sky Dim, Classic, Winter Mode, Classic + Winter [formerly Plus], and Vanilla/Modded)
* Rewrote biome providers, chunk generators for (hopefully) easier maintenance. Rewrote configuration system for easier user configuration.
* World configuration options (biomeType, indevLevelType, indevLevelTheme) now use strings for more clarity. If you wish to generate a world for a server, for example, set 'level-type' in server.properties to your world type (beta, alpha, infdev, infdev-old) and set 'biomeType' to your desired biome type (beta, sky, classic, winter, plus, or vanilla).
* Beta biome type water colors reverted to vanilla colorations.
* Updated data pack.

### v0.9.2
* Fixed surface generation issue when using vanilla biomes option for all world types.

### v0.9.1
* Fixed crash when generating default Alpha/Infdev worlds.
* Fixed Skylands surface builder when using vanilla biomes option.

### v0.9
* Reworked vanilla biome option, now uses vanilla biome layer provider. With this, biome mods are now compatible!
* Vanilla biome option now available for Beta, Alpha, and Infdev world types.
* Ported structure padding code from vanilla, structures like villages will now generate much more cleanly.
* Structures in Skylands world type will now generate with padding (and no longer be freely floating)

### v0.8.2
* Actually fixed structure height sampling this time, due to height cache not being cleared in between sessions.
* Added vanilla biomes option for Skylands world type.

### v0.8.1
* Beach biomes are no longer assigned to desert biomes when using Beta with vanilla biomes option.

### v0.8
* NOTE: This release requires Fabric API 0.25.1 (1.16.4) or newer!
* Added option to use most vanilla biomes with the Beta world type.
* Vanilla beach and ocean biomes are also assigned to generated beaches and bodies of water.
* Re-added old fancy oak trees, which are somewhat larger and more clumped-up than current fancy oaks.
* Block colors are properly reset in-between world loads.
* Removed GoVote related code, thanks for considering the message!
* Updated data pack.

### v0.7
* Added Ocean Shrine, a compact replacement for Ocean Monuments to generate in Beta worlds. Spawns with a single Elder Guardian and sponges (among other things) for loot. Like the Ocean Monument, Ocean Shrines continuously spawns Guardians
* Added generating the original Sky Dimension as an option for the Skylands world type.
* Updated data pack.

### v0.6.1
* Fixed client crash/hang when joining server.
* Structures in Indev worlds now generate with some padding underneath them.

### v0.6
* Added Infdev 20100415 world type. Two world options: Infdev Winter Mode (Snowy world), Infdev Plus (Normal and Snowy biomes)
* Re-added ocean generation option to Beta worlds, now 'generateBetaOceans', true by default. Set to false/no if you don't want ocean biomes to be assigned to bodies of water.
* Fixed issue with Beta/Alpha tree generation.
* Updated data pack.

### v0.5.2
* Added Indev caves. Includes cave radius option to control cave size. (Set to 3 for big caves!)
* Added Indev house. Generates wooden version on normal, paradise, snowy world themes. Generates mossy cobblestone version on hell, woods themes.
* Indev worlds are now centered on 0,0.
* Changed Indev/Alpha biome colors to semi-accurate lime colors.
* Updated data pack.

### v0.5
* Re-implemented Indev world type, with terrain gen ported from Indev 20100223.
* Indev world type includes 3 world types and 5 world themes.
* Indev world type includes configurable width, length, and height.
* All settings can be set in config/modernbeta.json file for servers.
* Updated data pack.

### v0.4
* Added client-side Alpha sunset render option.
* Removed custom config and replaced with AutoConfig/Mod Menu integration for rendering-related settings.
* Overhauled generation-related settings, which are now stored in level save data. Added world type customization screens to go with this. Server world gen settings should still be changed by the config/modernbeta.json file but changes will only apply to initial world creation as the settings will then be stored in the save file.

### v0.3.3
* Fixed crash on MacOS, thanks comp500!

### v0.3.2
* Replaced freeze top layer feature with Beta port. Initial snow and ice generation should be Beta accurate now. You may see patches of snow outside of cold biomes again!
* Fixed sand beach generation bug.
* Removed biome tint from sugar cane, now render in their original light-green color.
* Changed water colors for all biomes to original-ish indigo color.
* Updated data pack files are included with this release.

### v0.3.1
* Fixed issue where ravines generated incorrectly.
* Cave generation seed is now set correctly when using Alpha or Skylands worldtype.

### v0.3
* Re-implemented Beta cave gen, tested on 404, panorama (2151901553968352745) seeds.
* Re-implemented Beta temperature/humidity color shift for tall grass. Comparison: https://i.imgur.com/2x3lopN.png
* Added 'Alpha Plus' configuration option, enable to generate both regular and winter Alpha biomes in the same world.
* Added fixed seed configuration option for use on servers with Modern Beta. Set to server seed to generate the correct temperature/humidity noisemaps for grass/foliage colormaps and sky colors.
* Releases will now include a data pack containing the biome and feature worldgen files used in Modern Beta, as a separate download. Customize biomes and add the data pack during world creation to apply changes.

### v0.2.1
* Re-implemented client-side temperature/humidity noise-based Beta grass colors. Texture packs like this one are possible again!
* Fixed issue with config file not being created.

### v0.2
* Added Skylands world type, a re-implementation of Beta sky dimension terrain generator. Uses Beta biome provider.
* Added Alpha world type, a re-implementation of Alpha 1.1.2_01 terrain generator. Uses a new Alpha biome provider and Alpha-based tree decorator.
* Added new config option, 'alpha-winter-mode'. Set to true to generate winter worlds!
* Regular oceans now generate by default in Beta world type. The 'generate-oceans' option should still be set to get lukewarm, warm, cold, and frozen oceans.
* Added temporary fix for floating structures.
* Fixes for configuration files, in particular one where the folder and file would not generate in server folders.

### v0.1
* Initial release.
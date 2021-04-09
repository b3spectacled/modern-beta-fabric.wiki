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


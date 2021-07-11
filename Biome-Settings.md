Configuration settings can be found in `config/modern_beta/biome_config.json`.

Biome settings are stored per-world in the level.dat file. Settings that are not present in the level.dat file (e.g. settings that are added in a newer version of the mod) will default to the value in the configuration file.

Please note that while Modern Beta adds many classic biomes, none generate with the vanilla overworld biome source; biome generation in vanilla worlds should not be affected whatsoever.

## Table of Contents

* [Beta](https://github.com/b3spectacled/modern-beta-fabric/wiki/%5B1.16%5D-Biome-Settings#beta)
* [Single](https://github.com/b3spectacled/modern-beta-fabric/wiki/%5B1.16%5D-Biome-Settings#single)
* [Vanilla](https://github.com/b3spectacled/modern-beta-fabric/wiki/%5B1.16%5D-Biome-Settings#vanilla)

### biomeType

Options: `beta`, `single`, `vanilla`

## Beta

![Glacier with Beta biome generation](https://i.imgur.com/i6Wh36U.png)

Generates Beta biomes using noise-based temperature/humidity climate map.  Ocean biomes can be assigned to bodies of water.

Users can specify which biomes generate for a particular climate range.

**Options:** Fully-qualified biome identifier (e.g. `minecraft:forest`, `modern_beta:alpha`, etc.)
* `betaDesertBiome`
* `betaForestBiome`
* `betaIceDesertBiome`
* `betaPlainsBiome`
* `betaRainforestBiome`
* `betaSavannaBiome`
* `betaShrublandBiome`
* `betaSeasonalForestBiome`
* `betaSwamplandBiome`
* `betaTaigaBiome`
* `betaTundraBiome`
* `betaOceanBiome`
* `betaColdOceanBiome`
* `betaFrozenOceanBiome`
* `betaLukewarmOceanBiome`
* `betaWarmOceanBiome`

## Single

![Glacier with Single biome generation](https://i.imgur.com/5YFOTEf.png)

Generates a single biome.

Users can specify any biome, vanilla, modded, or datapack-based.

### singleBiome

**Options:** Fully-qualified biome identifier (e.g. `minecraft:forest`, `modern_beta:alpha`, etc.)

## Vanilla

![Glacier with Vanilla biome generation](https://i.imgur.com/YRlZuBe.png)

Generates Vanilla biomes using vanilla biome layers, without ocean biomes.  Ocean biomes can be assigned to bodies of water.

### vanillaBiomeSize

**Default:** `4`

Size of normal/land biomes.

### vanillaOceanBiomeSize

**Default:** `6`

Size of ocean biomes, if `generateOceans` option is enabled.

***

_Updated as of v2.2.0 (1.16.5/1.17.1)_
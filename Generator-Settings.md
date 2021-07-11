Configuration settings can be found in `config/modern_beta/generation_config.json`.

Generation settings are stored per-world in the level.dat file. Settings that are not present in the level.dat file (e.g. settings that are added in a newer version of the mod) will default to the value in the configuration file.

## Table of Contents

* [All Terrain Generator Options](https://github.com/b3spectacled/modern-beta-fabric/wiki/%5B1.17%5D-Generator-Settings#all-terrain-generator-options)
* [Infinite Terrain Generator Options](https://github.com/b3spectacled/modern-beta-fabric/wiki/%5B1.17%5D-Generator-Settings#infinite-terrain-generator-options)
* [Indev Terrain Generator Options](https://github.com/b3spectacled/modern-beta-fabric/wiki/%5B1.17%5D-Generator-Settings#indev-terrain-generator-options)
* [Beta Islands Terrain Generator Options](https://github.com/b3spectacled/modern-beta-fabric/wiki/%5B1.17%5D-Generator-Settings#beta-islands-terrain-generator-options)

## All Terrain Generator Options

### worldType

**Options:** `beta`, `skylands`, `infdev_611`, `infdev_415`, `infdev_227`, `indev`, `beta_islands`

Specifies which terrain generator is used to generate the world.

## Infinite Terrain Generator Options

### generateOceans

**Options:** `true`, `false`

**Available to:** `beta`, `alpha`, `infdev_611`, `infdev_415`, `infdev_227`, `indev`, `beta_islands`

Specify whether ocean biomes are assigned to bodies of water, for the purpose of generating ocean features, mobs, and structures.  

This does not affect the terrain generation in any way.

### generateOceanShrines

**Options:** `true`, `false`

Specify whether the Ocean Shrine structure generates.

## Indev Terrain Generator Options

### indevLevelType

**Options:** `island`, `floating`, `inland`

Specifies which Indev terrain generator is used to generate the world.

### indevLevelTheme

**Options:** `normal`, `hell`, `paradise`, `woods`

Specifies which Indev theme is used for the world.  Controls weather/time-related gamerules.

### indevLevelWidth

**Default:** `256`

Specify width of Indev world.  Should be adjusted in increments of 16.

### indevLevelLength

**Default:** `256`

Specify length of Indev world.  Should be adjusted in increments of 16.

### indevLevelHeight

**Default:** `128`, Max: `320`

Specify height of Indev world.  Should be adjusted in increments of 16.

### indevCaveRadius

**Default:** `1.0`, Min: `0.0`

Specify Indev cave radius multiplier.

## Beta Islands Terrain Generator Options

### centerOceanRadius

**Default:** `16` chunks

Center island radius in chunks.

### centerIslandFalloff

**Default:** `4.0`

Controls how quickly the center island transitions into ocean. Higher values mean more abrupt transitions.

### centerOceanRadius

**Default:** `64` chunks

Center ocean radius in chunks.

### centerOceanLerpDistance

**Default:** `16` chunks

Length of transition from center ocean to outer islands in chunks.

### outerIslandNoiseScale

**Default:** `300`

Controls outer island/ocean size. Higher values means more Beta terrain will be exposed and larger oceans.

### outerIslandNoiseOffset

**Default:** `0.25`

Controls the proportion of the outer islands/ocean. Higher values means more Beta terrain will be exposed.

***

_Updated as of v2.2.0 (1.16.5/1.17.1)_
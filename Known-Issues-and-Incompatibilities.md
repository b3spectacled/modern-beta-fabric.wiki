## Known Issues

* `/locate` and `/locatebiome` does not work for Ocean biomes and features. Currently a mod limitation.
* **Colormatic:** When using custom resource packs, smooth Beta biome colors may be overridden if the resource pack implements custom colormap properties for a particular block (e.g. /optifine/colormap/custom/grass_block.properties). 
  * _Workaround:_ Delete the custom colormap property files so _Colormatic_ falls back to the vanilla color provider.

## Mod Incompatibilies

* **Hydrogen:** Causes a world generation crash when _Modern Beta_ attempts to replace biome data with ocean biomes. The `generateOceans` option is disabled when Hydrogen is installed.
* **Tic-tacs**

***

_Updated as of v2.2.0 (1.16.5/1.17.1)_
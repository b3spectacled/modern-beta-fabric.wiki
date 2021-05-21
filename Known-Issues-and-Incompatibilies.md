## Known Issues

* **Colormatic:** When using custom resource packs, smooth Beta biome colors may be overridden if the resource pack implements custom colormap properties for a particular block (e.g. /optifine/colormap/custom/grass_block.properties). 
  * _Workaround:_ Delete the custom colormap property files so _Colormatic_ falls back to the vanilla color provider.

## Mod Incompatibilies

* **Hydrogen:** Causes a world generation crash when _Modern Beta_ attempts to replace biome data with ocean biomes. 
  * _Workaround:_ Turning off the _Generate Oceans_ option should allow the world to generate.
* **Tic-tacs**
* **Mobs Main Menu**
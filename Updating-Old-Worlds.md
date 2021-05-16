It is possible to update original Alpha/Beta worlds to 1.16+ and generate new contiguous terrain with this mod.  [MCA Selector](https://github.com/Querz/mcaselector) is required.

### Instructions

1. Backup the original world.

2. Before the level conversion, store your current inventory in a chest if you wish to retain it, since the level.dat file must be replaced.

3. Update the original world to the current vanilla version of Minecraft.  There are guides for this for a given world format and will not be covered here.

4. Using this mod, generate a new world with your original world's seed and world settings.

5. Replace your original world's level.dat with the level.dat file of the new duplicate world you just created.  This will delete your current inventory if you have not stored it, per the earlier step.

6. Open your original world's region folder with MCASelector.  Go to Tools -> Change fields.

7. In MCASelector's Change NBT dialog, put -1 in the Biome field.  Uncheck 'Apply to selection only' and toggle 'Force'.  Click OK.  This will set all biomes in all existing chunks to -1, an invalid biome id, which will force the game to reassign all biomes using the settings from the level.dat file you imported.

8. Open your world and using Creative/Spectator mode and the debug screen, check that the biomes have been reassigned correctly.  You may also want to fly to new chunks to ensure that they generate correctly as well.
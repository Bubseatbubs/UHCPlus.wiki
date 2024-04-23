# When New Versions Come Out
When Minecraft updates and adds new content, several parts of the datapack that contain specific blocks will be out of date. Update the following files whenever Minecraft updates:
- Ensure that all custom tags have been updated to the current version, as new blocks, entities, items, and other features will be added to Minecraft.
- Similarly, all vanilla loot tables that have been modified by the datapack to remove Enchanted Golden Apples (or add some kind of loot) should be updated to still reflect the current Minecraft version.
- While not updating as frequently, the vanilla worldgen changes should be looked at from time to time.
- Whenever data formats of entities or blocks change, affected structure files will need to be updated.

# Files to Update
Adding new content to the datapack will more often than not require a change somewhere else in the datapack. The following list specifies some files that will need updated, and what to update:
- Add new scoreboards to `uhcp:load`. Follow the formatting style guide for how they should look.
- Whenever a new setting is added, ensure that it has a default value. This can be done within `uhcp:load` and `uhcp:load/scores`, which handle specifying the default value for a setting.
- Some settings scores are retained in `uhcp:start` to be restored in the case of a reset. Relevant scores are reset directly in `uhcp:reset`.
- Other things that should be initialized in `uhcp:load` include teams, bossbars, and respective formatting displays for teams, scoreboards, and bossbars that ***do not*** change over the course of the game.
- Whenever any custom recipe is added that is usable by any player at the start of the game, update the file `advancement/base_recipes`'s rewards to include the new recipe.
- Whenever any tag is added to a player that should NOT be persistent between games, and is not removed immediately within the function it is added within, it should be removed in the functions: `uhcp:reset`, `uhcp:left/lobby`, and `uhcp:left/spectator`.
- Similarly, any scoreboard value that is changed for a player must be reset in `uhcp:reset`, and sometimes `uhcp:left/lobby` and `uhcp:left/spectator`. If you change an objective that is already reset, then there is no need to add it to the reset function. Many scoreboards need to be set or reset in the `uhcp:start` function as well.
- Effects that should end on player death (eg. Titan Spinal Fluid) should be added to `uhcp:kill/death`.
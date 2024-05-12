# When New Versions Come Out
When Minecraft updates and adds new content, several parts of the datapack that contain specific blocks will be out of date. Update the following files whenever Minecraft updates:
- Ensure that all custom tags have been updated to the current version, as new blocks, entities, items, and other features will be added to Minecraft.
    - This is especially important for `all_blocks.json`, `titan_can_break.json`, `no_hitbox_blocks.json`, and `non_solid_blocks.json`.
    - `arachne_can_break.json` should always include everything that `titan_can_break.json` includes, except for `minecraft:cobweb`.
- Similarly, all vanilla loot tables that have been modified by the datapack to remove Enchanted Golden Apples (or add some kind of loot) should be updated to still reflect the current Minecraft version.
- While not updating as frequently, the vanilla worldgen changes should be looked at from time to time.
- Whenever data formats of entities or blocks change, affected structure files will need to be updated.

## List of Blocks to remove from Block Tags files:
Make sure that the following blocks are **NOT PRESENT** in `breakable.json` when it is updated. `breakable.json` is used for all blocks that can be replaced/broken by various effects.
   `"minecraft:barrier",
    "minecraft:bedrock",
    "minecraft:end_portal",
    "minecraft:end_portal_frame",
    "minecraft:end_gateway",
    "minecraft:command_block",
    "minecraft:repeating_command_block",
    "minecraft:chain_command_block",
    "minecraft:structure_block",
    "minecraft:jigsaw",
    "minecraft:reinforced_deepslate"`

Make sure that the following blocks are **NOT PRESENT** in `titan_can_break.json` when it is updated. `titan_can_break.json` is used for blocks that Titans can break. `arachne_can_break.json` should always include everything that `titan_can_break.json` includes, except for `minecraft:cobweb`.
   `"minecraft:air",
    "minecraft:cave_air",
    "minecraft:void_air",
    "minecraft:barrier",
    "minecraft:bedrock",
    "minecraft:end_portal",
    "minecraft:end_portal_frame",
    "minecraft:fire",
    "minecraft:soul_fire",
    "minecraft:end_gateway",
    "minecraft:command_block",
    "minecraft:repeating_command_block",
    "minecraft:chain_command_block",
    "minecraft:structure_block",
    "minecraft:structure_void",
    "minecraft:jigsaw",
    "minecraft:moving_piston",
    "minecraft:light",
    "minecraft:reinforced_deepslate",
    "minecraft:obsidian",
    "minecraft:snow",
    "minecraft:water",
    "minecraft:lava"`

# Files to Update
Adding new content to the datapack will more often than not require a change somewhere else in the datapack. The following list specifies some files that will need updated, and what to update:
- **Please use `uhcp:time` for when you genuinely require something to run every tick.** `uhcp:time` only begins running once the game has begun. The only exception would be if your effect needs to run at all times, even when the game has not started yet.
- Add new scoreboards to `uhcp:load`. Follow the formatting style guide for how they should look.
- Whenever a new setting is added, ensure that it has a default value. This can be done within `uhcp:load` and `uhcp:load/scores`, which handle specifying the default value for a setting.
- Some settings scores are retained in `uhcp:start` to be restored in the case of a reset. Relevant scores are reset directly in `uhcp:reset`.
- Other things that should be initialized in `uhcp:load` include teams, bossbars, and respective formatting displays for teams, scoreboards, and bossbars that ***do not*** change over the course of the game.
- Whenever any custom recipe is added that is usable by any player at the start of the game, update the file `advancement/base_recipes`'s rewards to include the new recipe.
- Whenever any tag is added to a player that should NOT be persistent between games, and is not removed immediately within the function it is added within, it should be removed in the functions: `uhcp:reset`, `uhcp:left/lobby`, and `uhcp:left/spectator`.
- Similarly, any scoreboard value that is changed for a player must be reset in `uhcp:reset`, and sometimes `uhcp:left/lobby` and `uhcp:left/spectator`. If you change an objective that is already reset, then there is no need to add it to the reset function. Many scoreboards need to be set or reset in the `uhcp:start` function as well.
- Effects that should end on player death (eg. Titan Spinal Fluid) should be added to `uhcp:kill/death`.
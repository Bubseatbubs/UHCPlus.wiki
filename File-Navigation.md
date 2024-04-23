# Main Folders
Before creating any additional folders, ensure that there isn’t a folder that hasn’t already been created that covers a similar topic.
- `armaments`: Covers everything related to the Armament equipment type (check the UHC+ Dev Sheet to see a full list)
- `arrow_limit`: Covers everything related to the Arrow limit.
- `augments`: Covers everything related to Augments.
- `border`: Covers everything related to the shrinking Worldborder.
- `compass`: Covers everything related to the Player Tracking Compass.
- `consumables`: Covers everything related to Consumable items (check the UHC+ Dev Sheet to see a full list)
- `day`: Covers everything related to changing the game to daytime after a set period of time.
- `dimensions`: Handles the dimensions closing.
- `end`: Handles the game end logic. Contains functions relating to `end.mcfunction`.
- `entity`: Manages entities (updating all the summoned entities)  and items (such as checking players right-clicking).
- `kill`: Handles the base player kill and player death logic.
- `lava`: Handles the rising lava.
- `left`: Manages players that leave and then rejoin the game to ensure that all `uhcp_game_time` logic works on the player, among other things.
- `load`: Functions related to `load.mcfunction`.
- `lobby`: Covers everything relating to the lobby.
- `mine`: When players mine ores that autosmelt, they gain XP that they would gain if they were to smelt the item.
- `pvp`: Covers the player grace period.
- `relics`: Covers everything relating to Relics (check the UHC+ Dev Sheet to see a full list).
- `reset`: Handles game reset logic (different from game end logic). Contains functions relating to `reset.mcfunction`.
- `settings`: Covers everything relating to the settings menu – most settings are handled externally by other systems.
- `start`: Handles game start logic; contains functions relating to `start.mcfunction`.
- `teams`: Handles team logic.
- `top`: Handles the `/trigger top` logic.

# Important sub-folders
## Armaments
- Armaments folders are denoted under their name.

## Augments
- `effects`: Contains everything relating to the effects of augments on players.
    - `gold`, `silver`, `prismatic`: Different tiers are separated into different folders.
        - Augment folders are denoted under their name.

## Consumables
- Consumable folders are denoted under their name.

## Settings
- `change`: When a setting is selected, it splits into a branch for each setting section. The branched files are stored here.
- `pages`: Contains the chat pages in the settings.
- Setting folders are denoted under their name.

## Titans
- `bossbar`: Contains functions relating to the Titan bossbars. Note that removing and creating the bossbars are in separate files.
- `spawn`: Handles the spawn logic for the Titans.
- Titan folders are denoted under their name.

## Relics
- Relics folders are denoted under their name.
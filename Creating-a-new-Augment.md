## Pre-Implementation
- Go to the [UHC+ Dev Sheet](https://docs.google.com/spreadsheets/d/1EZBzqX3FB3elUAF-4Ocw-vuc4CkP7Slby_ZEWI4_BNk).
- Add your augment to the sheet. Use an ID that is currently not in use. Note that gold augments begin at 0, silver augments begin at 100, and prismatic augments begin at 200. Ensure that you've added your augment to the correct sheet. All sheets can be found at the bottom.
![Image of UHC+ Dev Sheet](https://github.com/Bubseatbubs/UHCPlus/assets/28826021/eed2b63b-bc87-4240-b90f-8ba60be21142)

## Implementation
- Create your effect in `augments/effects/[tier]`. If your augment uses multiple functions, create a folder that contains all of your functions. The initialize function should be called `augments/effects/[tier]/[augment name]` (example: “Birds of a Feather,” which gives Wild Feathers at the start of the game, is located at `augments/effects/gold/birdsofafeather`).
- Refer to the ID within uhcp_augment to target players with the augment. For example, `@a[score={uhcp_augment=10}]` to refer to anyone who selected an augment with the ID of `10`.
- Avoid adding much, if anything, to the tick function. There are likely more efficient ways to constantly check, such as with advancements.

### Useful functions
There are already many functions that check for certain effects. Read over this area to check whether your effect can (or should) be added to one of these checks.
- Augments that have a timed effect (“At 30 minutes, gain…” or "Every 5 minutes, gain...") should be added to `uhcp:timer/timer`. DO NOT ADD TO `uhcp:tick`. Use the [Tick Calculator](https://mapmaking.fr/tick) to convert time to ticks. Example: `execute if score %time uhcp_game_time matches 9600 as @a[scores={uhcp_augment=18}] run function uhcp:augments/effects/gold/latelooter/haste`
- Augments that check for when you hurt an entity should be checked at `uhcp:augments/effects/hurt_entity`.
- Augments that check for when you kill an entity should be checked at `uhcp:augments/effects/killed_entity`.
- Augments that check for when you kill a hostile entity should be checked at `uhcp:augments/effects/killed_hostile_entity`.
- Augments that check for when you kill an player should be checked at `uhcp:augments/effects/killed_player`.

## Loot Table
Now, you must add your augment into the loot table so that is selectable. Go to `loot_tables/augments/sample_augment.json`. Copy this and import it into [Misode](misode.github.io) or [MCStacker](mcstacker.net).
- Alter the set_name function to the augment’s name. Change the color to be the same as the augment tier. [Gray = Silver, Gold = Gold, Aqua = Prismatic]
- Alter the set_lore function to the augment’s description. If you are using Misode, it will show how the lore will look in game. Formatting:
  - **Gray** – Default color.
  - **White** – Item names.
  - **Yellow** - Potion effects.
  - **Blue** – Entities.
  - **Dark Purple** – Enchantments.
  - **Dark Red** – Warnings.
  - **Light Purple** – Other special, important effects. Used subjectively.
- Alter the set_custom_data function so that augment equals the augment’s ID. Keep everything else the same. Example: Netherborn’s custom data is: `{uhcp_augmentselect:1b,augment:214s}`.
- Within the "conditions" area, find the line `"minecraft:custom_data": "{augment:-1s}"`. Alter the augment number to be the same as the augment's ID. This will prevent the augment from appearing more than once when players roll for augments. Example: Netherborn would read: `"minecraft:custom_data": "{augment:214s}"`

## Remaining Functions
- If the augment has an effect when the game begins, add it to `uhcp:augments/effects/init`. Example: `execute if score @s uhcp_augment matches 212 run function uhcp:augments/effects/prismatic/laststand`
- Add the augment to the respective `uhcp:augments/announce` function. Example: `execute as @a if score @s uhcp_augment matches 104 run tellraw @a[tag=UHCP_AugmentAnnounce,limit=1] [{"selector":"@s","color":"blue"},{"text":" selected","color":"white"},{"text":" Magician","color":"gold"},{"text":"!","color":"white"}]`
- Test the augment in game. Select the proper augment tier in the settings, then run `/function uhcp:start`. Afterwards, run `/function uhcp:augments/test_roll` until you roll your augment. See if it works!
    - Alternatively, set your `uhcp_augment` score to the matching ID **AFTER** selecting an augment.
    - Settings begin to break after running `/function uhcp:start` multiple times in succession. To avoid this, run `/function uhcp:reset` between each start.
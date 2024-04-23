# Scoreboard
## Objectives
All Scoreboard objectives should be prepended with `uhcp` and should be written in camel case. Scoreboard objectives should
be defined in the function `uhcp:load`. Examples:
- `uhcp_initStatus`
- `uhcp_leave`
- `uhcp_ready`
- `uhcp_timer`

Some Scoreboard objectives are a part of a category. This category is prepended after `uhcp`, but before the name of the
objective. The following categories are:
- `aug` – Used for all objectives that are related to augments (an exception is uhcp_augments). Examples include `uhcp_aug_tier`, `uhcp_aug_count`, `uhcp_aug_patron`.
- `lava` – Used for all objectives that are related to the lava system. Examples include `uhcp_lava_maxHeight`, `uhcp_lava_height`, `uhcp_lava_time`.
- `motion` – Used for all objectives relating to motion.
- `titans` – Used for all objectives relating to titans. Examples include `uhcp_titans_timer`, `uhcp_titans_ID`.
- `top` – Used for the top system.

## Player Names
Conversely, scoreboard dummy players that are used to keep track of specific values without tying to a specific player should
be formatted to be prepended with “%” at the start. Examples:
- `%tier` in `uhcp_aug_tier`
- `%titans` in `uhcp_initStatus`
- `%players` in `uhcp_game_display`
- `%border` in `uhcp_game_display`

## Settings
All settings should be added to uhcp_settings.
- The current value should be formatted as above (`%pvp` in `uhcp_settings`).
- The default, initialized value should be the same as the current value, but with `_def` appended to the end (`%pvp_def` in `uhcp_settings`).
- Retained settings (set in `uhcp:start`) are appended with `_retain` (`%pvp_retain` in `uhcp_settings`).

# Tags
Tags are similar to Scoreboard objectives for formatting, but are instead prepended with “UHCP” rather than “uhcp”. Tags should be formatted in Pascal Case.
Examples include:
- `UHCP_BeeTarget`
- `UHCP_IsTeleporting`
- `UHCP_ChoosingItem`
- `UHCP_Lock`
- `UHCP_SLBlock`
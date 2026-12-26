# ChronoBorder

[Download 1.0.0](https://github.com/Tokinnsss/ChronoBorder/releases/tag/v1.0.0) · [Issues](https://github.com/Tokinnsss/ChronoBorder/issues)

Expand the world border together. Every world starts small. Players pool resources into a shared vault, and each completed stage pushes the border outward for everyone.

## Features

- Stages per world. Overworld, Nether and End each have their own border, start size, maximum size and chain of stages. Every stage can require several items (materials or item tags) and expand the border by its own step.
- Shared vault. Players drop items into a chest-style GUI. Matching items count (enchanted, renamed and damaged ones too), extra items go back to whoever deposited them. Progress never decays.
- Smooth expansion. The border grows at a configurable speed (default: 500 blocks per 60 seconds) with a boss bar showing progress.
- Celebration. When a stage completes, everyone online sees a title, gets short Darkness and Slowness effects, hears an explosion and sees particle effects. All of it is configurable.
- Top contributors. The top 3 of every stage get rewards per world and stage: XP levels, items, commands and titles shown in chat. Offline players receive rewards on their next login.
- Drawn menus. All menus are pixel-art screens delivered by a built-in resource pack. The plugin builds the pack and hosts it itself, so no external hosting is needed.
- Admin tools. Force-complete, roll back, reset a stage or a whole world, see who deposited what, give titles, reload.
- Languages. English, Russian and Ukrainian, optionally per player client language. Add your own lang/<code>.yml.
- PlaceholderAPI support (optional).

## Commands

- `/cb` — open the menu
- `/cb deposit [world]` — open the vault directly
- `/cb info [world]` — progress in chat
- `/cb titles, /cb title <id|off>` — titles
- `/cb admin complete <world>` — force-complete the current stage
- `/cb admin rollback <world>` — roll back the last stage (the border shrinks)
- `/cb admin reset <world>` — reset the current stage's progress
- `/cb admin resetall <world> confirm` — return the world to stage 1
- `/cb admin contributors <world> [stage]` — who deposited what
- `/cb admin givetitle <player> <id>` — give a title
- `/cb admin reload` — reload config and languages
Permissions: chronoborder.use (everyone by default), chronoborder.admin (operators).

## Placeholders

- %chronoborder_title%, %chronoborder_stage_<world>%, %chronoborder_stages_<world>%, %chronoborder_radius_<world>%, %chronoborder_max_<world>%, %chronoborder_progress_<world>%

## Resource pack

- The menus need the built-in resource pack, which is required on join. The plugin serves it on port 25600 (resource-pack.port). Open this port in your firewall, or set resource-pack.public-url if you host the pack yourself. Custom graphics can be dropped into plugins/ChronoBorder/pack-overrides/.

## Requirements

- Paper or Purpur 1.21.4+, tested on Purpur 26.3
- Java 21+
- PlaceholderAPI (optional)

## Downloads

This repository contains documentation and release files. Download the following assets from the release page.

- `ChronoBorder-1.0.0.jar`

## Gallery

![ChronoBorder 1](gallery/1.jpg)

![ChronoBorder 2](gallery/2.jpg)

![ChronoBorder 3](gallery/3.jpg)

![ChronoBorder 4](gallery/4.jpg)

## License

All Rights Reserved.

# Assets folder

This folder is a dedicated repository for game assets (JPEG renders, PNG samples, spritesheets, tilesets, etc.). It's organized by category and can be extended with skills later to automate asset creation.

## Structure overview

- `characters/` – humanoid characters: adult male/female, children, toddlers, elderly, NPCs
- `creatures/` – pets, wild creatures, boss monsters
- `items/` – weapons, shields, consumables, materials, treasure, tools, accessories
- `worlds/` – terrain tiles/props/decorations, vegetation, buildings, furniture, props
- `environments/` – skies, water, weather effects
- `ui/` – icons (items, status, actions), buttons, fonts, HUD, menus
- `fx/` – particles, magic, impacts, environmental effects
- `audio/` – SFX (UI, combat, world) and music (BGM, ambience)
- `animations/` – idle, walk, run, attack, hurt, death, interaction clips
- `materials/` – textures, palettes, shader graphs
- `tilesets/` – overworld, interior, caves, water tile collections
- `vfx/` – spritesheets and trails for visual effects
- `concepts/` – concept art references for characters, worlds, items, palettes
- `reference/` – sample files and moodboards
- `templates/` – sprite grids, tile rules, pixel standards

## Naming conventions

- Use lowercase kebab-case for all folder and file names; number variants with a two-digit suffix: `tony-01.jpeg`, `npc-guard-02.jpeg`.
- Character reference renders (`characters/`): full-body A-pose or T-pose, low-poly flat-shaded style, plain mid-grey studio background (never white). One character per file; additional angles/variants get their own numbered file.
- Prefix character assets with their role: `adult-male-idle.png`, `child-girl-run.png`.
- Prefix item assets with category: `weapon-sword.png`, `consumable-potion.png`.
- Tilesets: `overworld-grass-01.png`, `interior-wall-stone.png`.
- UI icons: `icon-heart.png`, `icon-bag.png`.
- Character reference renders use one extension throughout (`characters/` are all `.jpeg`); do not mix `.jpg` and `.jpeg`.

## Next steps

- Agent skills live in `.agents/skills/`: `lowpoly-character-refs` (humanoid renders) and `lowpoly-asset-refs` (creatures, items, props, buildings, vegetation, vfx — mapped to the Thrones of Elyndra Roblox game's `assets/` slots).
- Full-body character renders: `.jpeg` (as already in `characters/`). Use `.png` for spritesheets, tilesets, UI icons, and anything needing transparency.
- Keep an eye on file sizes; compress large spritesheets when possible.

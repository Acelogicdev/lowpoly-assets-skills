---
name: lowpoly-asset-refs
description: Generate 2D reference renders for non-character asset categories in this repo (creatures, items, worlds, environments, tilesets, vfx, concepts) to match the Thrones of Elyndra Roblox game. Use when adding or reviewing prop, creature, weapon, building, or vegetation references that will become .rbxm templates in D:\work\github\game\Thrones-of-elyndra.
---

# Low-poly Asset References for Thrones of Elyndra

`Thrones of Elyndra` (Roblox, repo sibling `D:\work\github\game\Thrones-of-elyndra`) consumes 3D templates as `.rbxm` in `assets/`. This repo only produces the **2D reference render** for each asset; a modeller or importer turns it into a rig/mesh `.rbxm`.

## What the game already has (do not duplicate)

Check before generating anything: a reference is only useful if the matching `.rbxm` slot is still empty.

| Game slot (`assets/...`) | Already filled | Still empty |
|---|---|---|
| `server/TreeTemplates` | conifer, broadleaf, dead (27 meshes) | — |
| `server/RockTemplates` | MossBoulder | more rock variants |
| `server/BushTemplates` | Bush | — |
| `server/GrassTemplates` | — | grass tufts |
| `server/PropTemplates` | — | signs, crates, barrels, fences, lanterns, campfire |
| `server/Buildings` | — | house, blacksmith, merchant tent, well, tower pieces |
| `server/MonsterRigs` | 8 store rigs + wolf variants | new per-theme monsters (see game `docs/MONSTER_LANTAI.md`) |
| `shared/Weapons` | medieval_sword | bow, staff, scepter, axe, shield |
| `shared/Vfx` | — | slash, impact, magic spritesheets |
| `shared/Fish` | Fish | more fish sizes/species |

Tower themes that drive palettes: Padang Gema (green-gold), Hutan Bisikan (dark green), Rawa Kabut (blue-green), Gurun Pasir Merah (orange), Ngarai Batu (sand), Tundra Beku (ice), Hutan Kristal (purple-blue), Kaldera Abu (red-black), Reruntuhan Langit (gold-blue), Takhta Bintang (cosmic purple).

## House style

Same base as characters (see `lowpoly-character-refs`): low-poly flat-shaded facets, solid muted colours, plain dark-grey studio background (corner RGB ~42–47), no scene, no text.

Add per category:
- **Items / weapons**: 3/4 view, single object centred, roughly square framing; show the business end toward camera. Name files `weapon-*`, `shield-*`, `consumable-*`, `material-*`.
- **Props**: 3/4 view, one prop per file, ground contact visible (soft shadow). These become `PropTemplates` / `Buildings` — keep silhouettes readable at 20–60 studs.
- **Vegetation** (trees, bushes, grass): upright, full height visible, trunk/base at bottom edge; match the game's kind buckets (`conifer`, `broadleaf`, `dead`).
- **Creatures**: quadruped/bird/etc. in neutral standing pose facing 3/4 left or right, feet on the ground line; these become `MonsterRigs` — avoid overlapping limbs so rigging stays possible.
- **VFX / spritesheet concepts**: transparent PNG grid on a checkerboard note in the filename, e.g. `vfx-slash-sheet-01.png`; keep colours neon-bright since they render additive in-game.

## Scale cues (Roblox studs)

State the target height in the file's sibling note or commit message so the modeller scales right: trees 20–64, bushes 3.5–7, props 2–12, weapons ~5, small monsters 3–6, bosses 10–15.

## Generation prompt template

```
low poly 3D asset render, single <CATEGORY ITEM: e.g. wooden merchant tent>,
<theme palette, e.g. muted earthy greens and canvas beige>,
flat solid-color shading, visible polygon facets,
plain dark grey studio background, soft floor shadow,
<framing: 3/4 view, object centered, full height visible>, no text
```

Negative prompt (same as characters): `photorealistic, smooth shading, gradient, texture detail, text, watermark, cropped edges`.

## Review checklist

- [ ] Category folder matches the table above and the game slot is actually empty.
- [ ] Dark-grey background, flat facets, muted palette consistent with the target tower theme.
- [ ] Silhouette reads at game scale; no overlapping limbs/props that block rigging.
- [ ] `.jpeg` for renders (`.png` only for spritesheet concepts with transparency).
- [ ] Commit message: `Add <category> reference (<item>) for <game slot>`.

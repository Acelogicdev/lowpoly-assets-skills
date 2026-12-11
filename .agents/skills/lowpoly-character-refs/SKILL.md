---
name: lowpoly-character-refs
description: Generate or place low-poly character reference renders in this assets repo (characters/). Use when adding, naming, reviewing, or batch-generating humanoid character references (adults, children, toddlers, elderly, NPCs) so every render matches the existing house style.
---

# Low-poly Character Reference Renders

This repo stores **2D reference images only** (JPEG/PNG), not 3D models. `characters/` holds one full-body render per character, used later as the target look for modelling and palette work. All existing character renders are `.jpeg`; keep that format unless transparency is required.

## House style (match it exactly)

- Low-poly 3D render look: visible flat-shaded facets, solid-colour fills, no smooth gradients, no textures.
- Earthy, muted palette (olive, khaki, brown, tan, desaturated accents). One dominant hue per character plus a neutral base layer.
- Full body, head to boots, standing A-pose or T-pose, arms slightly out, facing 3/4 toward camera.
- Plain grey studio background with soft floor shadow and a faint grid; no props, no text, no watermark.
- Portrait framing roughly 3:4, character centred, feet near the bottom edge, headroom above.
- Consistent light scale across characters: same eye-height feel for the same age group (adult vs child vs toddler).

## Where files go

```
characters/
  adult-male/      adult-female/    child-boy/     child-girl/
  toddler/         elderly/         npc-guard/     npc-merchant/
```

- Use the existing folder for a character; do not invent new top-level folders.
- Named characters keep their name: `tony.jpeg`, `alice.jpeg`, `anton.jpeg`.
- Role/NPC characters are numbered: `npc-guard-01.jpeg`, `npc-merchant-02.jpeg`.
- Variants (side view, back view, outfit swap) get their own numbered file: `tony-02.jpeg`. Never overwrite the first render.
- Lowercase kebab-case everywhere. `.jpeg` for renders, `.png` only if transparency is needed.

## Before adding a new character

1. Check the folder is not already taken and pick an age/role slot that is still thin (see `git ls-files characters`).
2. Give the character 2–3 identifying traits so it reads instantly at game scale: silhouette, one strong colour, one prop (backpack, staff, apron, badge).
3. Keep faces simple; low-poly flat shading, not photoreal detail.

## Generation prompt template (ComfyUI / image models)

```
low poly 3D character render, full body A-pose, facing 3/4 view,
<CHARACTER: age, build, outfit, one prop>,
muted earthy palette, flat solid-color shading, visible polygon facets,
plain grey studio background, soft floor shadow, subtle grid floor,
portrait 3:4, character centered, feet near bottom edge, no text
```

Keep the negative prompt stable across the batch: `photorealistic, smooth shading, gradient, texture detail, text, watermark, cropped limbs, extra fingers`.

## Review checklist (reject if any fail)

- [ ] Full body visible; nothing cropped at top or bottom.
- [ ] Flat facets / solid colours, not smooth or painterly.
- [ ] Grey studio background, no scene or props.
- [ ] Palette stays muted/earthy and differs from neighbours in the same folder.
- [ ] Background is a plain grey studio tone (no scene, no props) and **not pure white** — check corner pixels are mid-grey, roughly RGB 90–160.
- [ ] File format matches the folder's existing files: character renders are `.jpeg` (all current ones are). Never mix `.jpg`/`.jpeg`, and use `.png` only when transparency is required.
- [ ] File name and folder follow the rules above; commit message: `Add <role> character reference (<name>)`.

## Background must be grey, not white

Every accepted render has a dark-to-mid grey studio background with a soft floor shadow. White or near-white backgrounds break the set and make cut-out work inconsistent. Measured corner values of the current set are around RGB 42–47, mid-frame around 65–70 — aim for that range.

- When generating: keep `plain grey studio background` in the prompt and add `white background` to the negative prompt.
- Quick check before committing (PowerShell):

```powershell
Add-Type -AssemblyName System.Drawing
$b = [System.Drawing.Bitmap]::FromFile((Resolve-Path characters/adult-male/tony.jpeg))
$px = $b.GetPixel(10, 10); $b.Dispose(); "corner RGB: $($px.R) $($px.G) $($px.B)"
```

If the corner is above ~200 per channel, regenerate or recolour the background to grey before committing. A corner below ~30 usually means the background came out too dark; nudge it back toward the 40–70 range.

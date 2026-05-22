---
name: generate2d-assets-clean-align
description: "Unified 2D game asset skill for image-generated sprites, animation sheets, prop packs, map props, layered maps, side-scroller stages, RPG/tactical maps, background cleanup, original-resolution QA, frame alignment, transparent PNG export, animated WebP previews, map previews, collision metadata, and engine-ready scene hooks."
---

# Generate 2D Assets Clean Align

Use this single skill for 2D game visual asset work. It intentionally replaces the older split sprite/map generation skills. Do not invoke or recreate those older skill folders. Route both sprite and map requests here.

## Route The Request

Choose one lane first:

- `sprite_lane`: characters, enemies, NPCs, creatures, spell/projectile/impact FX, animation sheets, transparent props, prop packs, cleanup, frame splitting, frame alignment, WebP/GIF preview.
- `map_lane`: top-down maps, RPG towns/routes/dungeons, tactical maps, tower-defense scenes, side-scroller stages, parallax layers, battle backgrounds, tilemaps, layered previews, collision/zones/scene hooks.
- `combined_lane`: playable maps that need generated props or sprites. Build map structure first, then create reusable sprites/props with the sprite lane, and finally compose previews/metadata.

## Non-Negotiables

- Use built-in `image_gen` for every creative raw visual asset.
- Do not create requested raw art with Three.js, Canvas, SVG, HTML/CSS, PIL shape drawing, procedural geometry, placeholder primitives, or code-rendered screenshots.
- Scripts are deterministic processors only: cleanup, splitting, alignment, extraction, transparent export, preview composition, metadata, validation, and engine wiring.
- Write creative prompts manually. Do not use scripts to generate creative art prompts.
- Preserve original generated resolution when visual quality matters. Create separate engine-scale exports when needed.
- Prefer animated WebP over GIF unless GIF is explicitly required.
- Keep raw sprite/prop sheets on a solid `#FF00FF` background unless the user asks for a different workflow.
- For any visual reference from a local file, call `view_image` before using it as a reference.
- Save prompts next to generated assets as `<asset>.prompt.txt` or in manifest metadata.

## Sprite Lane

Use for self-contained sprites, animation sheets, transparent props, FX, and prop packs.

Infer:

- `asset_type`: `player` | `npc` | `creature` | `character` | `spell` | `projectile` | `impact` | `prop` | `summon` | `fx`
- `action`: `idle` | `walk` | `run` | `attack` | `shoot` | `cast` | `jump` | `hurt` | `hover` | `charge` | `impact` | `explode` | `death`
- `view`: `topdown` | `side` | `3/4`
- `sheet`: `2x2` | `2x3` | `2x4` | `3x3` | `3x4` | `4x4` | `custom_grid`
- `anchor`: `center` | `bottom` | `feet`
- `art_style`: `pixel_art` | `retro_pixel` | `pixel_inspired` | `clean_hd` | `map_style` | `project-native`

Read these only when needed:

- `references/sprites/modes.md` for ambiguous sprite modes.
- `references/sprites/prompt-rules.md` for strict prompt wording.

Sprite guardrails:

- Generate one coherent action family per raw sheet.
- Do not ask `image_gen` for unrelated action rows such as idle/run/shoot/jump in one raw hero sheet.
- Do not use raw single-row strips such as `1x4`, `1x6`, or `1x8` for animated bodies. Generate multi-row grids first, QC them, then assemble runtime strips/atlases deterministically.
- Default 4-frame body actions to `2x2`, 6-frame body actions to `2x3`, 8-frame body actions to `2x4`, 9-frame loops to `3x3`, and 12-16 frame actions to `3x4` or `4x4`.
- For controllable heroes, keep attack/shoot/cast body sheets body-only. Generate slash arcs, muzzle flashes, projectiles, impacts, and detached dust as separate FX/projectile/impact sheets.
- Keep body centerline, feet/bottom anchor, scale, and safe padding stable across frames.
- If magenta fringes show through, use color-distance cleanup plus transparent-edge fringe cleanup, not only hard-threshold cleanup.
- If animation jitters, compare direct split, bbox center/feet alignment, and alpha-mask similarity alignment. Keep comparison HTML for judgment.

Useful sprite scripts:

```bash
python scripts/sprites/make_layout_guide.py --rows 3 --cols 3 --cell-width 384 --cell-height 384 --output <run-dir>/references/3x3-layout-guide.png
python scripts/sprites/process_3x3_alignment_variants.py --input <raw.png> --output-dir <run-dir>/processed
python scripts/sprites/generate2dsprite.py process --help
```

## Map Lane

Use for 2D maps, stages, scenes, parallax backgrounds, tilemaps, layered previews, and engine metadata.

Choose `map_mode` first:

- `tile_mode`
- `scene_mode`
- `side_scroll_mode`
- `grid_mode`
- `room_chunk_mode`
- `baked_scene_mode`

Then choose:

- `visual_model`: `baked_raster` | `layered_raster` | `tilemap` | `layered_tilemap` | `parallax_layers`
- `runtime_object_model`: `none` | `separate_props` | `platform_objects` | `y_sorted_props` | `interactive_scene_objects` | `foreground_occluders` | `scene_hooks`
- `collision_model`: `none` | `coarse_shapes` | `precise_shapes` | `tile_collision` | `polygon_walkmesh` | `trigger_zones`
- `engine_target`: `raw_canvas` | `Phaser` | `Tiled_JSON` | `LDtk` | `Godot_TileMap` | `Unity_Tilemap` | `project-native`

Read these only when needed:

- `references/maps/map-strategies.md` for genre-to-map-mode routing.
- `references/maps/layered-map-contract.md` for layered/playable map contracts.
- `references/maps/prop-pack-contract.md` for prop pack extraction and classification.

Map guardrails:

- For playable maps, stages, rooms, prototypes, or engine scenes, do not ship only a single baked image unless the user explicitly asks for a flat background.
- A base/background/foundation image must not bake in runtime-controlled props, interactables, hazards, doors, gates, pickups, actors, foreground occluders, or collision-bearing objects.
- Generate foundation/base art first, then use visual reference handoff to make an in-world reference mockup, then generate separate final props/platforms/objects and metadata.
- For side-scroller/platformer/parallax requests, lock `side_scroll_mode`, choose a canonical `stage_canvas` first, and keep `sky`, `far_bg`, `mid_bg`, `near_bg`, optional `foreground_overlay`, stage reference, and preview on the same size/aspect/framing.
- Do not treat one full-width side-view image as a complete playable stage unless the user asked for flat/non-parallax background only.
- Store collision, walk bounds, camera bounds, zones, exits, spawn markers, triggers, and render order as structured data separate from pixels.

Useful map scripts:

```bash
python scripts/maps/compose_layered_preview.py --help
python scripts/maps/extract_prop_pack.py --help
```

## Prop And Object Classification

Before generating reusable map props or objects, classify each candidate:

- `compact_prop`: rocks, shrubs, barrels, crates, lamps, small signs, pots, debris, small ornaments.
- `wide_or_long_object`: platforms, floor pieces, bridges, wall runs, fence rows, long traps, roads, pipes, ledges.
- `tall_or_large_object`: large trees, gates, towers, buildings, banners, doors, statues.
- `collision_bearing_object`: walkable edges, build pads, doors, checkpoints, gates, hazards, editor handles.
- `tileset_or_strip_piece`: repeatable tiles, caps, corners, slopes, tops, sides.

Use square `2x2`, `3x3`, or `4x4` prop packs only for compact props. Use one-by-one generation, strips, custom wide cells, tile/object layers, or engine-native objects for floors, platforms, bridges, walls, ladders, gates, doors, long hazards, wide/tall props, and collision-aligned objects.

## Workflow

1. Inspect the target project or infer from the user request.
2. Route to `sprite_lane`, `map_lane`, or `combined_lane`.
3. Choose the smallest useful output contract.
4. Write image prompts manually and generate raw images with built-in `image_gen`.
5. Process generated images with the relevant scripts.
6. Produce transparent exports, previews, manifests, collision/zone metadata, or engine scene files as required.
7. Verify by inspecting output resolution, alpha, frame alignment, edge touching, JSON parseability, and preview composition.
8. For browser/game integrations, verify the actual rendered result, not only files.

## Output Checklist

- Raw generated image path.
- Prompt text saved beside the asset or in manifest.
- Processed transparent PNGs or layered map images.
- Preview artifact: WebP/HTML for sprites, composed preview for maps.
- Metadata: anchors, frame size, collision, zones, placements, render order, or engine scene hooks as applicable.
- QA notes: what was visually inspected, what scripts ran, what remains unverified.

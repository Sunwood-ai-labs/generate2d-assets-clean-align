# Generate 2D Assets Clean Align

Codex skill for image-generated 2D game assets: sprites, animation sheets, prop packs, layered maps, side-scroller stages, cleanup/alignment, previews, and scene metadata.

The skill entrypoint is [`SKILL.md`](SKILL.md). It replaces the older split sprite/map generation skills with one routing surface:

- `sprite_lane` for characters, enemies, props, FX, sheets, cleanup, alignment, and transparent exports.
- `map_lane` for top-down maps, tilemaps, layered maps, side-scroller stages, parallax layers, collision, and scene hooks.
- `combined_lane` for playable map work that needs reusable generated sprites or props.

## Validation

```bash
python3 /Users/admin/.codex/skills/.system/skill-creator/scripts/quick_validate.py .
python3 -m compileall -q scripts
```

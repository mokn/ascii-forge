# ASCII Forge

Procedural ASCII creature art engine. Canvas 2D → ASCII rendering pipeline with skeleton-based creature system.

## Project Structure

```
src/core/           — rendering engine (DO NOT modify without testing all creatures)
src/creatures/      — each creature in its own directory ({name}.js + {name}.html)
examples/           — demo scenes using the engine
references/         — reference images for creatures
docs/               — pipeline docs and screenshots
```

## Rules

### Creating Creatures
- Follow `docs/PIPELINE.md` exactly — it's the canonical process
- ALL creatures face LEFT
- Always action pose (never idle)
- Paint dark (10-20% base), accents pop (80-100% eyes/teeth/claws)
- Identify 3-5 identity features that distinguish this creature from a generic humanoid
- Test by running `npm run dev` and visually verifying the ASCII panel

### Core Files
- `src/core/ascii-renderer.js` — the rendering pipeline. Changes here affect ALL creatures.
- `src/core/skeleton-system.js` — body outline, limb chains, contour generation.
- `src/core/drawing-helpers.js` — shared drawing primitives.
- If you modify core files, verify every creature still renders correctly.

### Git
- Conventional commits (`feat:`, `fix:`, `docs:`)
- Don't push without asking

### Syncing with Ultimate Dominion
This project was extracted from UD's creature lab. When new creatures are created in UD:
1. Copy the creature files to `src/creatures/{name}/`
2. Fix import paths (`./helpers.js` → `../../core/drawing-helpers.js`, etc.)
3. Add to `index.html` gallery
4. Commit here

When core rendering changes happen in either repo, sync the other.

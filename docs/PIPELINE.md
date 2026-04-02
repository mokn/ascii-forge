
# Pretext ASCII Creature Art Pipeline

Complete, self-contained process for creating monster ASCII art. Any agent can follow this end-to-end.

## Inputs

1. **Monster name** — from `monsters.json` (e.g., "Skeleton", "Cave Goblin")
2. **Reference image** — provided by Michael, placed in `tools/creature-lab/{name}-ref.{ext}`. May face any direction — always adapt to face LEFT.
3. **Monster stats** — from `monsters.json` (class, weapon/inventory, level) to inform pose and props.

## Setup

```bash
cd ~/ultimate-dominion/.claude/worktrees/pretext-lab/tools/creature-lab
npx vite --port 3333 &
```

Playwright must be installed for screenshots:
```bash
npx playwright install chromium  # one-time, downloads ~260MB
```

## Architecture

The creature lab renders on Canvas 2D at 512px, which feeds through `ascii-renderer.js` (uses `@chenglou/pretext`) to produce ASCII art. Each creature has:

- **A skeleton definition** — circle-chain spine + limb chains (normalized 0-1 coords)
- **A clean render function** — paints the creature on Canvas 2D using the skeleton
- **A harness** — connects to the creature lab HTML (3-panel: skeleton debug / ASCII / painted)

Key files:
- `skeleton.js` — bone system: `drawBodyOutline`, `drawLimbChain`, `drawTail`, `drawDebugSkeleton`, `computeContour`
- `helpers.js` — `fillEllipse`, `fillCircle`, `ambientOcclusion`, `highlight`, `bodyGrad`, `furTexture`, `drawLimb`, `organicEllipse`, `sssEdgeGlow`
- `ascii-renderer.js` — `renderAscii(ctx, drawFn, x, y, w, h, opts)` — the pretext pipeline

## Per-creature steps

### 1. Study the reference image

Before writing any code, analyze the reference and identify what makes this creature visually distinct from a generic humanoid. Write these down as the creature's **identity features** — the 3-5 visual elements that must read clearly in ASCII or the creature is unrecognizable.

Examples:
- Skeleton: ribcage, skull with hollow eye sockets, exposed spine, knobby joints, see-through belly
- Goblin: oversized head, huge pointed ears, squat body, pot belly
- Kobold: elongated snout, horns, digitigrade legs, tail, scales

### 2. Create `{name}.html`

Clone from `goblin.html`. Update:
- `<title>` and header `<span>` (name + color)
- Reference image `<img src="{name}-ref.{ext}">`
- Goals list in the ref strip (the identity features from step 1)
- Script `<script type="module" src="{name}.js"></script>`

### 3. Create `{name}.js`

Follow the pattern in `goblin.js` / `kobold.js` / `skeleton-creature.js`. Structure:

```javascript
import { fillEllipse, fillCircle, ambientOcclusion, highlight } from './helpers.js';
import { drawBodyOutline, drawLimbChain, drawTail, drawDebugSkeleton } from './skeleton.js';
import { renderAscii } from './ascii-renderer.js';

// Gradient helper (copy from goblin.js)
function bodyGrad3(ctx, cx, cy, r, midR, midG, midB, sR, sG, sB, hiR, hiG, hiB) { ... }

// SKELETON DEFINITION
export const {name}Skeleton = {
  spine: [ ... ],  // circle chain: id, x, y, radius (0-1 normalized)
  limbs: [ ... ],  // attach point, side (near/far), segments array
  tail: { ... },   // optional: points array, startWidth, endWidth
};

// CLEAN RENDER FUNCTION
export function draw{Name}Clean(ctx, skeleton, w, h) { ... }

// HARNESS (copy from goblin.js, swap skeleton + render function names)
```

### 4. Screenshot and iterate

```bash
npx playwright screenshot http://localhost:3333/{name}.html /tmp/{name}-v1.png --wait-for-timeout 2000 --viewport-size "1400,900"
```

Read the screenshot. Assess all 3 panels. Iterate (Vite hot-reloads on save). Version screenshots as v1, v2, v3...

**Use `--viewport-size "1400,900"`** — default viewport is too small to see the creature details.

### 5. Done criteria

The ASCII panel must pass all of these:
- [ ] Silhouette reads at thumbnail size
- [ ] Can identify creature type from ASCII panel alone (not just "a humanoid")
- [ ] Identity features are visible (ribcage for skeleton, ears for goblin, etc.)
- [ ] Eyes/glow are visible and compelling
- [ ] Weapon/props identifiable
- [ ] No washed-out mid-tones

## Mandatory Design Rules

### Facing and Pose
- **ALL creatures face LEFT** (toward the left edge of the canvas). If the reference faces right, mirror it mentally.
- **Always action pose.** Mid-swing, lunging, crouching, clawing — never standing idle. The pose should convey what this creature DOES in combat.
- **3/4 view** — more silhouette information than pure side view. The "near" side faces the viewer; the "far" side recedes.

### Pose Vocabulary (independent variables)
Poses are built from independent components. Never conflate them:

- **Limb position** = where the arm/leg segments are in space (shoulder → elbow → hand coordinates). This is defined in the skeleton.
- **Weapon direction** = which way the blade/tip points FROM the hand. This is defined in the render function. A low hand can hold a sword pointing UP. A raised hand can hold a sword pointing DOWN.
- **Body lean** = spine angle. Independent of limb positions.
- **Weight distribution** = which foot is forward/planted. Independent of lean.

When feedback says "sword up" — that means blade direction, not arm position. When it says "arm raised" — that means limb position. These are separate things.

**Default weapon poses:**
- Sword: hand at mid-body (waist/hip height), blade extending UP past the head — ready to slash
- Axe: arm raised overhead, axe head at top — mid-swing
- Spear: arm extended forward, spear tip leading — thrusting
- Claws: hands forward, fingers spread — swiping
- Staff: held diagonally, one hand high one low

### Color and Contrast
- **Paint DARK.** Base body colors at 10-20% brightness. The renderer applies a 1.8x brightness boost — anything in the 40-70% range washes out to grey mush in ASCII.
- **Accents POP.** Eyes, teeth, claws, glowing elements at 80-100% brightness. These become the focal points in ASCII.
- **Near/far parallax.** Far-side limbs use shadow colors (darker than body). Near-side limbs use body-dark colors.
- **Eyes are the brightest thing.** Always include: socket shadow → glow halo → core color → specular white dot. The near eye is larger and brighter; the far eye is dimmer and partially obscured.

### Skeleton Definition Guidelines
- Spine nodes: 5-6 nodes (head/jaw → neck → chest → belly → hip, optional snout/tail-root)
- Each node has `id`, `x` (0-1), `y` (0-1), `radius` (proportion of width)
- Limbs: 4 limbs minimum (2 arms, 2 legs), each with `attach` (spine node id), `side` (near/far), and 3-5 `segments`
- Segment radius tapers from body attachment outward
- Facing LEFT means the head is on the LEFT side of the canvas (low x values), body extends rightward

### Distinguishing Detail
- **This is the most important part.** A skeleton is not just a thin humanoid — it needs ribcage lines, exposed vertebrae, hollow sockets. A goblin is not just a small humanoid — it needs huge ears, pot belly, oversized head.
- Spend the majority of the `drawClean` function on the identity features, not generic body rendering.
- Use the `drawBodyOutline` for the base silhouette, then layer identity features ON TOP.

### Render Order (back to front)
1. Tail (if any)
2. Far limbs (shadow color)
3. Weapons/props behind body
4. Body outline (gradient fill)
5. Identity features (ribcage, scales, fur, cloth, etc.)
6. Near limbs
7. Hands/claws/grip details
8. Head (skull, snout, etc.)
9. Eyes (always last or near-last — they sit on top of everything)
10. Weapon parts in front of body

### Canvas Coordinate System
- Origin (0,0) is top-left
- x: 0.0 (left) to 1.0 (right) — creature faces left, so head is around x=0.15-0.35
- y: 0.0 (top) to 1.0 (bottom) — head around y=0.10-0.25, feet around y=0.85-0.95
- All coordinates are normalized (0-1), multiplied by canvas width/height in the render function
- Grid aspect ratio: 7:5 (GRID_W=7, GRID_H=5), canvas height = `size * 5/7`

## Iteration Gotchas (learned the hard way)

### v1 → v2: Figure too small/invisible
- **Gotcha:** First pass used anatomically-correct thin bone radii (0.008-0.014). The figure was nearly invisible on a black canvas.
- **Fix:** Scale up ALL radii by ~30-50%. ASCII cells are 4px — anything smaller than ~3 cells won't register as a shape. Minimum useful radius is ~0.012 for limb segments, ~0.05 for major body parts (head, chest).
- **Rule:** Start with radii ~30% larger than you think they need to be. You can always shrink.

### v1 → v2: Colors too dark
- **Gotcha:** Followed the "paint dark" rule too literally. Bone colors at RGB 38-72 were invisible against black background.
- **Fix:** Creatures with no bulk (no fur/flesh) need BRIGHTER base colors because the bones ARE the only visual. Bone-type creatures: base at 20-30% brightness, not 10-20%.
- **Rule:** "Paint dark" means dark relative to accents, not dark relative to background. The body must still contrast against black.

### v2 → v3: Ribcage as bright-on-dark vs dark-on-bright
- **Gotcha:** Drawing bright rib lines on a dark body produced thin lines that vanished in ASCII.
- **Fix:** Draw DARK GAPS between ribs (`rgba(0,0,0,0.6)`) on the bone-colored body. The negative space creates the ribcage pattern. Then add bright highlights on top for 3D.
- **Rule:** For internal detail (ribs, scales, texture), use SUBTRACTIVE contrast (dark lines on body fill) rather than ADDITIVE (bright lines on dark body). The body gradient is already providing the "bright" base.

### v3 → v4: Skull reads as round head
- **Gotcha:** A round skull shape just looks like a generic head. No brow ridge = no skull identity.
- **Fix:** Add a heavy dark brow ridge (filled bezier shape, rgba 0.7 opacity) that cuts horizontally across the skull. This creates the cranium/face separation that screams "skull."
- **Rule:** For ANY creature, the head identity feature (ears, horns, snout, brow) should be the STRONGEST contrast element on the head after eyes.

### v4 → v5: Belly needs "see-through" effect
- **Gotcha:** A skeleton with a solid body between ribs and pelvis looks like a thin person, not a skeleton.
- **Fix:** Add dark elliptical voids flanking the spine in the belly region. The near-side void is darker (0.55 opacity), far-side dimmer (0.35).
- **Rule:** Think about what's NOT THERE. For undead/skeletal creatures, the absence of flesh is as important as the presence of bone.

### v5 → v6 → v7: "Sword up" ≠ "arm up"
- **Gotcha:** Feedback said "sword should be up." Moved the entire arm overhead. Wrong — the arm position was fine, only the blade direction needed to flip.
- **Fix:** Limb position and weapon direction are independent. Keep the arm where it was (hand at ~0.48y), reverse the sword bezier to extend UP from the hand instead of down.
- **Rule:** "Sword/weapon up/down" = blade direction from the grip point. "Arm raised/lowered" = limb segment positions. Never move the arm to change where the blade points — just reverse the weapon drawing direction.

### General: Use --viewport-size for screenshots
- **Gotcha:** Default playwright viewport (800x600) makes the creature lab panels tiny and unreadable.
- **Fix:** Always use `--viewport-size "1400,900"`.

### General: Playwright needs install
- **Gotcha:** `npx playwright screenshot` fails with "executable doesn't exist."
- **Fix:** Run `npx playwright install chromium` first. One-time ~260MB download.

## Reference Creatures

Study these for patterns before creating new ones:
- `goblin.js` — squat humanoid, axe overhead, huge ears, pot belly
- `kobold.js` — hunched reptilian, spear thrust, digitigrade legs, horns, tail, scales
- `skeleton-creature.js` — undead warrior, ribcage, skull, exposed spine, see-through belly, sword
- `main.js` — rat (quadruped), crouched, glowing eyes, fur texture

## Checklist Before Submitting

- [ ] Creature faces LEFT
- [ ] Action pose (not standing idle)
- [ ] Identity features clearly visible in ASCII panel
- [ ] Eyes glow with specular highlight
- [ ] Dark base colors (10-20%), bright accents (80-100%)
- [ ] No washed-out mid-tones in ASCII
- [ ] HTML page loads without errors
- [ ] Reference image copied to creature-lab directory
- [ ] Screenshot at `--viewport-size "1400,900"` shows all 3 panels clearly

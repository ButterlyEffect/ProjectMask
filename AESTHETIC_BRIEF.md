# ProjectMask — Aesthetic Brief

**Status:** draft v0.1 — awaiting Simon's sign-off before prototype starts.
**Scope:** what the game *looks and moves like*. Not what it is about, not what you fight, not what the masks do. Tone (whimsy vs. dread) is deliberately open — the PS1/N64 stack supports both and the one-week feel prototype will decide which way we lean.

---

## The one-line pitch (visual)
A chunky, bouncy low-poly character wanders a muddy-textured, fog-swallowed world rendered at ~240p and scaled up, swapping masks that rebuild who they are. A hand-drawn cyan-and-magenta overlay floats on top like a toy you're holding up to the screen.

---

## The four locked techniques

These are the aesthetic load-bearers. They're not stylistic choices we can drop for performance or polish — they ARE the style. All four go in from day one.

### 1. Vertex snapping (the wobble)
- **What it is.** In the vertex shader, after the position is projected to clip space, quantize it to a coarse grid (typically the pixels of the low-res render target). The result: vertices visibly *jitter* and *snap* as the camera or model moves, especially at distance. Same math PS1 hardware used because it had no sub-pixel precision.
- **Why it matters here.** This single technique signals "PS1" faster than any other. It also gives the bouncy character animation extra personality — the wobble reads as *handmade* instead of broken.
- **References.** *Silent Hill 1* (the open-world early portion), *Crash Bandicoot* at distance, modern revivalists *Lunacid* and *Mortal Rite*.

### 2. Affine texture mapping (the warp)
- **What it is.** Skip perspective-correct UV interpolation. Interpolate UVs linearly across the triangle in screen space, exactly like PS1 did (because its GPU had no Z-divide in the texture unit). Result: textures swim and stretch on large polygons near the camera. Floor tiles and walls distort in a way nothing on modern hardware does by default.
- **Why it matters here.** Confirmed in the reel's frame_10s: the striped column is visibly warping. This is the second pillar of "that look" and the thing most hobbyist projects get wrong (they do snapping without it and wonder why it still feels modern).
- **References.** Any PS1 game with big floor polys — *Metal Gear Solid*, *Resident Evil 1 (pre-rendered bg + 3D chars)*, *Silent Hill 1*. Revivalist: *Alisa*, *Chasing Static*, *Paratopic*.

### 3. 240p-ish render target + nearest-neighbor upscale
- **What it is.** Render the 3D world into a small SubViewport (320×240 or 480×360 are the common choices), then draw that texture full-screen into the window with nearest-neighbor filtering. Pixels become chunky, aliasing becomes *the look*, and anti-aliasing is deliberately off.
- **Why it matters here.** The whole screen gets its grit from here. It's also what makes the dithered fog and vertex snap *read* — on a 4K render they'd be invisible. And it gives us permission to cheap out on geometry and texture resolution forever.
- **References.** N64 output at 320×240 on a CRT. Modern: *Dusk*, *Cruelty Squad*, *Lunacid*, almost every entry in the PS1 revival scene.

### 4. Dithered fog
- **What it is.** Classic distance fog (color fades to a flat tint as objects get far away), but instead of smooth alpha blending, use an ordered dither pattern (4×4 or 8×8 Bayer matrix) to pattern the fade. Each pixel is either fully opaque or fully fog, in a checker that reads as gradient at a glance.
- **Why it matters here.** Hides draw distance (we're going to have short draw distance; embrace it). Reads as *atmosphere* rather than *limitation*. The dither pattern survives the 240p render in a way smooth fog doesn't — smooth alpha gradients get crushed and look like banding. Also lets tone swing moody without requiring real lighting — a dim corridor with cyan fog is doing the emotional work for us.
- **References.** *Silent Hill 1* (defining example — the fog was there to hide draw distance and became the series' identity). Modern: *Lunacid*, *Signalis* (2D but uses dither the same way), *Chop Goblins*.

---

## Character design direction

**Silhouette first, poly count last.** If you can tell what the character is from a black fill at 32×32, we're done. If you can't, add exaggeration before adding geometry.

- **Low-poly, chunky, slightly oversized head.** Pikmin / Klonoa / PaRappa lineage, not Soulsborne realism. Think 300–800 triangles per character, big simple shapes, maybe 2-3 colors in the base texture.
- **Bouncy animation is the character.** Vertical bob on idle, overshoot on direction changes, squash on landing. The Wind Waker rule: the character is alive even when standing still. This is where the game earns its charm — animation budget > model budget, always.
- **Expressive over detailed.** A tilted head, a pinwheeling arm on a near-fall, big obvious wind-up before a shoot action. The low poly count *forces* us to move the whole body to express anything, which is a feature.
- **Hand pose in FP aim mode.** Confirmed in the reel — when the player enters first-person aim, we see chunky low-poly arms/hands holding the active mask's weapon. Each mask brings its own hands/weapon pose. These need to look like they belong to the same character we see in third-person.

**Specifically avoid.** Normal maps, PBR materials, subsurface scattering, baked ambient occlusion on characters, more than ~800 triangles, four-finger-plus-thumb hands that need rigging you don't have time for (mitten hands or three-finger hands are both period-appropriate and faster to animate).

---

## HUD style

**Diegetic hand-drawn overlay** — the HUD reads as something *in front of* the screen, like a toy UI someone drew on transparency film and taped over the TV. From the reel (all five frames confirm this):

- **Palette.** Lime-cyan (~`#4ff0d8`) line art as the dominant HUD color, with hot magenta (~`#ff3e8a`) for alerts, values, and attention-grabbing numbers. Pure black backgrounds for the UI elements themselves. Very small amounts of pure white for pupils / glints.
- **Line quality.** Visibly hand-drawn: wobbly outlines, imperfect symmetry, variable line weight. Not vector-clean, not pixel-crisp. Think sharpie on acetate, not Figma.
- **Elements the reel already shows** (reuse these — they're part of the visual identity we're copying from):
    - "**item belt**" with a `+` icon (top-left)
    - **Droplet gauge** showing `100/100` / `90/100` — magenta fill, cyan outline
    - "**DANGER**" **heart-rate monitor** — a cyan CRT-screen glyph with a pink waveform scrolling across it
    - **Compass** (bottom-right): NSEW cardinal directions overlaid with Q/E/R/W/S keyboard keys, drawn as a four-pointed star
    - **Context labels** like `shoot`, `unequip`, `???` appear near the relevant on-screen object (not in a corner menu)
- **The HUD does not scale with the 240p render.** The world renders low-res and gets upscaled; the HUD is drawn on top at native resolution so the line art stays crisp. (This is the one place we don't eat our own aesthetic.)

---

## Mask-as-transformation visual spec

Masks are not a buff system. They are the character. This is a Majora's Mask lineage, not a Diablo lineage.

- **Equipping a mask swaps the entire character model.** Not the head — the *whole character*: different body, different proportions, different silhouette, different hands in FP aim, different gait. The ball mask in the reel appears to make the character *into* a ball form.
- **The mask is a visible physical object.** When unequipped (reel confirms: `unequip` label, green frog-like mask lying on the tile floor in frame_10s), it drops as a 3D prop you can pick back up. Not an inventory icon — a thing in the world.
- **Transformation is sudden, not animated-smooth.** A single-frame swap feels more PS1 than a morph. Maybe a quick pop/particle burst, maybe a sound, maybe a one-beat screen effect. No lore cutscenes.
- **Each mask brings its own movement rules.** Ball form rolls; a bird mask presumably flies or glides; a heavy mask might stomp. Movement system has to be flexible enough that masks can override locomotion, not just swap the mesh. (Design implication, not a visual one — but it ripples into animation needs.)
- **Prototype scope.** One mask is enough to prove the pattern. Pick one that forces the locomotion system to flex — something that *doesn't* walk on two legs, so we don't accidentally build a character controller that only works for bipeds.

---

## What we are *not* doing (so the brief has teeth)

- No normal maps, no PBR, no realistic lighting, no screen-space reflections.
- No modern UI chrome: no rounded-rectangle panels, no drop shadows on text, no tween animations on menus.
- No cinematic black bars, no depth of field, no bloom, no chromatic aberration (dither fog + upscale is doing all that work already).
- No pre-rendered FMV, no high-poly cutscene models — if it happens in the game, it looks like the game.
- No photorealistic textures. ~256×256 muddy textures only, authored small (don't downscale from 2048 — the artifacts are different).

---

## Reference frames

Saved to `refs/frame_{1,5,10,15,20}s.jpg` in this repo. All five are from @xenaspectrale's "Tower Of..." reel — the direct inspiration for this project, cited in CLAUDE.md. Use them for art direction, not to copy; the point is to understand *why* each element works, then make our own.

---

## Open questions for Simon

1. **Tone band.** We've deferred "horror-leaning", but somewhere between *Klonoa whimsy* and *Lunacid dread* is a spectrum we'll land on by the end of the feel prototype. Any tone you want ruled *in* or *out* now so it doesn't shape the prototype mask choice?
2. **Character scale.** Short-stubby (Pikmin ~4 heads tall) or taller-gangly (Klonoa ~6 heads tall)? Affects camera distance and the whole feel of movement.
3. **The one prototype mask.** Pick now so the character art can start. Suggestions: a ball/roll form (reel-accurate, forces non-biped locomotion), a stilts/stretched form (vertical-movement puzzle), a four-legged beast form (speed). Or none of the above.
4. **FP aim mode weapon.** Reel shows what looks like a staff/wand with the ball mask. Open or do you have an idea?

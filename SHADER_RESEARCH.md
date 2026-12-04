# SHADER_RESEARCH.md — Godot 4.x PS1/N64 Stack

**Scope:** what to install on day 1 of the feel prototype to get vertex snap + affine warp + dithered fog + low-res render looking right with the least yak-shaving. Solo dev, Godot 4.x, single-player, no mobile/web target.

---

## 1. Vertex snapping

**What it is:** In the `vertex()` shader stage, after the model-view-projection transform, quantize the clip-space position to a grid (e.g. multiply by snap resolution → `floor` → divide back). This gives you PS1's characteristic wobble as vertices jump between pixel positions when the camera or object moves. The PS1 did this because the GTE used fixed-point math with no subpixel precision; mimicking it means picking a snap resolution (240p-ish grid).

**Ready-made (Godot 4):**
- [MenacingMecha/godot-psx-style-demo](https://github.com/MenacingMecha/godot-psx-style-demo) — MIT, Godot 4.x only, demo project with vertex snap, affine, fog. Actively maintained, migrated to Godot 4.
- [Ultimate Retro Shader Collection (URSC)](https://godotengine.org/asset-library/asset/2989) by Zorochase — MIT, Godot 4, covers vertex snap + affine warp + color reduction + dithering + N64 flat sky. Comes with `setup.gd` that registers global shader uniforms. **Warning:** migration from pre-1.4.0 breaks materials manually.
- [PS1 / PSX Visuals — GD4 Port](https://www.godotengine.org/asset-library/asset/4687) (scolastico fork) — MIT, Godot 4.1+, plugin style with autoloads for full-screen dither and automatic material conversion. Settings live in `Project Settings > Globals > Shader Globals`.
- [PSX Look Free](https://godotengine.org/asset-library/asset/5493) — has an affine-to-perspective slider if you want to dial the warp.
- [godotshaders.com / PS1/PSX Model](https://godotshaders.com/shader/ps1-psx-model/) — single standalone shader, good for reading.

**Tutorials / write-ups:**
- [80.lv breakdown of a PS1 shader add-on for Godot](https://80.lv/articles/try-this-authentic-ps1-style-rendering-add-on-for-godot) — covers the whole PSX stack approach.
- Martin Donald's PS1 vertex snap/wobble video (referenced in [this Godot forum thread](https://forum.godotengine.org/t/help-w-martin-donalds-ps1-vertex-snapping-wobble-shader/141739)) is the widely-cited video source; thread contains the ported Godot 4 code.
- [WiggleWizard snapping gist](https://gist.github.com/WiggleWizard/05d3c50fc634f3b1d36c770ad74a250c) — compact reference implementation.

**DIY vs. asset:** The vertex snap itself is ~6 lines of shader — DIY is easy if you want to understand what you're doing. But every pack also bundles affine + fog + dither, so you save real time by starting from one and swapping in custom later.

**Day 1:** Install URSC, run its `setup.gd`, assign the PSX material to the stand-in character. Takes ~15 min.

---

## 2. Affine texture mapping

**What it is:** The PS1 had no perspective-correct texture interpolation. Textures on tilted polygons visibly swim and warp as the camera moves. In Godot, you fake this by scaling `UV` in `vertex()` by view-space depth, then dividing by that same depth in `fragment()` — so the GPU interpolates a non-perspective-corrected value across the triangle. The warp is strongest on large polygons near the camera; PS1 devs subdivided geometry to soften it, and you can expose an intensity uniform to dial the effect.

**Ready-made (Godot 4):**
- Same four packs above — all include an affine toggle. URSC and MenacingMecha are the cleanest references.
- [godotshaders.com PS1 shader](https://godotshaders.com/shader/ps1-shader) with an `affine_texture_mapping` bool uniform.

**Tutorials:**
- No single canonical tutorial — the technique is a well-worn one-liner (`UV *= VERTEX.z`, `COLOR = texture(tex, UV / depth)`). The shader packs above *are* the tutorial in practice.

**Gotchas:**
- **UV tiling breaks** in some implementations when textures repeat on large floors — check this early with a tiled floor test.
- **Large polys look wrong.** If a wall is one big quad, the warp eats it. Subdivide meshes (even 2×2 helps) or dial intensity down.
- **UV channel:** stock affine uses `UV`. If you need `UV2` for a lightmap or detail layer later, make sure the pack doesn't clobber it.

**Day 1:** Comes bundled with your chosen pack. No extra install.

---

## 3. Dithered fog

**What it is:** A fog term (density by depth, or FogVolume output) gets compared to a Bayer matrix value indexed by screen-space pixel coords. Instead of a smooth gradient you get the stippled fade that masks PS1/N64 draw-distance cutoffs. Two implementation paths: (a) custom spatial shader that samples depth + Bayer, writes dithered fog color; (b) built-in Godot fog + a post-process dither pass that quantizes the final image.

**Ready-made (Godot 4):**
- [PSX Style Camera Shader — Distance Fog, Dithering, Color Limiter, Noise](https://godotengine.org/asset-library/asset/2695) by n0cturne — the closest single-asset match. **Caveat:** Godot 4.3's reverse-Z change [broke depth-based fog shaders](https://godotengine.org/article/introducing-reverse-z/); author recommends falling back to engine fog on 4.3+ and layering their dither on top. Legacy build for 4.2 exists.
- [Bayer Dithering Shader](https://godotengine.org/asset-library/asset/4005) — a Godot 4.4 compatible standalone dither pass for the post-process route.
- URSC includes "color reduction with dithering" on canvas items.
- [MenacingMecha demo](https://github.com/MenacingMecha/godot-psx-style-demo) — bundles fog; devlog notes Godot 4 removed `start_distance`/`end_distance` on environment fog, so the demo handles that transition.

**Tutorials:**
- [Godot forum: colour quantisation + dithering shader](https://forum.godotengine.org/t/help-figuring-out-how-to-do-a-colour-quantisation-and-dithering-shader/52861) — explains the Bayer compare technique.
- Surma's ["Ditherpunk"](https://surma.dev/things/ditherpunk/) article — the canonical general-purpose dither reference; not Godot-specific.

**Gotchas:**
- **Reverse-Z (Godot 4.3+):** Z=0 is near, Z=1 is far. Fog shaders written for pre-4.3 treat near geometry as far. Fix: use `RENDERER_COMPATIBILITY` define or just use engine fog + post-dither. See [the announcement](https://godotengine.org/article/introducing-reverse-z/).
- **FogVolumes need Forward+/Mobile** — not Compatibility renderer. Another reason to pick Forward+ (below).
- **Dither must index by screen pixel**, not UV. Multiply `SCREEN_UV` by `VIEWPORT_SIZE` before the Bayer lookup so the pattern stays pixel-aligned under upscaling.

**Day 1:** Use Godot's built-in `Environment.fog` for the color/density, then a full-screen post-process dither pass (Bayer Dithering Shader asset, or roll one in ~20 lines). Skip custom depth-fog shaders until the low-res pipeline is working — too many moving parts at once.

---

## 4. Low-res render target + nearest upscale

**What it is:** Render the entire 3D scene into a `SubViewport` sized ~320×240 (PS1 NTSC) or 320×180 (16:9 PS1-ish), then display that viewport's texture full-screen with `TextureFilter.NEAREST`. This single move does more for the aesthetic than any shader — it gives you the chunky pixel grain that makes vertex snap and affine warp *read* as period, not just as filters. HUD overlays composite in a separate `CanvasLayer` so hand-drawn UI stays crisp.

**Ready-made (Godot 4):**
- No turnkey asset — this is a project setup, not a shader. The pattern is: `SubViewport` with `size = 320×240`, `render_target_update_mode = ALWAYS`, `snap_2d_transforms_to_pixel = true`, `snap_2d_vertices_to_pixel = true`; a `TextureRect` or `Sprite2D` displays `ViewportTexture` with nearest filtering.
- [voithos/godot-smooth-pixel-camera-demo](https://github.com/voithos/godot-smooth-pixel-camera-demo) — reference project for the smooth-camera-in-pixel-perfect problem (the hardest sub-issue).

**Tutorials / threads:**
- [Godot forum: SubViewport upscaling and shaders](https://forum.godotengine.org/t/subviewport-upscaling-and-shaders/71555)
- [Godot forum: Pixellated 3D with Sprite3Ds](https://forum.godotengine.org/t/pixellated-3d-with-sprite3ds/115853) — if you end up with 3D sprite characters.
- [Godot proposals #9256: Pixel-perfect games](https://github.com/godotengine/godot-proposals/discussions/9256) — context on where the engine is heading.
- [Catch22 with viewport scaling and post-process shaders](https://forum.godotengine.org/t/catch22-with-viewport-scaling-and-post-process-shaders/94164) — covers the awkward interaction between SubViewport and screen-space shaders.

**Gotchas:**
- **Camera jitter.** At 320×240, one world unit of camera movement becomes multiple on-screen pixels. Expect visible stutter on slow pans. The voithos demo addresses this with a sub-pixel offset sampled at upscale time; accept jitter and call it "period-correct" if that fight eats a day.
- **UI inside the SubViewport goes blurry** (editor font oversampling doesn't apply). Keep HUD on an outer `CanvasLayer` that composites on top of the upscaled viewport.
- **Post-process shaders:** if you dither *inside* the SubViewport, the pattern is at 320×240 scale (visible, chunky). If you dither on the upscale, it's at window-resolution scale (invisible). You want the former — keep dither inside the low-res pass.
- **Window resize:** decide early whether you integer-scale (sharpest, letterboxed on non-matching aspect) or stretch-fit (fuzzier, no letterbox). `Project Settings > Display > Window > Stretch > Mode = viewport` + `Aspect = keep` is the safe default.

**Day 1:** Hand-build the SubViewport setup in a `main.tscn` — one afternoon. No asset dependency.

---

## Recommended Stack

For day 1 of the one-week prototype, in order of install:

1. **Ultimate Retro Shader Collection** ([asset lib](https://godotengine.org/asset-library/asset/2989) / [itch mirror](https://zorochase.itch.io/ultimate-retro-shader-collection-for-godot)) — covers vertex snap + affine warp + color reduction + dither on one asset. Zorochase actively maintains it and derived it from MenacingMecha's demo, so it's the modern consolidated version. MIT. Run `setup.gd` on install.
2. **Hand-built SubViewport pipeline** at 320×240 → full-window `TextureRect` with `NEAREST` filtering. No asset buys you this; takes an afternoon.
3. **Godot built-in Environment fog** (color + density range) + **Bayer Dithering Shader** ([asset](https://godotengine.org/asset-library/asset/4005)) as a post-process pass *inside* the SubViewport. Dodges the reverse-Z breakage that hit depth-based custom fog shaders in 4.3+.
4. **MenacingMecha's demo project** ([GitHub](https://github.com/MenacingMecha/godot-psx-style-demo)) cloned to `refs/godot-psx-style-demo/` as a reference to compare your output against — don't use it as a dependency.

**Renderer:** **Forward+**. Reasons: (a) FogVolumes only work in Forward+/Mobile; (b) most shader examples and docs assume it; (c) you're on desktop, there's no reason to constrain yourself to Compatibility. Set in `Project Settings > Rendering > Renderer > Rendering Method`.

**MSAA / TAA:** **Disable both.** MSAA softens the pixel grid you just built; TAA smears vertex snap into a motion blur. `Project Settings > Rendering > Anti Aliasing > MSAA 3D = Disabled`, `Use TAA = off`.

**UV channels:** URSC uses `UV`. If you add detail textures or lightmaps later, put them on `UV2` — don't fight the pack for channel 1.

**Godot version:** Target **Godot 4.5+** (stable as of late 2026). The pre-4.3 reverse-Z issue is behind us; most packs' Godot 4 ports have caught up.

**Rough day-1 time budget:** ~4 hours total. Install URSC (15 min) → SubViewport rig in `main.tscn` (2 hr) → fog + dither post-pass (1 hr) → eyeball against MenacingMecha demo output (30 min). Rest of the week is the character controller, mask-swap, and FP aim mode.

---

**Simon's next action:** Download URSC from the Asset Library tab inside the Godot editor (once the project is created), clone MenacingMecha's demo into `refs/` as a side-by-side reference, and allocate half a day for the SubViewport rig before touching any character code. Everything else waits on the aesthetic brief sign-off.

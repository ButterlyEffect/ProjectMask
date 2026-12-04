# ProjectMask — Claude Context

## Project Summary
3D third-person mask-swap adventure in Godot 4.x. N64/PS1 revival aesthetic. Tone not yet decided — could land anywhere from whimsical (Klonoa/Pikmin) to unsettling (Lunacid/Cruelty Squad); the PS1/N64 stack supports both and the feel prototype will tell us which way it leans. Inspired by @xenaspectrale's "Tower Of..." reel: chunky low-poly characters with exaggerated bounce, PS1 texture warping, diegetic hand-drawn HUD, masks as full character transformations (Majora's Mask-style, not stat buffs). Solo passion project by Simon.

**Working title only.** Codename, rename when the real name comes.

## Core Design Pillars (locked)
- **Prove the feel, then expand.** Load-bearing this time, not decorative. No story, no dungeon design, no enemy roster until the core loop is fun for 10 minutes straight.
- **Mask = visible transformation.** Equipping swaps the character model and ability set. Masks drop as physical objects when unequipped, like in the reel.
- **PS1/N64 aesthetic stack is non-negotiable from day one.** Not polish — it IS the game: vertex snapping, affine texture mapping, 240p-ish render + upscale, dithered fog, muddy ~256×256 textures.
- **Third-person default + first-person aim mode** for the "shoot" verb. Not a FP game that swaps to 3P. Default cam is a loose trailing follow (closer to Wind Waker than OoT's rigid system).
- **Bouncy character animation** is core charm. Expressive silhouettes > poly count. Pikmin/Klonoa/PaRappa lineage, not realism.

## Current Status (2026-12-03)
- **Setup phase.** Folder + git init done. Godot project NOT yet created.
- **Next:** (1) One-page aesthetic brief pinning the four techniques with references → (2) Godot 4.x PS1/N64 shader stack research → (3) one-week feel prototype (3rd-person controller + chunky stand-in character + shader stack + one mask that visibly transforms + FP aim mode).
- **Not now:** story, dungeon design, enemy roster, inventory system, save/load. Deliberately deferred.

## Game Code (not yet created)
- Will live in `game/` subfolder (Godot 4.x project)
- Open Godot → import `game/project.godot`
- Run with Cmd+B (macOS)

## Simon's Preferences (carried from ProjectLegend)
- Creative-first, not market-driven — passion project
- Controller-first input
- Iterative — prove the feel, then expand
- GDScript only, Godot 4.x
- Signals between scenes, direct calls within, shared Resources for state
- snake_case files, PascalCase nodes, StringName state machines
- All tunable values in `@export` vars — zero magic numbers
- Decomposition over monoliths (ProjectLegend's Blade → ThrowPhysics / TeleportExecutor / CompanionState pattern is the model)

## Lessons Carried From ProjectLegend
- **BMAD full gauntlet was overkill for a solo passion project.** The weeks spent on 56-FR PRD + 50-story epic breakdown before the first mechanic felt right was the single biggest scoping mistake. Use **brief → loose epic list → feel prototype → architecture doc AFTER core loop is fun.** Save PM/architect workflows for scaling, not greenfield.
- **Nova (art director subagent) pattern works.** Spin up an equivalent for PS1/N64 3D art direction (character design, animation feel, mask set, shader direction). Different discipline from 2D pixel art — needs its own subagent.
- JSON saves with atomic writes (temp file + rename) when save/load lands
- Autoloads pattern from ProjectLegend (GameManager, InputManager, AudioManager, SaveManager) ported as the project grows — not upfront

## Workflow: Multi-Laptop Sync
- **CLAUDE.md is the single source of truth** for session state
- When Simon says "park it" / "push up" / "done for now" → update CLAUDE.md status + sync Notion Sprint Tracker (when set up) before committing
- When starting a new session → CLAUDE.md auto-loads, say "where did we leave off?" to confirm
- Always commit + push before switching laptops
- Always `git pull` when starting on the other laptop

## Aesthetic Reference
- **Primary:** @xenaspectrale "Tower Of..." reel on Instagram — 3rd-person chunky character, FP aim mode, mask-swap transformations, PS1 fog + warped textures, diegetic lime-cyan/magenta hand-drawn HUD ("item belt", heart-rate "DANGER" monitor, droplet gauge, N/S/E/W + Q/E/R key compass)
- **Reference frames saved:** `/private/tmp/claude-501/s/098117365294/scratchpad/newgame_frames/` (session scratchpad — copy durable ones into `refs/` before relying on them)
- **Genre peers:** Lunacid, Cruelty Squad, Mortal Rite, Alisa, Hylics, Dusk
- **Avoid:** HD polish, modern UI chrome, over-rendered lighting, realistic textures

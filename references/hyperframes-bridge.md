# Using `video-shotcraft` with HyperFrames

`video-shotcraft` ships with Remotion templates and demos, and every shot recipe, aesthetic rule, sound-design spec, and BGM asset can also be produced inside **HyperFrames** (HTML/CSS/GSAP/Canvas/WebGL rendered frame-by-frame to MP4).

Use this bridge whenever the user asks to produce a `video-shotcraft` promo, shot card, or effect **in HyperFrames** (or wants a Studio-editable HyperFrames project instead of / alongside Remotion).

---

## 1. HyperFrames CLI on This Machine (Windows)

Invoke the installed HyperFrames plugin CLI directly via Node (avoid bare `npx` in PowerShell because `npx.ps1` may be blocked by ExecutionPolicy; use `npx.cmd` only when needed):

```powershell
node "~/.gemini/config/plugins/hyperframes/skills/hyperframes/scripts/plugin-cli.mjs" <command>
```

Common commands inside a HyperFrames project directory:
- `init <dir> --skip-skills --skill=hyperframes` — scaffold a new project
- `catalog --query "<effect>" --json` — check if HyperFrames registry already has a matching block
- `check --json` — validate timeline/contract rules (fix all errors before preview/render)
- `snapshot --review` — capture frame strips for visual QA
- `preview` — open live HyperFrames preview
- `render` — render deterministic `MP4`
- `diff <original.mp4> <hf.mp4>` — frame-by-frame SSIM verification when porting a Remotion shot

---

## 2. Reusing `video-shotcraft` Assets in HyperFrames

- **124 Shot Recipe Cards (`references/shots/<category>/<card>.md`) & `gallery/api/library.json`:**
  Use these directly as motion choreography specs (timing ratios, easing curves, hold durations, camera moves, known pitfalls).
- **Aesthetic & Pacing Rules (`references/aesthetic-rules.md`):**
  Apply the same pacing discipline in HyperFrames: lock holds (`>= 1s` on brand wordmarks, `0.5s` settle after batch entrances, `>= 3s` hero action), max 3 full-frame slams, single-focal motion.
- **Audio & SFX (`references/sound-design.md`, `assets/audio/bgm/*.mp3`):**
  Copy any selected `.mp3` from `assets/audio/bgm/` (check `assets/audio/ATTRIBUTION.md`) into the HyperFrames project's `assets/audio/` folder and mount as `<audio id="bgm" class="clip" data-start="0" data-duration="..." src="assets/audio/...">` (every `<audio>` MUST have an `id`).

---

## 3. Porting Remotion Shots (`demos/`) to HyperFrames

Follow the `remotion-to-hyperframes` skill contract (`~/.gemini/config/plugins/hyperframes/skills/remotion-to-hyperframes/SKILL.md`):

### A. Native Translation (HTML + CSS + GSAP) — Best for UI, Typography, Cards, 2D PageCam
1. **Include box-sizing reset** in root `index.html` `<style>`:
   ```css
   * { box-sizing: border-box; }
   ```
2. **Convert frames to seconds:** `seconds = frame / fps` (default `30 fps`, `1920x1080`).
3. **One sub-composition per shot** in `compositions/<shot>.html`:
   - Wrap styles, markup, and script inside `<template>`, styling the shot container as `#root`.
   - Declare timed elements in HTML with `class="clip"`, `data-start`, `data-duration`, and stable `id`s.
   - Expose copy, colors, and screenshots via `data-composition-variables` + `data-var-text` / `data-var-src` / `var(--id)`.
4. **Drive animations via paused GSAP timeline:**
   - Build one paused GSAP timeline (`gsap.timeline({ paused: true })`) and register it after tweens:
     `window.__timelines["<composition-id>"] = tl;`
   - Never tween `display`, `visibility`, or `autoAlpha` on a `.clip` element; animate a child wrapper.
   - Never mix CSS `transform` with GSAP transforms; animate transforms (`x`, `y`, `scale`, `rotation`) rather than `left`/`top`/`width`/`height`.
5. **Deterministic randomness:** Reuse the seeded `mulberry32` logic from `assets/lib/helpers/rand.ts` instead of `Math.random()` or `Date.now()`.

### B. Hosted Runtime (Three.js / Canvas / `@remotion/three` Shots) — Best for 3D Camera / Exploded / Particle Shots
- For shots in `demos/camera/` or `demos/transition/` that rely on Three.js (`FlatPanel`, `PageCam` 3D) or `<canvas>`:
  - Keep the rendering logic, remove `requestAnimationFrame`, and drive the render function deterministically from HyperFrames' seek time (`hyperframes/references/runtimes.md`).
  - Set `data-duration` explicitly on the composition root.

### C. Windows PowerShell Note
- If running `npm` / `npx` commands for Remotion (`template/`, `workbench/`), always use `npm.cmd` and `npx.cmd` in PowerShell so Windows ExecutionPolicy does not block `.ps1` shims.

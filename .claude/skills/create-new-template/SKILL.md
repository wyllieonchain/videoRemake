---
name: create-new-template
description: Reverse-engineer an MP4 into an editable Hyperframes composition. Use when a user wants to rebuild, replicate, reverse-engineer, recreate, remake, or "get an editable version of" a delivered video — especially motion graphics, kinetic type, UI reveals, logo explainers. Also use when a user provides an MP4 and asks to turn it into HTML or Hyperframes. This is "path 1" in the videos/ repo: take a source video, produce a new project folder with source.mp4, frames, analysis, and a hyperframes remake/ that visually matches. For duplicating an existing remake to retarget new content (no source video), use the use-template skill instead.
---

# create-new-template

Drive the path-1 reverse-engineering workflow defined in `videos/PROCESS.md` against a user-supplied MP4. Output: a new `videos/<project>/` folder with source material, frame-by-frame analysis, and a working Hyperframes composition whose render is visually indistinguishable from the source.

## Before starting

1. **Read these in order**:
   - `videos/README.md` — repo conventions (two paths, asset library, project layout)
   - `videos/PROCESS.md` — the full 12-step workflow this skill orchestrates
   - `videos/gensyn-remake/FRAMES_ANALYSIS.md` — worked example of what analysis output looks like
2. **Skills you'll use alongside this one**: `hyperframes`, `hyperframes-cli`, `gsap`. They're installed in this repo's `.claude/skills/`.
3. **Confirm the source path** with the user. If they dropped an MP4 into `~/Downloads/` or a temp dir, copy it into `videos/<project-name>/source.mp4` first — don't reference paths outside the repo.

## Fidelity contract

This skill's job is an **indistinguishable replica**. Don't optimize for speed, tokens, or brevity. If it takes long, if it needs hundreds of frames, if it needs chunk-by-chunk iteration — do it. Every step in PROCESS.md exists because cutting it produced a demonstrably worse result in the past.

## The flow

Execute the 12 steps in `PROCESS.md`. They collapse into four phases:

### Phase 1 — Ingest (Steps 1–3)

- Probe the source: `ffprobe -v error -show_streams -show_format source.mp4`. Capture width × height, fps, `nb_frames`, duration, audio codec / sample_rate / channels / bit_rate.
- Dual audio extraction: `source-audio.m4a` (byte-exact copy) AND `source-audio.wav` (PCM 48k stereo for analysis).
- Full-density frame extraction at source fps. Don't sample sparsely — earlier iterations of this workflow missed words that appeared for only 2 frames at 4 fps.

### Phase 2 — Analyze (Steps 4–5)

- Write `FRAMES_ANALYSIS.md` chunk by chunk (one scene per chunk). For each chunk document: scene identity, every element present, key-frame timestamps, inter-frame transitions (what moved, direction+distance, opacity/scale/rotation deltas, duration, inferred easing), colors, typography.
- Sample colors with ffmpeg crops + PIL `getpixel` — never eyeball hex.
- If a word or element appears briefly (1–3 frames), it's easy to miss when skimming. Read `gensyn-remake/FRAMES_ANALYSIS.md` for the resolution of this gotcha.

### Phase 3 — Build (Steps 6–9)

- Canvas: set `data-width` and `data-height` explicitly on the root. `html/body` CSS dimensions MUST match.
- Scaffold: `cd videos/<project> && npx hyperframes init remake --audio source-audio.m4a --non-interactive`.
- Build in chunks — one sub-composition per scene, referenced from root via `data-composition-src`. Do NOT write a monolithic `index.html`.
- For each chunk: write HTML + CSS + timeline → `npx hyperframes lint` → render just that chunk → extract matching time slice from source → hstack comparison → iterate until fidelity is high → move to next.
- Use the `hyperframes` and `gsap` skills for authoring rules (template wrapper for sub-compositions, `window.__timelines` registration, `clip` class, `data-track-index` alternation, `x` vs `xPercent` trap).

### Phase 4 — Deliver (Steps 10–12)

- Render: `npx hyperframes render --output renders/v<N>.mp4` during iteration, `--quality high --fps 60 --output renders/<project>-final.mp4` for delivery.
- Verify: `ffprobe` the output to confirm audio stream preserved (AAC stereo). Earlier renders silently dropped audio — always verify.
- Compare: full-frame hstack with equal scaling (`scale=960:540:flags=lanczos` on each input, then `hstack=inputs=2`). NEVER use `overlay=w` — it's a trap that pushes one panel off-frame.
- Iterate to indistinguishability: watch at full speed, half speed, and 4× slow. Typography off → swap font. Color off → re-sample. Motion feel off → different GSAP ease.

## Project layout the skill produces

```
videos/<project-name>/
├── source.mp4                     # original (copied in, not referenced from outside)
├── source-audio.m4a               # byte-exact audio
├── source-audio.wav               # PCM for analysis
├── frames/f_00000.png … f_<N>.png # every frame at source fps
├── FRAMES_ANALYSIS.md             # chunk-by-chunk descriptions
├── comparison.mp4                 # side-by-side vs source
└── remake/                        # the Hyperframes composition
    ├── index.html                 # root, stitches chunks via data-composition-src
    ├── compositions/              # one sub-composition per scene
    ├── renders/                   # iteration outputs + <project>-final.mp4
    ├── assets/                    # copy of ../../oku-assets (brand shared lib)
    ├── hyperframes.json, meta.json, CLAUDE.md, AGENTS.md
    └── source-audio.m4a           # same audio, referenced by root <audio> tag
```

After final render: update `meta.json` with a real name and id. Update the project's `renders/<name>-final.mp4` to be the delivered file.

## Gotchas (from real iterations)

- **Never optimize frame density down.** Extract every frame; 4 fps sparse sampling once missed the word "trade" entirely because it flashed for 2 frames at 30 fps.
- **Audio verification matters.** Render pipelines have silently dropped audio in this repo before. After every render, `ffprobe -v error -show_entries stream=codec_type,codec_name -of default=noprint_wrappers=1 <file>.mp4` and confirm both `video` and `audio` streams exist.
- **Comparison scaling must be equal on both inputs.** `overlay=w` on mismatched heights pushes one panel off-frame and produces a half-black video.
- **GSAP `xPercent` overrides CSS `translate(-50%,-50%)`.** If the element is already centered via CSS, use GSAP `x` (pixels) not `xPercent` or you'll lose the centering baseline.
- **Cascading word collisions in phrase crossfades.** When two centered phrases trade places with LTR wipes, the tail of phrase A can occupy the same screen-x as the head of phrase B, producing visual overlap ("Gensyn is liver" in one iteration). Non-uniform staggers or gentler exits (fade + drift) avoid this.
- **Font substitution is visible.** Lint with `--verbose` to see warnings about unsupported fonts before rendering.
- **Canvas dimensions are load-bearing.** If you change `data-width`/`data-height`, the `html/body` CSS MUST match or the composition overflows invisibly at render time.

## When you're done

- `npx hyperframes lint` is clean (warnings OK, errors not)
- Final render verified to have audio
- `comparison.mp4` at full speed shows a nearly identical side-by-side
- Project folder matches the layout above
- `renders/<project>-final.mp4` is the delivered version

# Reverse-Engineering an MP4 into a Hyperframes Composition

**Philosophy:** the goal is an *indistinguishable* replica. Do not optimize for speed, tokens, or brevity. If it takes long, if it needs chunks, if it needs hundreds of frames — do it. Fidelity first.

## When to use this

- Rebuilding a motion-graphics piece as an editable Hyperframes composition
- Need to edit a delivered MP4 where the source project isn't available
- Want a Hyperframes-native version of something made in AE / Figma / etc.

Works best for motion graphics, kinetic type, UI mockups, logo reveals. For live action / 3D / VFX, bring those as video clips and edit around them in Hyperframes.

## Directory layout

Each reverse-engineer project lives at `videos/<project-name>/`. Path-1 artifacts (source video, frame extractions, analysis doc) sit at the top level. The composition itself lives in a `remake/` subfolder — keeping it cleanly separable so it can be duplicated later as a template for path-2 (repurposed-for-new-content) projects without dragging along the original source material.

```
videos/
  <project-name>/
    source.mp4                 # original, unmodified
    source-audio.m4a           # byte-exact audio (codec copy)
    source-audio.wav           # PCM WAV for editing / audio-reactive analysis
    frames/                    # every frame at source fps, 1920 wide
      f_00000.png … f_<NNNNN>.png
    FRAMES_ANALYSIS.md         # frame-by-frame description
    BEATS.md                   # scene-level beat sheet (optional)
    comparison.mp4             # side-by-side vs source
    remake/                    # Hyperframes project (the "template")
      index.html               # root — stitches chunks via data-composition-src
      compositions/
        chunk-1-<name>.html
        chunk-2-<name>.html
        chunk-N-<name>.html
      renders/
        v1.mp4, v2.mp4, …
        <project-name>-final.mp4
```

## Step 1 — Full probe

```bash
ffprobe -v error -show_streams -show_format source.mp4
```

Record **all** of: width × height, fps (`r_frame_rate`), total `nb_frames`, video bitrate, audio codec / sample_rate / channels / bit_rate, duration (both stream and format).

Paste the relevant fields into `BEATS.md` (or a notes section of `FRAMES_ANALYSIS.md`) so downstream steps are anchored to real numbers.

## Step 2 — Audio extraction (dual format)

**Always extract in two formats.** The byte-exact m4a is what the remake uses in playback; the WAV is for editing, slicing, or audio-reactive analysis (e.g. beat detection driving visuals).

```bash
# Byte-exact, no re-encoding
ffmpeg -v error -y -i source.mp4 -vn -c:a copy source-audio.m4a

# PCM WAV for editing / analysis
ffmpeg -v error -y -i source.mp4 -vn -c:a pcm_s16le -ar 48000 -ac 2 source-audio.wav

# Verify both
ffprobe -v error -show_entries stream=codec_name,sample_rate,channels,duration,bit_rate \
  -of default=noprint_wrappers=1 source-audio.m4a
ffprobe -v error -show_entries stream=codec_name,sample_rate,channels,duration,bit_rate \
  -of default=noprint_wrappers=1 source-audio.wav
```

Verify the reported `duration`, `sample_rate`, and `channels` match the source video's audio stream from step 1.

## Step 3 — Full-density frame extraction

Extract **every frame** at source fps. No downsampling fps, no token-conservation. Downscale spatial only if source is > 1920 wide (keep target canvas resolution, typically 1920).

```bash
mkdir -p frames
ffmpeg -v error -stats -i source.mp4 -vf "fps=<source_fps>,scale=1920:-1" -start_number 0 frames/f_%05d.png
```

Use the source's fps in the `fps=` filter. Filename index = frame number; time = `index / fps`. At 30 fps: `f_00090.png` = 3.000s.

For colour / position sampling accuracy, skip downscaling entirely:

```bash
# Native resolution (use for pixel-exact sampling if disk space allows — ~5 MB/frame at 4K)
ffmpeg -v error -stats -i source.mp4 -vf "fps=<source_fps>" -start_number 0 frames/native_f_%05d.png
```

**Verify:** `ls frames | wc -l` should equal `nb_frames` from step 1.

## Step 4 — Frame-by-frame analysis

Write `FRAMES_ANALYSIS.md`. Work through the video in **chunks**, one scene per chunk. For each chunk, document at a minimum:

1. **Scene identity** — what's visible, what's the intent
2. **Elements present** — every element on screen, with its role
3. **Key frames** — reference frames (with timestamps) that define the start, peak visibility, and exit of each element
4. **Inter-frame descriptions** — for each transition between key frames, describe:
   - What moved: which element(s)
   - How: direction, distance (in px or % of canvas), opacity change, scale change, rotation
   - Over how many frames (= timing in seconds at source fps)
   - Inferred easing: fast-then-slow = `power.out`/`expo.out`, slow-then-fast = `power.in`, overshoot = `back.out(N)`, bouncy = `elastic.out(1, 0.6)`, linear drift = `none`
5. **Colors** — sample hex values directly from frames; don't eyeball
6. **Typography** — identify font by eye (or use WhatTheFont / WhatFontIs). If uncertain, log candidates and pick the closest embeddable font.

**Format for each inter-frame transition:**

```
t=2.050s → t=2.550s (15 frames)
  #wait-text:
    - x: +600px → 0px  (slide in from right)
    - opacity: 0 → 1
    - easing: power3.out (decelerates, ~80% of travel in first 40% of time)
  Duration: 0.500s
```

**Be exhaustive.** If three things move simultaneously in a single frame, describe all three. If the camera (perspective) changes, describe that. If there's a subtle blur, crop, or colour grade shift, note it. Assume nothing.

## Step 5 — Colour sampling (don't eyeball hex)

Use `ffmpeg` to sample the exact pixel value of a text / background / accent region:

```bash
# Sample a 1x1 pixel region at coordinates (x, y) from frame N
ffmpeg -v error -y -i frames/f_00030.png -vf "crop=1:1:600:540,format=rgb24" -frames:v 1 sample.png
python3 -c "from PIL import Image; print(Image.open('sample.png').getpixel((0,0)))"
```

Or use a more practical area average:

```bash
# Sample an 8x8 region, get the average colour
ffmpeg -v error -y -i frames/f_00030.png -vf "crop=8:8:600:540,scale=1:1,format=rgb24" -frames:v 1 sample.png
python3 -c "from PIL import Image; r,g,b = Image.open('sample.png').getpixel((0,0)); print(f'#{r:02X}{g:02X}{b:02X}')"
```

Do this for **every** distinct colour in the palette: each text colour, each background, each accent, each UI element. Log the results in `FRAMES_ANALYSIS.md`.

## Step 6 — Canvas dimensions (MUST match intent)

**Default Hyperframes canvas is 1920×1080.** Set it explicitly to match the source aspect:

| Source resolution      | Canvas                                     |
|-----------------------|--------------------------------------------|
| 1920×1080             | Use defaults (1920×1080)                   |
| 3840×2160 (4K)        | 1920×1080 (aspect matches; 1080p is fine) |
| 1080×1920 (vertical)  | Set `data-width=1080 data-height=1920`    |
| Square / anything else| Set exact dimensions                      |

**Rule:** If you change `data-width` / `data-height`, the `html/body` CSS `width`/`height` MUST match or the composition overflows / misrenders.

## Step 7 — Scaffold

```bash
cd videos/<project-name>
npx hyperframes init remake --audio source-audio.m4a --non-interactive
```

## Step 8 — Chunked build

**Build in chunks. Don't write one monolithic `index.html`.**

Each chunk becomes a sub-composition (HTML file under `remake/compositions/`) referenced by the root via `data-composition-src`. Chunks usually map 1:1 to scenes in the beat sheet, but can be grouped when several short scenes share state.

### Chunk sub-composition structure (sub-compositions use `<template>`!)

```html
<template id="chunk-1-<name>-template">
  <div data-composition-id="chunk-1-<name>" data-width="1920" data-height="1080">
    <!-- scene content here -->
    <style>
      [data-composition-id="chunk-1-<name>"] { /* scoped styles */ }
    </style>
    <script src="https://cdn.jsdelivr.net/npm/gsap@3.14.2/dist/gsap.min.js"></script>
    <script>
      window.__timelines = window.__timelines || {};
      const tl = gsap.timeline({ paused: true });
      // tweens for this chunk…
      window.__timelines["chunk-1-<name>"] = tl;
    </script>
  </div>
</template>
```

### Root index.html references chunks via `data-composition-src`

```html
<div id="root" data-composition-id="main" data-start="0" data-duration="<TOTAL_DURATION>" data-width="1920" data-height="1080">
  <audio class="clip" data-start="0" data-duration="<TOTAL_DURATION>" data-track-index="9" src="source-audio.m4a"></audio>

  <div class="clip" data-composition-id="chunk-1-<name>" data-composition-src="compositions/chunk-1-<name>.html"
       data-start="<T0>" data-duration="<D1>" data-track-index="0"></div>
  <div class="clip" data-composition-id="chunk-2-<name>" data-composition-src="compositions/chunk-2-<name>.html"
       data-start="<T0+D1>" data-duration="<D2>" data-track-index="1"></div>
  <!-- … more chunks … -->
</div>
```

The framework auto-nests each sub-composition's timeline into the root at the declared `data-start`. Chunks use their own internal time (starting at 0 within the chunk).

### Workflow per chunk

1. Write the chunk's HTML + CSS + timeline from the frame analysis
2. Lint: `npx hyperframes lint`
3. Render just that chunk (temporarily set root to only reference this one)
4. Extract the same time range from source:
   ```bash
   ffmpeg -v error -y -ss <start> -t <duration> -i source.mp4 chunk-N-source.mp4
   ```
5. Build a side-by-side comparison for *this chunk only* and iterate until fidelity is high
6. Move to next chunk

## Step 9 — Lint

```bash
cd remake
npx hyperframes lint
```

Fix all errors. `duplicate_media_discovery_risk` is OK for intentional asset reuse (logo across scenes).

## Step 10 — Render

```bash
# Draft while iterating (fast)
npx hyperframes render --quality draft --output renders/v<N>.mp4

# Final delivery
npx hyperframes render --quality high --fps 60 --output renders/<project-name>-final.mp4
```

## Step 11 — Side-by-side comparison (correct ffmpeg)

**Always scale both inputs to the same dimensions before stacking.** Use `hstack`, never `overlay` for side-by-side.

```bash
ffmpeg -v error -y \
  -i source.mp4 \
  -i remake/renders/v<N>.mp4 \
  -filter_complex "\
    [0:v]scale=960:540:flags=lanczos[L];\
    [1:v]scale=960:540:flags=lanczos[R];\
    [L][R]hstack=inputs=2[out]" \
  -map "[out]" -map "0:a" \
  -c:v libx264 -preset veryfast -crf 20 -c:a aac \
  comparison.mp4
```

Output: 1920×540 (two 960×540 panels), source audio preserved.

### `overlay=w` is a trap

An earlier attempt used `overlay=w` to place the second video at x=W on a padded canvas. If heights differ or the pad canvas height is wrong, the second video gets pushed off-frame and one panel goes all black. **Don't do this — always `hstack` after equal scaling.**

## Step 12 — Iterate to indistinguishability

Play comparison side-by-side at full speed, half speed, and 4x slow. For each delta:

- **Typography off:** swap font family; match letter-spacing and font-weight exactly; run `npx hyperframes lint --verbose` to see if the compiler warns about unsupported fonts
- **Colour off:** re-sample with ffmpeg (Step 5)
- **Timing off:** adjust `data-start` / `data-duration` and tween time positions — use the frame analysis timing to frame-lock
- **Motion feel off:** try different GSAP eases. Most common mismatches: `power3.out` vs `expo.out` vs `back.out(1.6)`. Match overshoot and settle feel.
- **Layout off:** check the common `xPercent` vs `x` trap — if you use CSS `translate(-50%,-50%)` for centering, GSAP `xPercent` will *override* that baseline. Use GSAP `x` (px) to compose with existing CSS transforms.

Re-lint, re-render, rebuild comparison. Repeat.

## Fidelity expectations

| Source type                                | Realistic ceiling |
|--------------------------------------------|-------------------|
| Motion graphics / kinetic type / UI + text | 90–98% (approaching indistinguishable) |
| Logo reveals, data viz, explainers         | 85–95% |
| 2D character animation (AE-style)          | 60–80% |
| Live action / 3D / VFX-heavy               | 25–45% — bring original clips in as video inputs |
| Shader-heavy bespoke transitions           | 70–85% — depends on match with `@hyperframes/shader-transitions` |

## Gotchas checklist

- [ ] Canvas `data-width` / `data-height` matches intent (and `html/body` CSS matches)
- [ ] Audio extracted in BOTH m4a (byte-exact) and wav (for analysis/editing)
- [ ] All N frames extracted, count verified against `nb_frames`
- [ ] FRAMES_ANALYSIS.md covers every chunk with inter-frame descriptions
- [ ] Colours sampled from frames, not eyeballed
- [ ] Adjacent scenes on alternating track indices (no same-track overlap)
- [ ] Every timed element has `class="clip"`
- [ ] Sub-compositions wrapped in `<template id="…-template">`; standalone root is NOT wrapped
- [ ] `window.__timelines["<composition-id>"] = tl` at bottom of each sub-composition's `<script>`
- [ ] No `Math.random()`, `Date.now()`, `repeat: -1`, or `async` timeline construction
- [ ] No exit animations (no `gsap.to(…, opacity: 0)`) except on the final scene
- [ ] **Comparison video scales both inputs to equal dimensions before `hstack`**
- [ ] Typewriter / sequenced state changes via `tl.set` at time positions, not `tl.call`
- [ ] GSAP `x`/`y` (px) not `xPercent`/`yPercent` when CSS already uses `translate(-50%,-50%)` for centering — avoids overriding the CSS baseline

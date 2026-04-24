---
name: use-template
description: Duplicate an existing Hyperframes remake as a template and retarget it for new content. Use when a user wants to "reuse", "adapt", "duplicate", "copy", "retarget", "repurpose", or "make a new video based on" an existing remake — with a new story, brand, or product, but keeping the scene structure, timing, and motion language that already works. Also use when a user says "like xdc-launch but for <X>" or "same video but swap <A> for <B>". For reverse-engineering a new MP4 from scratch (when the user has a source video they want to replicate), use the create-new-template skill instead.
---

# use-template

Drive the path-2 workflow in the `videos/` repo: copy an existing `remake/` folder as a template, then systematically retarget every scene, asset, and brand touchpoint to the new content. Output: a new working project that shares motion language with the source template but tells a different story.

## Before starting

1. **Read**:
   - `videos/README.md` — repo conventions (the two paths, shared asset lib, layout rules)
   - The source template's `remake/index.html` and `remake/compositions/*.html` — this is what you're inheriting
   - `videos/xdc-launch/remake/index.html` — a worked example of retargeting (duplicated from gensyn-remake)
2. **Skills alongside**: `hyperframes`, `gsap` are installed in this repo's `.claude/skills/`. Use them for motion/authoring rules.
3. **Confirm with the user**:
   - Source template (default: `gensyn-remake/remake/` — it's designed to be the reference template)
   - New project name (kebab-case, e.g. `plasma-partnership`, `base-morpho-launch`)
   - New story: one sentence describing what the new video is announcing
   - Assets the user is providing (logos, screenshots, backgrounds)
   - Should the music bed stay, change, or be silent

## Philosophy

Treat the source remake as a **scaffold**, not a mood board. The scene structure, sub-composition pattern, timing math, 3D card swoop, and typographic rhythm are what you're keeping. The brand names, specific assets, color accents, and scene-level copy are what you're replacing.

**Every named element in the source gets a decision**: keep-as-is, rewrite, or cut. Don't leave orphan content behind. In xdc-launch's history, "access Uniswap v3 pools" survived two rendering passes before someone noticed it was leftover from the gensyn version — explicit scene-by-scene decisions prevent this.

## The flow

### 1. Scaffold

```bash
cd videos
cp -R <source-template>/remake/ <new-project>/remake/
cd <new-project>/remake

# Refresh assets from the shared library (source of truth for brand art)
rm -rf assets
cp -R ../../oku-assets assets

# Rename music if this is path-2 (no source.mp4): source-audio.m4a → music.m4a
# Update the <audio src="…"> in index.html to match
mv source-audio.m4a music.m4a
# (edit index.html: src="source-audio.m4a" → src="music.m4a")

# Update meta.json with the new project's id + name
```

### 2. Scene inventory

**This is the load-bearing step.** Read the source template's `index.html` and `compositions/*.html`. For every scene (each `<div class="scene clip">` block + each sub-composition reference), list:

| Scene id | Source content | Decision | New content |
|---|---|---|---|
| `chunk-1-chain-selector` | scrolls to Gensyn | keep structure, rewrite | scroll to \<new chain\> |
| `chunk-2-wait-live` | "Morpho is live on XDC" | keep or rewrite | \<new announcement text\> |
| `s-morpho-zoom` | Morpho + XDC coin overlap | rewrite | \<new logo reveal\> |
| `s-earn / s-and / s-borrow` | kinetic word flashes | usually keep | adjust word list |
| `s-with-morpho` | "with Morpho" lockup | rewrite or keep | \<new partner\> |
| `s-lp` | Morpho Earn UI tilted | rewrite | \<new product screen\> |
| `s-xdc-morpho` | closing pair lockup + "Morpho on XDC" | rewrite | \<new lockup + caption\> |
| `s-oku / s-okutrade` | oku lockup + oku.trade typing | usually keep | keep |

Write this inventory in the conversation before editing HTML. **No scene skips "decision" status — orphan gensyn/xdc text has shipped before because a scene slipped through.**

### 3. Asset swaps

New brand art goes into `videos/oku-assets/<category>/<name>.<ext>` first (the shared library is the source of truth), THEN is picked up by the project's `assets/` copy via `cp -R`. Do not put one-off art directly in the project.

Existing asset categories (see `oku-assets/README.md`):
- `oku/` — Oku brand marks
- `chains/` — chain logos (xdc, base, plasma, …)
- `protocols/` — DeFi protocol marks (morpho, …)
- `ui-screens/` — product screenshots for UI-reveal scenes
- `backgrounds/` — full-frame plates

HTML references them as `assets/<category>/<name>.png` — paths inside the project's local `assets/` copy.

### 4. Per-scene content edits

For each scene where the decision is "rewrite":

- **Chunk sub-compositions**: edit the `.html` file in `compositions/`. Keep the GSAP timeline structure, swap the elements and text.
- **Kinetic text scenes**: change the word list in the HTML. Check if the new phrase fits at the current font-size — long phrases (>20 chars at 180px) overflow the 1920px canvas. Shrink font-size to compensate (xdc-launch dropped "Morpho is live on XDC" from 180px to 150px for fit).
- **Logo lockups**: the pair-lockup pattern in xdc-launch (two coins slightly overlapping + caption) is reusable — swap the `<img>` sources.
- **UI-reveal scene**: swap the screenshot `<img src="assets/ui-screens/...">`. Keep the 3D swoop tween unless you want a different entrance.
- **Palette**: text color (`#FFFFFF` in xdc-launch), accent glows (`rgba(30,58,110,…)` for XDC navy in xdc-launch). Update where relevant.

### 5. Timing

If you cut or extend scenes, update:
- Each affected scene's `data-start` and `data-duration`
- The root `data-duration` on `#root`
- The `<audio class="clip">`'s `data-duration` (and optionally `data-audio-fade-out` if the music source is longer than the new root duration and would otherwise hard-cut)
- Every corresponding GSAP `tl.to/from/set(…, position)` time

### 6. Render + verify

```bash
cd remake
npx hyperframes lint              # 0 errors; duplicate_media_discovery_risk warnings OK
npx hyperframes render --output renders/v1.mp4

# Verify audio on every render
ffprobe -v error -show_entries stream=codec_type -of default=noprint_wrappers=1 renders/v1.mp4
# MUST show both video AND audio

open renders/v1.mp4
```

Iterate. Cull intermediate renders (`v1..vN-1`) when the final is approved — keep only `renders/<project>-final.mp4`.

## Gotchas (from xdc-launch's real iteration history)

- **Orphan content.** "Uniswap v3 pools" stayed in the HTML past multiple renders because the retarget pass was scene-by-scene decided but not scene-by-scene CHECKED. Scan the rendered MP4 for any mention of the source template's brand names before calling it done.
- **Text width at edge.** Long phrases at default font-size (180px) overflow 1920px canvas silently. If a retarget adds words, recompute width: ≈ `font-size × chars × 0.5`. Drop font-size until it fits with ~200px margin on each side.
- **Back-easing bounces read as playful.** If the new story is serious (announcement, compliance, financial), replace `back.out(1.5)`-style entrances with blur-to-focus fades (`filter: blur(60px) → blur(0px)` with `power2.out`). xdc-launch did this pass when coin sweeps felt too kinetic against a moody bg.
- **Background swap cascades.** If the new project uses a full-frame background image (like `bg-nebula.png`), you must ALSO remove the black `background: #090909` from body, and from any sub-composition's scoped CSS — otherwise the bg is covered by the sub-comp's opaque fill.
- **Symlinks don't render.** Hyperframes' render server 404s on files behind a symlink. `assets/` must be a real directory (copy of `oku-assets/`), not a symlink. Refresh with `rm -rf assets && cp -R ../../oku-assets assets` when the shared lib changes.
- **Audio duration mismatch.** If the new project is shorter than the music bed, set `data-audio-fade-out="0.8"` on the audio clip so the trim doesn't produce a hard cut.
- **meta.json drift.** After `cp -R`, `meta.json` still says the old project name. Update `id` and `name` to match the new project before shipping.

## Worked example: xdc-launch (duplicated from gensyn-remake)

Read `videos/xdc-launch/remake/index.html`. Key decisions made during the retarget:
- **Kept**: chunk-1 chain selector pattern, chunk-2 two-phrase structure, earn/and/borrow kinetic flashes, UI card 3D swoop, oku lockup, oku.trade typing finale.
- **Rewrote**: chunk-1 row 4 to XDC coin + glow retinted navy/silver; chunk-2 phrase 2 to "Morpho is live on XDC"; Morpho logo zoom → Morpho+XDC overlap reveal; closing lockup to Morpho+XDC with "Morpho on XDC" caption.
- **Cut**: trade/any/token kinetic flashes, Swap button + cursor, Swapped toast, "access Uniswap v3 pools" phrase (all off-theme for a Morpho-deployment announcement).
- **Duration**: 28.62s → 25.2s after removing ~9s of trade/swap content; audio fade-out added.
- **Palette**: Gensyn pink body text (`#F8D4D0`) → white (`#FFFFFF`). Gensyn-pink accent glow → XDC navy/silver glow.
- **Assets**: pulled xdc/plasma/base/morpho/morpho-earn/bg-nebula into `oku-assets/<category>/`, refreshed project `assets/` copy.

## When you're done

- Every scene from the source template has a documented decision (keep / rewrite / cut), and the new project reflects those decisions
- `npx hyperframes lint` clean
- Final render verified to have audio
- No orphan references to the source template's brand names in HTML or rendered MP4
- `renders/<new-project>-final.mp4` delivered; intermediate `v1..vN-1` culled
- New `oku-assets/<category>/` entries are present (not stranded in the project root)
- `meta.json` updated

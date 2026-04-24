# Frame-by-Frame Analysis — `source.mp4`

**Reference:** 3840×2160, 30 fps, 28.666667s, 860 frames total.
**Frames on disk:** `frames/f_00000.png` … `frames/f_00859.png` (scaled to 1920 wide).
**Frame ↔ time:** `t = frame_index / 30` seconds.

**Audio:** AAC-LC, 48 kHz stereo, 189 kbps, 28.667s. Ambient pad + subtle rising tone through chain selector, soft bass swell at kinetic-type hero moments, reward-stinger around the LEGENDARY-HOODIE-equivalent reveal (not re-examined yet).

---

## Global palette (sampled from frames, not eyeballed)

| Role                                      | Hex      | Sampled from |
|-------------------------------------------|----------|---------------|
| Canvas background                         | `#090909` | f_00000 corner |
| Kinetic-type pink (bright / "active")     | `#F8D4D0` | f_00075 text fill (dominant colour, 7388 px) |
| Kinetic-type pink (dim / "entering word") | `#A89085` | f_00068 dim "The" (visual read, refine with sampling) |
| UI white (chain labels, "Ethereum")       | `#FCFCFC` | f_00000, "Ethereum" letters (2468 px) |
| UI muted text (dim chain rows)            | `#333333` | f_00000 "Plasma" letters |
| Ethereum icon blue                        | `#5C80EC` | f_00000 ETH circle (1349 px) |
| Base icon blue                            | `#0052FF` | visual, Base brand blue |
| Gensyn icon pink (in selector, un-glowed) | `#E0C4C0` | f_00030 icon centre |
| Selection pill border / subtle outline    | `~rgba(255,255,255,0.10)` | visual — pill reads as a thin bright outline, not a fill |
| Gensyn-select blue glow (rim peak)        | `#182C48` | f_00055 pill border region (108 px) |
| Gensyn-select blue glow (outer bleed)     | `#0C1420 → #070B0F` | f_00055 outer area (falls off fast) |

---

## Typography

- **Primary sans-serif:** reads as Söhne / SF Pro / Inter — humanist sans with single-storey `g` visible in "over" and soft geometric curves. Letter-spacing is tight but not touching (~`letter-spacing: -0.01em`). Weight ≈ 500 (medium). Closest embeddable Google Font: **Inter** (use weight 500, `letter-spacing: -0.01em`). If a licensed copy of Söhne is available, prefer it.
- Kinetic-type size at hero (full "The wait is over" visible on screen): the text height is ~140–150 px in a 1080-tall frame. `font-size ≈ 180px` at 1920×1080 canvas is approximately correct (checked against cap-height ratio).

---

## Chunk 1 — Chain selector (frames 0–60, 0.000s–2.000s)

### Elements present

- **Chain list container** (centred, ~700 px wide, 540 px tall, contains 3 visible rows)
- **Selection pill** — a fixed vertically-centred row that gets a subtle border outline (no colour fill; the "darker than bg" feel is just a ≤5% white outline + very faint inner tint). Pill does NOT move vertically; the list scrolls through it.
- **Per row:** circular icon (~76 px) + label at `font-size ≈ 52px, weight 500, color #FCFCFC for selected, #333333 for faded (opacity ≈ 35%)`

### Row layout & vertical geometry

Three rows visible at any time, stacked with ~200 px gap between row centres. In the 1080-tall canvas the selected row sits at y ≈ 540 (centre of frame). Faded rows at y ≈ 290 (above) and y ≈ 790 (below).

### Motion

**The selection pill stays fixed at screen centre.** The list (a vertical stack of 5 items — Plasma, Ethereum, Base, Gensyn, World) translates upward as a rigid column, bringing each item through the pill zone in turn.

| Frames      | Time        | Δ           | What moves                                                             |
|-------------|-------------|-------------|------------------------------------------------------------------------|
| f_00000     | 0.000s      | —           | Ethereum centred & selected. Plasma faded above. Base faded below.     |
| f_00000→015 | 0.000→0.500s| 15 frames   | List scrolls up by ~250 px (one row). Base lands centred.              |
| f_00015     | 0.500s      | hold 0s     | Base selected. Ethereum faded above, Gensyn faded below.               |
| f_00015→030 | 0.500→1.000s| 15 frames   | List scrolls up by ~250 px. Gensyn lands centred.                      |
| f_00030     | 1.000s      | hold 0s     | Gensyn selected (no glow yet). Base faded above, World faded below.    |
| f_00030→045 | 1.000→1.500s| 15 frames   | Blue glow fades in around the pill. Pink Gensyn icon brightens slightly. |
| f_00045     | 1.500s      | —           | Glow visible, building.                                                 |
| f_00055     | 1.833s      | —           | Glow at peak intensity.                                                 |
| f_00060     | 2.000s      | —           | Glow still present; scene about to dissolve to black.                  |

### Inferred motion details

- **Scroll easing:** each 15-frame (0.500s) scroll pulse feels **snappy in, smooth settle** — matches `power3.out` or `expo.out`. The item doesn't overshoot; it decelerates cleanly into place.
- **Between pulses:** there's no hold between pulse 1 (ETH→Base) and pulse 2 (Base→Gensyn); the list scrolls through Base as an intermediate rather than pausing there. However, at frames 15 and 30 the motion IS at rest, which suggests each pulse is a distinct tween with a brief (~0.05s) settle before the next begins. Implementation can chain two 0.5s tweens with no gap.
- **Glow envelope:** fades in from 0 → full over ~15 frames starting at f_00030 (1.000s). Peaks around f_00055 (1.833s). No pulse / sine-wave modulation — just a one-shot fade-in.
- **Glow structure:** a crisp 1–2 px blue ring exactly on the pill border (`#182C48`), plus a wider soft outer bloom (`box-shadow: 0 0 80px rgba(100,150,255,0.5)`). No glow on the text itself.

### Chain icons — visual description

- **Plasma** (row 1): dark sector / phonograph-record style mark. A circular icon with a clockwise-rising conic-gradient from black to grey. No bright colour.
- **Ethereum**: saturated blue circle `#5C80EC` with the classic ETH glyph (two stacked triangles forming a diamond) in white, top triangle fully opaque, bottom half slightly reduced opacity (~75%).
- **Base**: grey rounded-square frame containing a solid Base-blue square `#0052FF`.
- **Gensyn**: transparent background, with the pixel-diamond mark rendered in pink `#E0C4C0`. The diamond is a stepped rhombus outline (~6 pixel-cells per edge).
- **World**: dark circle with a grey crescent / broken ring (a partial "W" or "E" mark).

### Implementation recipe

```html
<div class="chain-list">   <!-- will translateY -->
  <div class="chain-row"> Plasma </div>
  <div class="chain-row"> Ethereum </div>
  <div class="chain-row"> Base </div>
  <div class="chain-row"> Gensyn </div>
  <div class="chain-row"> World </div>
</div>
<div class="selection-pill"></div>   <!-- absolute, always centred -->
```

Animate `.chain-list` `y: 0 → -250 → -500` over two 0.5s `power3.out` tweens. Drive each row's `opacity` and pill-bg based on its distance from screen centre (simpler: hardcode per-frame state for three stages via `tl.set` at stages 0.5, 1.0 — but the lerp version reads smoother). Glow tween: `tl.to("#sel-pill", { boxShadow: "..." }, 1.0)` over 0.5s, `power2.out`.

---

## Chunk 2 — "The wait is over" → "Gensyn is live" (frames 60–210, 2.000s–7.000s)

### Scene 2a — "The wait is over" (frames 60–120, 2.000s–4.000s)

#### Observed key frames

| Frame   | Time   | Description |
|---------|--------|-------------|
| f_00060 | 2.000s | Still showing chain selector with Gensyn glow |
| f_00063 | 2.100s | Selector fading, scene nearly clear |
| f_00065 | 2.167s | Scene 2 begins. Only "The" visible, positioned left-of-centre, dim pink / beige (`~#A89085`). Small size — either still in entrance scale-up or tuned to be smaller at this moment. |
| f_00068 | 2.267s | "The" larger, still left-of-centre, still dim. Cap-height ≈ 180 px (so text at hero-size already). |
| f_00072 | 2.400s | Full phrase "The wait is over" visible. All words mostly bright; "over" the slightly-dimmer rightmost word. |
| f_00075 | 2.500s | HERO frame. "The wait is" bright `#F8D4D0`; "over" still slightly muted (transitional) |
| f_00083 | 2.767s | All four words at bright `#F8D4D0`. Text nicely centred. |
| f_00090 | 3.000s | Text shifted left — "T" clipped off the left edge. "he wait is over" visible, all bright. |
| f_00095 | 3.167s | Similar to f_090, slightly more leftward drift. |
| f_00105 | 3.500s | "he wait is over" (similar position, possibly crept slightly more left). |
| f_00110 | 3.667s | Text drifted further left — "wait is over" visible. |
| f_00115 | 3.833s | Transition moment. "Gensyn" (new scene) bright on the left, "over" (old scene tail) visible on the right. Two elements coexisting briefly. |
| f_00120 | 4.000s | "Gensyn is" bright on left, "er" remnant far right. Old scene almost fully exited. |

#### Animation decomposition

1. **Entrance (frames 63–72, ~0.3s):** the phrase appears as it's sliding in from the right. Individual words brighten sequentially as they enter the "reading zone" (centre of screen). At f_068 only "The" is visible and dim; by f_072 the full phrase is visible, with "over" (last to arrive) still slightly desaturated; by f_083 all words are at full pink.
2. **Hero hold (frames 72–88, ~0.5s):** phrase centred, fully bright. Minor drift imperceptible.
3. **Exit drift (frames 88–115, ~0.9s):** phrase slides left at a steady pace (linear-feeling). Letters exit past the left edge one by one: "T" gone by f_090, "he" gone by f_110, leaving "wait is over" visible on the right half of the screen. By f_115 the new scene's text has arrived and only "over" (rightmost word of scene 2a) remains on the right edge.

#### Per-word colour modulation — observed pattern

Words appear to progress through three states as they slide through the frame:

- **Not yet reached centre (right side of screen):** `~#A89085` — desaturated pink / greige
- **At or past centre ("read"):** `#F8D4D0` — full bright pink
- **Exiting left of centre:** remains `#F8D4D0` until clipped off-screen

This creates a "spotlight" effect where only the currently-central-or-past words are fully lit. The two plausible implementations:

- **Option A (simpler):** each word is a `<span>` with its own GSAP tween animating `color` from `#A89085 → #F8D4D0` timed to when it would cross screen centre.
- **Option B (prettier, single tween):** the whole phrase is one element with a CSS `background: linear-gradient(90deg, bright 0 50%, dim 50% 100%); background-clip: text; color: transparent;`. As the text slides left, words move from the "dim side" of the gradient to the "bright side." No per-word scripting required.

Option B matches the observed behaviour more cleanly and lets the word transition happen as a function of position rather than time. Recommended.

#### Inferred motion numbers

- **Slide speed (exit drift):** ~560 px over 27 frames (0.9s) ≈ `620 px/s` steady. In a 1920-px canvas the whole phrase is ~1000 px wide, so the phrase travels ~56% of its own width over 0.9s.
- **Entrance:** text enters from the right with a similar speed, but with a visible deceleration into the hero position (suggests `power3.out` ease, ~0.5s).
- **Total on-screen duration:** ~2.0s (t=2.00 → t=4.00).

#### Font — scene 2

Same as global (Inter 500, -0.01em letter-spacing, 180 px). No weight variation.

### Scene 2b — "Gensyn is live" (frames 115–210, 3.833s–7.000s)

#### Observed key frames

| Frame   | Time   | Description |
|---------|--------|-------------|
| f_00115 | 3.833s | "Gensyn" entering on left, "over" (scene 2a tail) on right |
| f_00120 | 4.000s | "Gensyn is" on left, "er" remnant at far right |
| f_00135 | 4.500s | (expected: full "Gensyn is live" centred, hero hold — not yet re-examined in detail) |
| f_00150 | 5.000s | (expected: all bright, holding) |
| f_00180 | 6.000s | (expected: text drifting left) |
| f_00210 | 7.000s | (expected: scene ending, "any" starting) |

Likely follows the same entrance-hero-drift pattern as scene 2a, with longer hero hold (scene lasts ~3.0s vs 2.0s).

**TODO:** read frames 130, 145, 160, 180, 195, 205 at higher density to confirm drift timing and where the phrase peaks in brightness.

---

## Observations affecting the remake

1. **Background is #090909, not #050505.** Update root canvas.
2. **Kinetic-type pink is #F8D4D0, not #F6D4C6.** Update `.ktype` colour.
3. **Selected row isn't a filled pill — just a thin outline.** Current remake used a more-visible white-tint fill; reduce to `border: 1px solid rgba(255,255,255,0.10)` with no fill.
4. **Word-level colour modulation is a real effect** — current remake has the whole phrase at uniform opacity. To close the gap, implement Option B (gradient-clip text) with a slide that moves the text behind a stationary bright-dim gradient mask.
5. **Chain selector is a continuous scroll, not 3 crossfading snapshots.** Refactor to one 5-item list that translateYs, with a fixed selection pill. This produces smoother transitions.
6. **ETH icon blue is `#5C80EC`, not `#627EEA`.** Minor but fix.
7. **The Gensyn-selected glow is a thin crisp ring + soft bloom**, not a wide fuzzy rectangle. Reduce the current `boxShadow` spread/blur.

---

## TODO (remaining chunks, to be filled in)

- [ ] **Chunk 3 (7.0s–12.6s):** "any" / "token" / "trade" flashes, Swap button, Swapped USDC → AI toast
- [ ] **Chunk 4 (12.6s–17.2s):** pixel Gensyn zoom + squash, "access Uniswap v3 pools"
- [ ] **Chunk 5 (17.0s–21.5s):** "earn" flash, 3D-tilted LP Manager UI, camera drift
- [ ] **Chunk 6 (21.5s–28.67s):** "gensyn" lockup (serif wordmark reveal), "oku" Oku logo lockup, "oku.trade" typing + caret, fade-to-black

Chunks 3–6 will receive the same level of detail (key frames, sampled colours, motion decomposition, implementation recipe) once the chunks-1–2 implementation lands and the palette/typography corrections are confirmed visually in the remake.

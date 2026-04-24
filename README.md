# videos

Templates, workflows, and worked examples for building announcement videos with
[Hyperframes](https://github.com/heygen-com/hyperframes) — HTML + CSS + GSAP, rendered
to MP4 via headless Chromium.

Two ways to use this repo:

1. **[Reverse-engineer an MP4](./PROCESS.md)** — take a delivered video and
   rebuild it as an editable Hyperframes composition, chunk by chunk, aiming for
   visually indistinguishable output. Example: [`gensyn-remake/`](./gensyn-remake/).
2. **Duplicate a template** — copy an existing `remake/` folder and retarget it
   for new content (new brand, new story, keep the motion language). Example:
   [`xdc-launch/`](./xdc-launch/) — duplicated from `gensyn-remake/` and rewired
   to announce a different product.

Both workflows are formalized as Claude Code skills in
`.claude/skills/create-new-template/` and `.claude/skills/use-template/` — if you're
using Claude Code, say "reverse-engineer this mp4" or "duplicate xdc-launch for X"
and they'll trigger.

## Requirements

- **Node.js** — any recent LTS. Hyperframes is invoked via `npx hyperframes …`,
  which fetches on demand.
- **FFmpeg** — for path-1 audio/frame extraction and side-by-side comparisons.
  `brew install ffmpeg` on macOS.
- **Python 3** with Pillow — only for path-1 color sampling. `pip install Pillow`.
- **Claude Code** (optional) — the skills in `.claude/skills/` automate the workflows.
  Install: <https://docs.claude.com/en/docs/claude-code>.

## Quick start

Clone and render one of the examples to verify your environment:

```bash
git clone <this-repo> videos
cd videos/gensyn-remake/remake
npx hyperframes render --output renders/test.mp4
ffprobe -v error -show_entries stream=codec_type -of default=noprint_wrappers=1 renders/test.mp4
# should show both video AND audio
```

## Layout

```
videos/
├── README.md             (you are here)
├── PROCESS.md            MP4 → HTML reverse-engineering workflow (path 1)
├── .claude/skills/       Claude Code skills for both workflows + Hyperframes framework
├── oku-assets/           Shared brand art library (logos, screenshots, backgrounds)
│
├── gensyn-remake/        Path-1 example — reverse-engineered from source.mp4
│   ├── source.mp4        the video being replicated
│   ├── FRAMES_ANALYSIS.md per-scene descriptions from the workflow
│   └── remake/           the working Hyperframes composition
│
└── xdc-launch/           Path-2 example — duplicated from gensyn-remake/remake
    └── remake/           retargeted content (different story, same scaffolding)
```

See [`PROCESS.md`](./PROCESS.md) for the path-1 walkthrough and
[`oku-assets/README.md`](./oku-assets/README.md) for how the shared asset library
is organized.

## Conventions

- **Each project's `remake/` should be self-contained.** Shared brand art lives in
  `oku-assets/` (source of truth) and is *copied* into each project as
  `<project>/remake/assets/`. Refresh via `cp -R oku-assets <project>/remake/assets`
  when the shared lib changes. (Copies, not symlinks — the Hyperframes render
  server doesn't follow symlinks.)
- **Path-1 artifacts live at the project root**, not inside `remake/`: `source.mp4`,
  `source-audio.wav`, `frames/`, `FRAMES_ANALYSIS.md`. This keeps `remake/` clean
  for duplication as a template.
- **Renders:** keep only `renders/<project>-final.mp4`. Draft iterations
  (`v1.mp4 … vN.mp4`) are gitignored.
- **Audio filename convention:** `source-audio.m4a` for path-1 projects
  (extracted from the source video), `music.m4a` for path-2 projects where
  the audio is just a music bed with no source.

## Credits

- [Hyperframes](https://github.com/heygen-com/hyperframes) — the HTML-to-video framework
- [GSAP](https://gsap.com/) — the animation library Hyperframes compositions use

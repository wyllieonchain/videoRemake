# oku-assets/

Shared asset library — **source of truth** for brand art, chain/protocol
logos, UI screenshots, and backgrounds. Each project gets a **copy** of this
library at `<project>/remake/assets/` (not a symlink — the Hyperframes render
server doesn't follow symlinks through its doc root). When this library
changes, refresh each project's copy:

```bash
rm -rf <project>/remake/assets
cp -R oku-assets <project>/remake/assets
```

## Folder layout

```
oku-assets/
├── oku/                    Oku brand marks
│   ├── oku-logo.png                # icon-only, black on transparent
│   ├── oku-wordmark-black.png      # full wordmark, black on transparent
│   ├── oku-wordmark-white.png      # full wordmark, white on transparent
│   └── oku_logo_vertical-legacy.png  # legacy dual-variant (black-on-white
│                                   #   stacked over white-on-black);
│                                   #   prefer the two transparent-bg files
│                                   #   above for new work
│
├── chains/                 Chain logos / coin icons
│   ├── xdc.png             # XDC coin (navy-rim silver, white X)
│   ├── plasma.svg          # Plasma (forest green)
│   └── base.png            # Base (blue rounded square)
│
├── protocols/              DeFi protocol marks
│   └── morpho.png          # Morpho (blue circle, butterfly glyph)
│
├── ui-screens/             Product screenshots for UI-reveal scenes
│   ├── morpho-earn.png             # Oku's Morpho Earn page (vault list)
│   └── morpho-earn-single-vault.png  # Oku Earn page focused on one vault
│
└── backgrounds/            Full-frame background plates
    └── bg-nebula.png       # moody blue-grain nebula
```

## Referencing from a composition

From a project's `index.html` or sub-composition, reference files via the
local `assets/` symlink:

```html
<img src="assets/chains/xdc.png" alt="XDC"/>
<img src="assets/protocols/morpho.png" alt="Morpho"/>
<img src="assets/oku/oku-wordmark-white.png" alt="oku"/>

<style>
  .bg { background: url("assets/backgrounds/bg-nebula.png") center/cover; }
</style>
```

At project scaffold, copy the library into the project:

```bash
cp -R oku-assets <project>/remake/assets
```

## Adding new assets

Drop new files into the right subfolder; don't stash loose art in a project
root. If an asset only ever applies to one video (one-off lockup, custom
stat card), keeping it inside that project's `remake/` is fine — but if it's
likely to be reused, put it here instead.

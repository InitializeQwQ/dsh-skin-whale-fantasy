# dsh-skin-whale-fantasy

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](LICENSE)
![Platform](https://img.shields.io/badge/platform-web-blue)
![Version](https://img.shields.io/badge/version-1.0.0-green)

English | [中文](README.zh-CN.md)

**Whale Girl · The Unreached (鲸鱼娘 · 未至之境)** is a standalone dark theme for DeepSeek Harness (DSH). Enable the plugin to apply the theme. Disable it to restore the previous appearance.

This [fork](https://github.com/InitializeQwQ/dsh-skin-whale-fantasy) keeps scrolling messages above the composer, so the whale background stays visible through it. Based on the [original standalone plugin](https://github.com/jiangwangyang/dsh-skin-whale-fantasy).

![hero](docs/screenshots/whale-fantasy.jpg)

## Features

- Translucent navy panels and cyan accents let the wallpaper show through the composer and changed-file cards.
- A 2.58-second blink animation loops behind a dimming layer that keeps text readable.
- The client bundles the styles and video, so the skin needs no network requests at runtime.

## Installation

**DSH compatibility** — The declared range is `^0.3.0-rc.1`. Plugin activation has been verified only on DSH Desktop `0.3.0-rc.1`. The `0.3.0` stable release has not been tested.

In **Plugins → Add plugin**, paste the full repository URL below. After installation, enable `dsh-skin-whale-fantasy`.

`https://github.com/InitializeQwQ/dsh-skin-whale-fantasy`

For CLI installation, use the profile that runs your DSH instance.

```bash
# Desktop
dsh plugin --profile desktop add github:InitializeQwQ/dsh-skin-whale-fantasy

# Web
dsh plugin --profile web add github:InitializeQwQ/dsh-skin-whale-fantasy
```

## Usage

- The theme uses its dark palette even when the system is in light mode.
- Enable only one of this plugin and `@linxin666/dsh-client-ui-skin-center` at a time. They share the `data-dsh-skin` attribute and control the wallpaper.
- To turn the theme off, disable or remove it in **Plugins**. To uninstall it from the desktop profile via the CLI, run `dsh plugin --profile desktop remove dsh-skin-whale-fantasy`.

## How It Works

The theme runs in the browser. [The asset module](src/client/skin-assets.ts) exports the palette and layout rules as multiline CSS strings alongside the embedded video. [The client](src/client/index.ts) adds the styles to `document.head`, sets `html[data-dsh-skin="whale-fantasy"]`, and makes the page background transparent. The video, 50% dark blue overlay and gradient share a fixed layer behind the interface.

When the plugin is disabled, `ctx.effect` cleanup removes the styles, theme attribute, event listeners and wallpaper, releases the video URL and restores the previous page background.

### The Background Video

The video lives at `assets/whale-blink-loop.mp4` (base64-inlined into `src/client/skin-assets.ts`): it is the upstream 25.5 s loop trimmed to the 2.58 s blink segment (frames 378-439, 15.71 s–18.29 s; the line-construction intro is dropped, and the remaining blink cycles seamlessly). Upstream download: [jsDelivr CDN](https://cdn.jsdelivr.net/gh/zhu1090093659/dsh-web@dev/market/dist/assets/skins/whale-fantasy/assets/whale-fantasy-loop.mp4) (fallback: [GitHub raw](https://raw.githubusercontent.com/zhu1090093659/dsh-web/dev/market/dist/assets/skins/whale-fantasy/assets/whale-fantasy-loop.mp4)). Reproduce with:

```bash
ffmpeg -ss 15.7083 -i whale-fantasy-loop.mp4 -frames:v 62 \
  -c:v libx264 -crf 19 -preset slow -pix_fmt yuv420p -an \
  -movflags +faststart assets/whale-blink-loop.mp4
```

At runtime the video is decoded from its inlined base64 into a blob URL and handed to a muted, looping, inline `<video>` element with `object-fit: cover` — no network fetch ever happens.

## Build from Source

```bash
pnpm install
pnpm build        # bundles lib/index.js + lib/client.js (assets ship with the repo - no download step)
```

## Project Structure

```
.
├── cordis.patch.yml      # bundle patch: inserts the plugin row into the web roster
├── package.json          # exports, dsh.bundle / dsh.client manifest
├── lib                   # build output (committed, so git installs need no build step)
├── assets
│   └── whale-blink-loop.mp4   # trimmed background video; base64 source of skin-assets.ts
└── src
    ├── index.ts          # host side (empty implementation)
    └── client
        ├── index.ts      # client side (styles, wallpaper and cleanup)
        └── skin-assets.ts   # skin assets (CSS + video, all inlined)
```

## Credits

The skin itself — `skin.json` / `skin.css` / `patches.css`, the palette, all holographic HUD rules, and the background video — is the original work of **stushansusu**, published under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Source: https://github.com/zhu1090093659/dsh-web/tree/dev/market/dist/assets/skins/whale-fantasy.

## License

This standalone plugin and its adaptations are distributed under [CC BY-NC-SA 4.0](./LICENSE).

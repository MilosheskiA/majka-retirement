# majka-retirement

A single-screen countdown to **20 April 2028** — months, days, and hours:minutes with a blinking colon,
on a sky-blue gradient that is rolled fresh on every launch, plus a randomly placed sticky note
carrying one of 150 messages about the retirement waiting at the end of it.

Built to be added to an iPhone Home Screen: it installs as a standalone web app,
works offline, and never expires or needs re-signing.

## Install on iPhone

1. Open the site in **Safari** (not Chrome): https://milosheskia.github.io/majka-retirement/
2. Tap **Share** → **Add to Home Screen**
3. Name it and tap **Add** — it launches full screen, with no browser chrome.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: layout, styles, countdown, sky, note placement |
| `messages.js` | The 150 messages |
| `manifest.json` | Standalone display mode, name, icons |
| `sw.js` | Service worker — caches everything so it opens with no signal |
| `icon-*.png` | App icon at 180 / 192 / 512 / 1024 |

After changing any file, bump `VERSION` in `sw.js` so phones pick the update up.

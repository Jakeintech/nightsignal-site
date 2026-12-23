# nightsignal-site

Public website for **Night Signal**, a co-op forest survival game for iPhone, for 1 to 4 players.
*Night falls fast. Keep the fire burning.*

Live at <https://jakeintech.github.io/nightsignal-site/> (GitHub Pages, from `main` /).

| Page | URL |
|---|---|
| Home (App Store marketing URL) | `/` |
| Guide: surviving the night | `/how-to-survive-the-night.html` |
| Guide: playing solo and offline | `/offline-solo-survival-game-iphone.html` |
| Press kit | `/press.html` |
| Support and FAQ (App Store support URL) | `/support.html` |
| Privacy Policy (App Store privacy URL) | `/privacy-policy.html` |
| Terms of Use | `/terms-of-service.html` |

Keep the support, privacy and marketing URLs exactly as they are: App Store Connect points at them (`appstore/listing.json` and `appstore/app-info.json` in the game repo).

## How it is built

Plain HTML and one stylesheet (`assets/site.css`). No build step, and no third-party requests of any kind: fonts and images are served from this repo, and there are no analytics, cookies or CDNs.

- **Type:** Alegreya Sans, the game's typeface, in three weights (400 text, 700 emphasis, 800 headings), self-hosted as woff2 in `assets/fonts/` with its SIL Open Font License text. The woff2 files were converted locally from the game's TTFs (`NightSignal/Assets/Art/Fonts/`) with every table stored untransformed and Brotli-compressed; DSIG was dropped. They are not subset, so every glyph the game ships is available.
- **Colour:** the game's night palette, as in `appstore/creative/assets.json`: night `#0B1726` down to deep night `#05080E`, ember `#E8843C`, signal teal `#3CC9B4`, parchment text `#EFE6D2` and mist `#A9B3BF`. The site is dark in every theme, like the game (`color-scheme: dark`). Every text pairing meets WCAG AA; body text is 11.8:1, links (teal) 8.8:1, ember 6.7:1, and the ember button carries deep-night text at 7.4:1.
- **Accessibility:** skip link, landmarks, alt text that quotes each screenshot's headline, 44 px targets, visible focus, AA contrast, smooth scrolling only without `prefers-reduced-motion`. Mobile first: no horizontal scroll at 375 px.
- **Look:** the App Store set's background (`render.py` `background()`): `.stage` sections carry an ember glow low in the middle and a dot grid that is clear in the middle and stronger toward the edges. A headline's second part takes ember, as the store headlines do.
- **Images:** screenshots and key art as WebP (`srcset`), icons as PNG, every `img` with `width` and `height`. Press downloads are full-size JPEG and PNG.
- **Honesty:** the copy says what the App Store listing says. The key art is an illustration and is always captioned that way, never as a capture of play. The screenshots are the App Store set: real captures, framed with their headlines. The age rating is given as expected (9+) until App Store Connect confirms it.

## What is generated

`scripts/publish_site.py` in the Night Signal repo (`~/Developer/GitHub/NightSignal`) writes these files; edit the sources there, not the outputs here:

| Output here | Source in the NightSignal repo |
|---|---|
| `assets/img/icon-512.png`, `icon-192.png`, `apple-touch-icon.png`, `favicon.png`, `assets/press/nightsignal-icon-{1024,512}.png` | `NightSignal/Assets/Art/UI/AppIcon_1024.png` |
| `assets/img/key-art-{960,1920}.webp`, `assets/press/nightsignal-key-art-1920x1080.jpg` | `Distribution/AppStore/promo/key_art_1920x1080.jpg` |
| `assets/press/nightsignal-key-art-square-1080.jpg` | `Distribution/AppStore/promo/key_art_square_1080.jpg` |
| `assets/img/shots/NN-<scene>{,-small}.webp` (1434 and 717 px wide), `assets/press/nightsignal-screenshot-NN-<scene>.jpg` (2868 x 1320) | `appstore/screenshots/final/APP_IPHONE_67/*.png` |
| `assets/img/og.png` (1200 x 630) | `appstore/marketing/social/link-preview-1200x630.png` |
| `assets/listing.json` | `appstore/listing.json` (public copy only) |

It also rewrites the text between these marker comments. Everything outside them is edited here by hand.

| Marker | Page | Contents |
|---|---|---|
| `<!-- promo -->` | index | hero paragraph: the listing's promotional text, minus "Night falls fast." |
| `<!-- ld -->` | index | JSON-LD `VideoGame` (adds `downloadUrl` and the offer with `--store-live`) |
| `<!-- screenshots -->` | index | the gameplay screenshots (the set's screens that have a headline) |
| `<!-- press-copy -->` | press | one-line, short and long descriptions from the listing |
| `<!-- press-shots -->` | press | every screenshot in the set, with full-size downloads |
| `<!-- appmeta -->` | every page | empty, or `<meta name="apple-itunes-app" content="app-id=...">` with `--store-live` |
| `<!-- store-cta -->` | index (twice) | "Coming soon to the App Store", or "Download on the App Store" with `--store-live` |
| `<!-- store-release -->` | press | the Release line of the fact sheet |

The alt text for each screenshot is its headline (from `appstore/creative/assets.json`) followed by a description in `SCENES` in `publish_site.py`.

### Written by hand

The two guide pages are not touched by `publish_site.py`. Their numbers (fire fuel, night lengths, creature ranges, beacon defense) come from `GameConfig.cs`, `EnemyBrain.cs` and `RunSession.cs` for version 1.0.0. Check them again when the game's balance changes, and keep the `FAQPage` JSON-LD the same as the visible answers.

## Publishing

From the NightSignal repo:

```bash
python3 scripts/publish_site.py             # regenerate here and commit (never pushes)
python3 scripts/publish_site.py --no-commit # regenerate only; review with git diff here
python3 scripts/publish_site.py --push      # ...then push to origin main
fastlane site                               # the same as the first line
fastlane site push:true                     # the same as --push
```

`--push` refuses to run unless this repo is on `main`, so a branch cannot be published by accident.

### First publish

This repo has no remote yet. Create `jakeintech/nightsignal-site` on GitHub, add it as `origin`, push `main`, and turn on GitHub Pages from `main` / (root). Then check that the App Store URLs above load.

### Launch day

`--store-live` takes the App Store id from `appstore/app-info.json` (`app_id`). That id exists as soon as the App Store Connect record does, long before release, so the flag alone decides the store state: pass it only once Night Signal is actually live.

```bash
python3 scripts/publish_site.py --store-live --no-commit   # review: git -C ../nightsignal-site diff
python3 scripts/publish_site.py --store-live --push
```

From then on pass `--store-live` on every run; without it the site goes back to "Coming soon" (the script warns when that is about to happen). The Fastfile's `site` lane does not pass `--store-live` yet; add it there on launch day.

## Contact

info@jakeawilliams.com

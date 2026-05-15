# THE NEXT MILLION — slide deck

An offline talk by Astro (Saigon, 2026).
13 slides, browser-based, terminal/CRT aesthetic, looping video heroes.

## Run it

Option A — double-click `index.html`. Most browsers will play it directly.

Option B (recommended, for video autoplay) — serve the folder over a local server:

```bash
cd the-next-million
python3 -m http.server 4848
# then open http://localhost:4848
```

## Controls

- `→` / `Space` / right-click anywhere — next slide
- `←` — previous slide
- `F` — fullscreen
- `Home` / `End` — first / last slide

## Structure

```
the-next-million/
├── index.html        single-file deck (HTML + CSS + JS)
└── art/
    ├── 01-boot.png   poster for slide 1
    ├── 01-boot.mp4   looping video for slide 1
    ├── 02-origin.png  …  poster
    ├── 02-origin.mp4  …  video
    └── …             same pattern, slides 03–13
```

Slide 11 (the axiom quote) is intentionally typography-only — no image.

## The 13 slides

| # | File          | Beat |
|---|---------------|------|
| 01 | boot.sys       | Title + boot animation, hands+lotus in CRT window |
| 02 | who_am_i.exe   | Origin — Saigon → designer → America → Home |
| 03 | ai_changes.now | AI is leverage — one person, $1M company |
| 04 | depth_to_width | Vertical depth → horizontal impact (you + agents) |
| 05 | codepet.init   | Codepet — 12 + AI = founder |
| 06 | codepet.loop   | The Codepet method — framework before speed |
| 07 | academy.boot   | Codepet Academy — Gen Alpha, ship weekly |
| 08 | working_alone  | Building with AI is lonely |
| 09 | why_murror     | #1 ChatGPT use case in 2025 = therapy |
| 10 | writing.habit  | I write to find myself |
| 11 | axiom.quote    | "If you can't write it, you don't understand it" |
| 12 | murror.exe     | Murror — a mirror you write into |
| 13 | thank_you.exit | Closing — write one paragraph tonight |

## How to customise

- **Text** — search for each `<section class="slide" data-title="…">` in `index.html`. Edit the headline, tag, or sub-line right there.
- **Replace an image or video** — drop a new file into `art/` with the same filename. No code change needed.
- **Change a slide's color tone** — find the slide's `data-tone="…"` attribute. Available tones: `boot`, `origin`, `ai`, `shape`, `codepet`, `loop`, `academy`, `lonely`, `health`, `writing`, `axiom`, `murror`, `end`. Each tone maps to a `--tone` and `--tone-2` color (defined near the top of the `<style>` block).
- **Add a slide** — duplicate any existing `<section class="slide">` block and adjust.

## Fonts

Loaded from Google Fonts at runtime: `VT323`, `Press Start 2P`, `Major Mono Display`, `IBM Plex Mono`. Needs internet on first load (then cached).

## Browser support

Tested in Chrome. Should work in any modern Chromium / Safari / Firefox.
Videos use `autoplay muted loop playsinline` — required for mobile / Safari autoplay.

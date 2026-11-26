# SắcÂm: Music by Color

A redesign of the **MelodyBox** music library template. Each genre is a color, so you pick music by mood instead of reading genre names.

**Live demo:** https://hatrang196.github.io/SacAm-MelodyBox/

## Overview

| | |
| --- | --- |
| Base app | MelodyBox (music library and player) |
| New name | SắcÂm ("Sắc" = color, "Âm" = sound) |
| Goal | Browse and play music by color and mood |
| Target users | Students and young listeners who enjoy mixed genres |
| Theme | Pink × galaxy: night-sky background with stars and nebula glow |

## Features

- **Color filter:** six swatches (All, Ballad, Rap, Red, Gold, Lofi) filter the song list. Pure CSS with radio inputs and sibling selectors, no JavaScript.
- **Hero with vinyl:** a spinning record and a "now playing" card with a working audio player.
- **Track list:** one row per song with number, cover, title, genre badge, duration and player. Each row expands to show details and notes.
- **Listening queue:** a horizontal, snap-scrolling carousel.
- **Add-song form:** HTML validation, redirects to `form-result.html`. Nothing is saved.
- **Mood panel:** a short mood guide for each genre.
- **Responsive:** breakpoints at 1100px, 820px and 560px. The table turns into cards and the menu scrolls sideways on mobile.
- **Accessible:** visible focus rings, labelled audio players, and `prefers-reduced-motion` support.

## What changed from MelodyBox

| Area | MelodyBox | SắcÂm |
| --- | --- | --- |
| Palette | Dark navy, mint accent | Galaxy purple, pink accent, five genre colors |
| Navigation | Left sidebar | Sticky top bar, five-bar logo |
| Hero | Tilted cover image | Spinning vinyl and player card |
| Filter | Small pill buttons | Large color swatches |
| Songs | 3-column card grid | Row-based track list |
| Queue | 2-column grid | Horizontal carousel |
| Data | 6 sample songs, 4 genres | 8 songs, 5 color groups |

## Project structure

```
.
├── index.html        # Page markup
├── styles.css        # All styling and media queries
├── form-result.html  # Form confirmation page
└── assets/
    ├── covers/       # SVG album covers
    └── audio/        # Short WAV samples
```

## Run locally

No build step is needed. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Customize

Genre colors are CSS variables in `styles.css`:

```css
:root{
  --c-ballad:#ff4fa3; --c-rap:#8b5cf6; --c-do:#e11d48;
  --c-vang:#f5a524;   --c-lofi:#14b8a6;
}
```

To add a song, copy an `<article class="track">` block in `index.html` and set its `data-genre` to `ballad`, `rap`, `do`, `vang` or `lofi`. The row color, badge and filter update automatically.

## Notes

- Audio files are short instrumental samples for demonstration.
- Song details show short written notes instead of lyrics. Paste lyrics into a `.note` block only if you have the right to use them.

## Credits

Based on the MelodyBox template from the Web Programming course. Redesigned for a course lab assignment.

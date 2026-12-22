# Learn with Obil

Animated slide lessons for Cambridge O Level and A Level Physics, Maths and Computer Science.
Live site: https://learnwithobil.obil-alpha.workers.dev/

## What is in this folder

| Path | What it is |
|---|---|
| `index.html` | The whole website: home page, subject and level pages, contact page |
| `img/` | Logo, favicon and the pictures used on the site (deck covers and banner stills) |
| `fonts/` | Fredoka and Nunito, stored here so the site needs no outside font service |
| `physics/o-level/` | Light and Waves slides |
| `physics/a-level/` | Gravitation, Electric fields, Capacitance, Magnetism and AC slides |
| `maths/a-level/` | Integration slides |

Every slide deck is one HTML file that also works offline. Inside a deck: arrow keys, the
bottom bar, a click or a swipe move through it; F is full screen; the bar has
"Website" and "HTML" (download) buttons.

## Slide decks

| Deck | Level | File | Slides |
|---|---|---|---|
| Gravitational fields | A Level Physics 9702 | `physics/a-level/gravitation-slides.html` | 59 |
| Electric fields | A Level Physics 9702 | `physics/a-level/electric-fields-slides.html` | 59 |
| Capacitance | A Level Physics 9702 | `physics/a-level/capacitance-slides.html` | 51 |
| Magnetic fields & electromagnetic induction | A Level Physics 9702 | `physics/a-level/magnetism-slides.html` | 93 |
| Alternating Current | A Level Physics 9702 | `physics/a-level/ac-slides.html` | 38 |
| Light | O Level Physics 5054 | `physics/o-level/light-slides.html` | 89 |
| General Properties of Waves | O Level Physics 5054 | `physics/o-level/waves-slides.html` | 31 |
| Integration | A Level Maths 9709 (P1) | `maths/a-level/integration-slides.html` | 38 |

## Adding a new deck

1. Put the deck's HTML in the right folder, e.g. `maths/o-level/`.
2. Put a cover picture in `img/` (16:9, about 960 × 540).
3. In `index.html`, find `const SITE = {` and add one line under that level's `slides: [ ... ]`:

```js
{ title: "Trigonometry", code: "Topic 6", text: "One sentence about the deck.", file: "maths/o-level/trig-slides.html", thumb: "img/trig-cover.jpg", live: "img/trig-live.jpg", at: 12, short: "Trig", count: 40 },
```

`live` is the picture shown in the rotating tablet on the home page and `at` is the slide
it opens at. Leave `live` out if the deck should not appear in the tablet.

## Publishing

The site is static. Upload the folder's contents to the GitHub repository; Cloudflare
rebuilds the site automatically after each commit.

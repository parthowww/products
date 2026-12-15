# Products

Hub and concept demos for `products.parthasarathiadhikary.in`.

## Run locally

Requires Node.js. From this directory, run:

```powershell
node server.js
```

Open the `READY` URL printed in the terminal. The server starts on port `3002` and moves to the next available port if needed.

## Contents

- `index.html` — products hub (self-contained): selected work, interactive widgets, commission tiers with INR/USD toggle, and enquiry dialog.
- `demos/somna.html` — Somna sleep brand, a scroll-driven night from 22:00 to 07:00.
- `demos/d2c.html` — Vélo Atelier, a titanium bicycle drawn by scroll, with a build enquiry dialog.
- `demos/saas.html` — Vortx, an agent infrastructure concept with a terminal typed by scroll.
- `demos/portfolio/` — bundled portfolio preview and its assets (unchanged).

## Hero background and name

- The hero background is `assets/hero-bg.webp` (a generated topographic-contour image). To use your own photo, replace that
  file (same name) or change the `url(assets/hero-bg.webp)` in the `.hero-bg` rule in `index.html`. A dark gradient sits on
  top so the headline stays readable on any image.
- Your name starts large in the centre and, as you scroll, shrinks into the top-left corner of the nav. It is a real link and
  keeps your `Parthasarathi Adhikary` accessible name. With reduced motion on, it starts docked in the corner.

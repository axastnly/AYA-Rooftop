# AYA Rooftop — Long Light

A single-page scrollytelling site for AYA, the rooftop at West Beach, Palm Jumeirah.

Scrolling drives the whole scene: a pinned golden-hour hero where the sun sets behind
the skyline, a pan up through open sky to the AYA wordmark, a horizontal photo reel
walked sideways by vertical scroll, and a night view with the pool still lit.

## Structure

| Path | What it is |
| --- | --- |
| `index.html` | The entire site — markup, CSS and the GSAP/ScrollTrigger scene |
| `photo.webp` | Rooftop hero photograph (1672×941) |
| `mask.webp` | Alpha mask — keeps only the buildings, skyline and pool |
| `pool-mask.webp` | Alpha mask for the pool water, used by the SVG shimmer filter |
| `evening/*.webp` | Six photos in the "An evening at AYA" reel |

No build step. GSAP loads from cdnjs and the typefaces (Instrument Serif, Inter)
from Google Fonts; everything else is in the repo.

## Running locally

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000 — open it over HTTP rather than as a `file://`
path, or the CSS mask images will not load.

## Notes

- Without `prefers-reduced-motion`, or if GSAP fails to load, the page falls back
  to a static golden-hour hero with the later sections on a flat night background.
- The dusk and night frames are CSS-filtered grades of the single golden-hour
  photograph. Swap in real dusk/night exposures and drop the `filter` on
  `.fg .f-dusk` and `.fg .f-night`.
- The pool shimmer is disabled under 640px wide and under reduced motion.

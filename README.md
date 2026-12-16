# Provenova (shelved concept)

Provenova was a system of record for quantum computing. Its open SDK tied each run to the exact calibration and
hardware state that produced it, so a result could be reproduced, compared, cited and audited. From October 2026
it also ran a plain-English tracker of how fast quantum computers are improving, built from published
experiments, calibration records and independent benchmarks.

It started in July 2026 and was shelved in December 2026. Building it was an excellent way to learn about
provenance and quantum technology, but other players in this space are more deeply entrenched.

This repository holds the provenova.net home page and tracker as they stood when Provenova was shelved, served
at https://provenova.benrichardson.dev. The tracker's data is from 16 December 2026. Sign-in, registration and
the app's own pages are taken out, and the docs links point to the Markdown in the code repository:
https://github.com/ben-gy/provenova

More of Ben's products: https://lab.benrichardson.dev/?type=product

## Files

`docs/` is the static site GitHub Pages serves: `index.html`, `tracker/index.html`, the tracker's data as
`tracker/data.json` and the logo, saved from the live site, plus `CNAME` and `.nojekyll`. Tailwind and Plotly
load from their CDNs, as they did on the live site.

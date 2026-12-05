# HSI Data Investigation: SPLIB07 and ECOSTRESS

Live page: <https://vclab.github.io/spectrum-text-data/>

This page documents the SPLIB07 and ECOSTRESS hyperspectral data investigation from Mumtaz
Ali's Mitacs Globalink Research Internship at the Visual Computing Lab, Ontario Tech
University. It is a static copy of the `hsi.alimumtaz.com` documentation page: plain HTML,
CSS and JS, with no Node runtime and no backend server. This build drops the live site's
FastAPI API, password gate and download access codes.

## Hosting

GitHub Pages serves this repository from the root of the `main` branch. There is no build
step. All asset paths are relative, so the page works under any sub-path.

Keep the empty `.nojekyll` file. Without it, GitHub Pages runs Jekyll, which skips folders
whose names start with an underscore, so `_next/` (all scripts, styles and fonts) would
not be served.

To check the page locally, run `python3 -m http.server` in this folder and open
<http://localhost:8000/>.

## Contents

- The full page and the sample explorer (word cloud), both with real data.
- Pre-generated JSON (`data/splib07.json`, `data/ecostress.json`) backs the explorer in
  place of a live API call: 633 SPLIB07 materials with their generated text descriptions,
  and the 1,947 ECOSTRESS records that have a spectrum (filename and category only; see
  Licensing).
- A Download section that describes the data at each pipeline stage. Its "request access"
  button opens a pre-filled email; the page serves no data files.

The Next.js source is not in this repository; these files are its static export.

## Licensing

USGS SPLIB07 is CC0 (public domain), so this build includes its generated text
descriptions. The ECOSTRESS site states no redistribution terms, so **this build bundles no
ECOSTRESS data files or description text**, only filenames and categories, which are index
metadata rather than the library's content. Wherever ECOSTRESS content would appear, the
page links to the official library at <https://speclib.jpl.nasa.gov/>.

## Not included

- No downloadable dataset files. The live site's gated downloads depended on its backend;
  this build describes what exists and asks visitors to request it by email.
- No model results, retrieval scores or experiment findings. The page documents the data
  only; that work is in a paper under review.

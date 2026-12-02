# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Personal portfolio site served by GitHub Pages from the `main` branch of `spitflame209/spitflame209.github.io`. Pushing to `main` deploys it. The site is plain static HTML and CSS: there is no build step, package manager, linter or test suite.

## Running locally

Open `index.html` directly in a browser, or serve the folder so links behave as they do on Pages:

```
python -m http.server 8000
```

## Structure

- `index.html` + `mainstyle.css`: the one-page portfolio, with a fixed nav, a welcome section, a 2×2 grid of project tiles (it collapses to one column under 768px) and profile links.
- Each project tile has its own CSS class (`.tribute`, `.survey`, `.wpadmin`, `.techdoc`) that sets a screenshot from `profilepageassets/` as the tile background. To add or replace a tile, add the `<div class="project-tile X">` in `index.html`, add a matching `.X` background-image rule in `mainstyle.css` and put the screenshot in `profilepageassets/`. If the tile count changes from 4, also update `grid-template-rows` in `.projects-section` and the media query.
- `projects/`: standalone freeCodeCamp-style pages (tribute, survey, tech doc, product), each paired with its own stylesheet (`<name>Page.html` + `<name>CSS.css`). They share nothing with the main page. `productPage.html` exists but currently has no tile in `index.html`.
- Colour palette, reused by hand throughout `mainstyle.css` (there are no CSS variables): `rgb(97,119,141)`, `rgb(76,100,124)`, `rgb(185,188,190)`.

## Conventions / gotchas

- Use forward slashes in all `href`/`src` paths, never Windows-style backslashes.
- GitHub Pages is case-sensitive, so asset filenames (e.g. `Tributepagesnip.png`, `TechDocpagesnip.png`) must match their references exactly.

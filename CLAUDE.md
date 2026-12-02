# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Personal portfolio site served by GitHub Pages from the `main` branch of `spitflame209/spitflame209.github.io`. Pushing to `main` deploys it. The site is plain static HTML and CSS: there is no build step, package manager, linter or test suite.

## Running locally

Open `index.html` directly in a browser, or serve the folder so links behave as they do on Pages:

```
python -m http.server 8000
```

To check the page visually, take a screenshot with headless Chrome (installed at `C:/Program Files (x86)/Google/Chrome/Application/chrome.exe`):
`chrome.exe --headless=new --disable-gpu --hide-scrollbars --virtual-time-budget=4000 --window-size=1280,2000 --screenshot=<out.png> <url>`
- Without `--virtual-time-budget`, the hero's `rise` intro animation is caught partway through and the headline looks faded or half missing.
- Headless Chrome on Windows won't lay out narrower than ~500px, so `--window-size=390,...` looks clipped. To check mobile, screenshot a wrapper page that holds the site in a 390px-wide `<iframe>`.

## Structure

- `index.html` + `mainstyle.css`: the one-page portfolio. It has a sticky header, a hero built around the headline "How can I help?", a Work list and a Get in touch section. The page uses 12-column grids (`.hero-body`, `.project-tile`) that collapse to one column at 640px.
- Each project is an `<article class="project-tile">` holding a screenshot link (`.project-shot`, hidden from assistive tech because it duplicates the text link) and a `.project-text` block with a title, a one-line description and a link. To add a project, copy an article and put its screenshot in `profilepageassets/`; no CSS changes are needed.
- Work items can link to external sites and apps (e.g. Renewed Recovery at renew-recover.ai.studio), not just to `projects/`. Screenshots are about 2.1:1 (e.g. 1600×760); a headless Chrome capture at that size works, and the `<img>` width/height should match the file.
- `projects/`: standalone freeCodeCamp-style pages (tribute, survey, tech doc, product), each paired with its own stylesheet (`<name>Page.html` + `<name>CSS.css`). They share nothing with the main page. `productPage.html` and `tributePage.html` exist but currently aren't listed in `index.html`.
- The design tokens are CSS variables in `:root` in `mainstyle.css`: the colour palette (`--sky`, `--ink`, `--violet` from the favicon, `--mist`, `--line`), the fonts (Alegreya and Alegreya Sans, loaded from Google Fonts in `index.html`) and the type scale (`--step-*`). Reuse these rather than hard-coding new values.
- Violet is used for the hero headline and for links only. Don't use it as a background or to highlight individual words.
- The IDs `#welcome-section`, `#navbar`, `#projects`, `#profiles`, `#profile-link` and the `.project-tile` class are kept from the freeCodeCamp portfolio requirements, so don't rename them.

## Conventions / gotchas

- Use forward slashes in all `href`/`src` paths, never Windows-style backslashes.
- GitHub Pages is case-sensitive, so asset filenames (e.g. `Tributepagesnip.png`, `TechDocpagesnip.png`) must match their references exactly.
- After pushing, Pages updates within ~1 minute. To confirm, run `curl -s "https://spitflame209.github.io/?nc=$RANDOM" | grep '<new text>'` (the query string gets around caching). The `gh` CLI isn't installed.

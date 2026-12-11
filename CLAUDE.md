# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Kakaha is an offline-first PWA for logging bowel movements: Bristol stool type, color, volume and tags. It's plain HTML/CSS/JS with no framework, bundler, package manager, tests or linter. All data stays in the browser's `localStorage`.

## Running and deploying

- **Run locally:** serve the repo with any static server. Service-worker and manifest paths assume the app lives under `/kakaha/`, so serve the *parent* directory and open the subpath:
  `cd .. && python3 -m http.server 8000`, then open `http://localhost:8000/kakaha/`
- **Deploy:** every push to `main` triggers `.github/workflows/static.yml`, which uploads the whole repo root to GitHub Pages as-is. Nothing is built, so every file in the root gets published, `kakaha.zip` included.
- **Cache busting:** `sw.js` caches the files listed in `URLS` under `kakaha_<VERSION>`. When you change any cached asset, bump `VERSION`. When you add a new asset, add it to `URLS`. The fetch handler is network-first with a cache fallback. Its comment says "cache-first", but the code is network-first.

### Known path inconsistency (left over from the rename)

- the service-worker registration at the bottom of `index.html` (`/kakaha/sw.js`, scope `/kakaha/`)
- the canonical link and privacy link in `index.html`
- the logo in `tableau.json`

## Architecture

`index.html` loads two classic scripts in order. There are no ES modules; everything is a global.
1. `data.js` defines `translations` (`ru` / `en`).
2. `script.js` contains all app logic. It is split into numbered sections with Russian headers: constants, state, DOM refs, localization, utilities, person calculations, storage, navigation, calendar, day list, record form, tag editor, date/time picker, profile, stats, modal and init. An IIFE at the end bootstraps the app.

### Pages and navigation

There are four `<section>`s in `index.html`: `#calendar-page`, `#record-page`, `#stats-page` and `#person-page`. `renderPage()` shows one by toggling `.hidden`, and the bottom nav is hidden on the record page. Pickers (`#when-picker`, `#tags-editor`, `#person-picker`) and `#modal` are overlays inside those pages.

### Data model (`localStorage`)

- `records`: an array of `{created, pooped, bristol, color, volume, tags}`.
  - `created`: an ms timestamp used as the record id.
  - `pooped`: a Date, stored as an ISO string and turned back into a Date in `loadRecords()`.
  - `bristol`: 0–7. `0` means "nothing came out" (a failed attempt). Calendar aggregation leaves these out, and stats show them only when "with fails" is on.
  - `color`: a color key (see below).
  - `volume`: the 0–99 slider position, not grams.
  - `tags`: an array of tag display strings.
- `tags`: the user's tag list, stored as plain strings. It falls back to the localized `S.defaultTags`.
- `person`: `{sex: boolean (true = male), weight, age, volume}`. `setPersonVolume()` derives `volume` (the expected grams per movement) from BMR, fiber and frequency tables. `getVolume(i)` turns slider position `i` into grams relative to that value.

### Cross-file invariants

- **Color keys** (`white`, `gray`, `yellow`, `orange`, `light-brown`, `brown`, `dark-brown`, `black`, `green`, `red`) must match in all of these places:
  - `SCALES` in `script.js` (the weight used when picking a day's dominant color and Bristol type)
  - `colors` in both languages in `data.js`
  - the `--inner-<key>` / `--outer-<key>` CSS variables in `style.css`, for both the light theme and the `prefers-color-scheme: dark` block

  Adding a color means touching all of them.
- **i18n:** `setLanguage()` picks `ru` when `navigator.language` starts with `ru`, otherwise `en`. It assigns the table to the global `S` and fills every element with `data-i18n`, `data-i18n-placeholder`, `data-i18n-title` or `data-i18n-aria-label`. New UI strings need a key in both `ru` and `en`. Dynamic text reads `S.<key>` directly.
- **Calendar cache:** each rendered month's DOM is cached in `calendarPages`, keyed by `100*year + month`. Any code that changes `records` must reset `calendarPages = {}` before re-rendering, or the calendar shows stale data.
- **Icons:** UI icons are `<symbol>`s in `sprite.svg`, used as `<use href="sprite.svg#id">`. The Bristol icons are `bristol-0` … `bristol-7`.

## Conventions

- Code comments, section headers and `TODO.md` are written in Russian. The default document language is `ru`.
- Styling uses CSS custom properties defined in `:root` in `style.css`, with a dark-mode override block. Layout uses utility classes such as `row`, `gap-*`, `pad-*`, `width-500` and `hidden`.

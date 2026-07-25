# AGENTS.md

## Cursor Cloud specific instructions

This repo is a **static HTML/CSS/JS website** (`MedievalSteve.github.io`) deployed via GitHub Pages. There is no backend, database, build step, or package dependencies (`package-lock.json` is an empty stub and there is no `package.json`).

### Running locally (required for dev/testing)

Pages load shared `navigation.html` and content fragments (e.g. `characters/*.html`) via client-side `fetch()`. These requests **fail under the `file://` protocol** due to browser security rules, so you must serve the site over HTTP:

```
python3 -m http.server 8000
```

Then browse `http://localhost:8000/index.html`. Python 3 is preinstalled; no install step is needed. Any static file server works (e.g. `npx --yes serve`), but `python3 -m http.server` is simplest.

### Structure

- `index.html` — landing page linking to the three sections.
- `big-space-travel-far.html` + `characters.html`, `npcs.html`, `locations.html`, `organizations.html`, `ships.html`, etc. — Traveller RPG campaign hub; these fetch fragments from the matching subdirectories (`characters/`, `npcs/`, ...).
- `wrestling-game.html`, `medieval-reenactment.html`, `bio.html` — other personal sections.
- `Images/` — local static images.

### Lint / test / build

There is **no** linter config, test suite, or build pipeline in this repo. Verification is manual: serve over HTTP and confirm pages render and `fetch()`-loaded content appears (no blank areas / CORS errors in the console).

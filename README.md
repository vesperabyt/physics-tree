# Physics Tree

**▶ Live demo:** https://physics-tree-tool.pages.dev/
**▶ English-only version:** https://physics-tree-en.pages.dev/

> A Christmas tree decorated with the great equations of physics.

Physics Tree is an interactive Christmas tree whose ornaments are the great equations of physics — E = mc², the Schrödinger equation, Heisenberg's uncertainty principle, Maxwell's equations, Newton's laws, entropy, the Navier–Stokes equations and more. Snow falls, the tree glows, and each equation ornament can be explored up close. The project ships in Persian and English: the main site detects your browser language and offers an FA | EN switch at the top, and a separate English-only version is deployed as well.

## Features

- Interactive tree with formula ornaments: E = mc², Schrödinger equation, uncertainty principle, Maxwell's equations, Newton's second law, Boltzmann entropy and Navier–Stokes
- Falling snow and glowing lights; click an ornament to explore its formula up close
- Bilingual: Persian (`fa.html`) and English (`en.html`) with an FA | EN switch at the top
- The home page auto-detects the visitor's browser language and redirects to the right version
- A separate English-only deployment with no language switch

## How to use

1. Open the live demo — it loads in your browser's language automatically.
2. Use the FA | EN switch at the top to change language at any time.
3. Click the formula ornaments on the tree to explore each one up close.

## Run locally

No build step and no dependencies. Clone the repository and open `index.html` in any modern browser:

```bash
git clone <this-repo-url>
cd <repo-folder>
# then simply open index.html, or serve it:
python3 -m http.server 8000
# visit http://localhost:8000
```

## Tech

Vanilla HTML, CSS and JavaScript in a single self-contained file. Everything runs fully client-side in the browser — there is no backend, no account and no tracking, and your files never leave your device.

## License

MIT — free to use, modify and share.

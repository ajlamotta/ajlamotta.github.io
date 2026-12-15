# AJ LaMotta’s personal website

A minimal, responsive academic website for GitHub Pages. Plain HTML and CSS, with no build step or external dependencies.

## Editing

- `index.html`: name, academic background, and portrait.
- `styles.css`: typography, spacing, and mobile layout.
- `images/aj-lamotta-retouched.png`: current portrait photo. The original is preserved as `images/aj-lamotta.png`. To change the portrait, update the image path and dimensions in `index.html`.

## Preview

Run `python3 -m http.server 8000` from this directory and visit http://localhost:8000.

## Publish

Commit and push the changes to the branch configured for GitHub Pages. In the repository’s **Settings → Pages**, confirm the publishing branch and root folder. The intended address is https://ajlamotta.github.io/.

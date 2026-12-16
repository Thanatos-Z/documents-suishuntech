# Repository instructions

## Project shape

- This repository is a single-page static documentation site.
- Keep it dependency-free: no framework, build step, or runtime package is needed.
- `index.html` contains the page markup, inline CSS, and inline JavaScript.
- The production site is deployed from `main` to Cloudflare Workers.

## Editing the documentation

- Preserve the existing dark theme, responsive layout, sidebar navigation, search, scroll tracking, collapsible API examples, copy buttons, and syntax highlighting.
- Give each new top-level documentation section (`h2`) a unique `id` and add a matching sidebar link.
- Protocol examples are grouped by `h3` under `#protocols` and `#images`; the page script converts those groups into collapsed `<details>` elements.
- The lightweight highlighter infers Bash/curl, Python, and JSON from the first line of each code block. Extend it only when adding another language.
- Keep API keys as obvious placeholders such as `sk-你的key`. Never add real credentials or customer data.
- Clearly distinguish image understanding (`/v1/responses`) from image generation (`/v1/images/generations`) and editing (`/v1/images/edits`). Keep request content types accurate, especially multipart uploads.
- Use the exact model IDs and protocol availability shown in the console; do not imply that every model supports every endpoint.

## Assets

- `logo-32.png`, `logo-180.png`, and `logo-512.png` are versions of the same site mark with transparent rounded corners.
- Preserve the supplied logo artwork when changing image transparency, sizes, or references.
- `index.html` references `/logo-32.png` for the favicon/sidebar and `/logo-180.png` for the Apple touch icon.

## Validation

- Run `git diff --check` after edits.
- Preview locally from the repository root with `python3 -m http.server 4173`, then open `http://127.0.0.1:4173`.
- Check desktop and mobile layouts, in-page anchors, search, expandable examples, copy buttons, and browser-console errors when changing related behavior.
- There is no automated test or build command configured in this repository.
- Pushing to `main` triggers the configured Cloudflare deployment.

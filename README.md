# Portfolio — Maigd Hammoud

Personal portfolio page for a backend developer working with Go, NestJS and Laravel.

**Live:** https://magdramazz.github.io/portfolio/

A single static `index.html` — no build step, no dependencies. Fonts are loaded from
Google Fonts; everything else is inline.

## Local preview

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

## Editing

All content and styling live in `index.html`. The color palette and type stack are CSS
custom properties in the `:root` block at the top of the file:

| token | value | used for |
|---|---|---|
| `--bg` | `#0e0f11` | page background |
| `--panel` | `#16181b` | cards and tags |
| `--accent` | `#d99a3f` | section numbers, links, primary chip |
| `--live` | `#6fae7e` | availability dot, "Present" dates |

The layout is a single column of sections; each is a `.split` (label on the left, content
on the right) that stacks below 820px.

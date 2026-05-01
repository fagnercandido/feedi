# Feedi — Landing page

Static landing page in 10 languages, designed to be hosted on **GitHub Pages**.

## Languages

- English (`en/`)
- Português (`pt/`)
- Español (`es/`)
- Français (`fr/`)
- Deutsch (`de/`)
- 日本語 (`ja/`)
- Русский (`ru/`)
- العربية (`ar/`, RTL)
- हिन्दी (`hi/`)
- 简体中文 (`zh-Hans/`)

`index.html` at the root auto-detects the visitor's browser language and redirects to the matching subfolder. Falls back to English.

## Publishing on GitHub Pages

1. Commit & push this repository.
2. On GitHub: **Settings → Pages → Source: Deploy from a branch → Branch: `main` / Folder: `/docs`**.
3. The site will be live at `https://<user>.github.io/<repo>/`.

For a custom domain, add a `CNAME` file next to `index.html` with the domain name, and configure your DNS (CNAME to `<user>.github.io`).

## Files

```
docs/
├── README.md          ← this file
├── index.html         ← language auto-detect + chooser fallback
├── style.css          ← shared styles (light + dark via prefers-color-scheme)
├── screenshots/       ← add marketing screenshots here
└── <lang>/index.html  ← localised landing page per language
```

## Updating copy

The pages are generated from `/tmp/gen_landing.py` (kept in this repo under `docs/build/` if you want to regenerate — or copy it into the repo). Edit the per-language dicts there and rerun to overwrite the `<lang>/index.html` files.

## Adding screenshots

Drop PNG files inside `docs/screenshots/` (suggested 1290×2796 for iPhone 16 Pro Max) and reference them from the landing pages under the `.device-wrapper` block.

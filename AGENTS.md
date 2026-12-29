# AGENTS.md

Static, config-driven landing page template (`gatralaya.github.io`). No frontend framework: plain HTML + Tailwind v4 CLI, deployed as-is to GitHub Pages.

## Golden rule: no hardcoded content

All user-facing text, identity, language codes, and content lists live in JSON. **Never** put display copy, fallback copy objects, handles, avatar URLs, or literal `'id'`/`'en'` branches in HTML or JavaScript.

File ownership and config schema are documented in the skill `gatralaya-static-landing`.

## Layout system

Shared visual language: light/dark theme, minimalist, compact, monochrome zinc. One shared shell on the landing page. Palette: zinc only (plus the decorative backdrop and red-400 errors). No thick borders, filled card backgrounds, or extra shadows.

## Editing rules

- Edit source files under `src/`, `scripts/`, and JSON files. **Never hand-edit generated files** (`index.html`, `dist/output.css`).
- New UI strings must be added to `site.json` in **every** configured language and read from `siteConfig[lang]`. Do not add fallback copy objects in JS.
- Language switching uses `siteConfig.languages` cyclically. Do not introduce `lang === 'en' ? ... : ...` copy branches.

## Common tasks

- **Change copy / identity / SEO text:** edit `site.json` only.
- **Add a feature:** append `{ title, description }` to the `features` array in both languages in `site.json`.
- **Add a section:** follow the layout system and update `src/index.html`.

## Verify before finishing

Run `npm run build`.

## Deployment

Push to `main` triggers GitHub Pages deploy. See `.github/workflows/static.yml`.
---
name: gatralaya-static-landing
description: Add or update bilingual (ID/EN) copy, identity, features, or layout/UI in this config-driven static landing page while reusing the existing layout and hardcoding no strings
---

# gatralaya-static-landing

Use this skill when editing text, identity, SEO metadata, features, or layout/UI in `gatralaya.github.io`.

## File ownership

| File | Owns |
|---|---|
| `site.json` | Config, icons, identity, and per-language copy |
| `src/index.html` | Landing page template (never edit generated `index.html`) |
| `dist/output.css` | Generated stylesheet (never hand-edit) |

## Config schema

### `site.json`

Top-level: `baseUrl`, `ogImage`, `siteName`, `languages` (array, e.g. `["id","en"]`), `locales`, `icons`, `identity`.

Per-language copy keys: `title`, `seoTitle`, `subtitle`, `description`, `keywords`, `back`, `themeToggle`, `sections` (`features`, `cta`), `features` (array of `{ title, description }`), `cta` (`title`, `description`, `button`, `url`), `footer`, `errors`.

## Layout system

Light/dark theme, minimalist, compact, monochrome zinc. Shell:

```html
<html lang="..." class="dark">
<body class="min-h-screen bg-white text-zinc-900 antialiased dark:bg-zinc-950 dark:text-zinc-200">
<main class="relative mx-auto max-w-2xl px-5 py-10 sm:px-6 sm:py-14">
```

## Workflow

### Change copy or identity

Edit `site.json` only.

### Add a feature

Append `{ "title", "description" }` to `features` in both languages in `site.json`.

### Verify

Run `npm run build`.
# AGENTS.md – instructions for AI coding agents

## Scope
Personal trilingual (Kazakh, Russian, English) website of Uldana, a 3rd-year KBTU student (SITE, Information Systems). Static site for InfinityFree free hosting. Requirements: `docs/01_requirements.md` (FR-01..FR-25, NFR-01..NFR-08, AC-01..AC-11). Privacy rules: `docs/02_content_privacy.md`. Design: `docs/03_design.md`.

## Repository map
- `site/` – everything that is uploaded to InfinityFree `htdocs/`
  - `*.html` – one file per page; text comes only from `data-i18n` keys
  - `css/style.css` – all styles (mobile first; light and dark theme via `[data-theme]`)
  - `fonts/` – self-hosted Lora headings (OFL licence)
  - `img/` – original SVG illustrations and ornaments, the author's photo
  - `js/layout.js` – shared header, navigation, language buttons, footer
  - `js/i18n.js` – language detection, switching, rendering
  - `js/theme.js` – sets light/dark theme before the page paints (loaded in `<head>`)
  - `js/reveal.js` – scroll animation, off for reduced motion
  - `js/fun.js` – fun-facts sphere on Home
  - `js/contact.js` – contact form: validate, copy, open Telegram (no server)
  - `js/fx.js` – snow, scroll progress bar, 3D card tilt (decorative, off for reduced motion)
  - `js/tools.js` – site search, back-to-top, skills, certificates gallery (hidden while empty), CV links, visit counter
  - `js/music.js` + `audio/winter-lights.mp3` – original background music "Winter Lights" (made by `docs/music_gen.py`), starts only after the first interaction, ♪ button turns it off
  - `js/nav.js` – internal links swap `<main>` without reload (music keeps playing); scripts redo page work on the `page:load` event – any new page script must listen to it
  - `counter.php` + `data/count.txt` – anonymous visit count, stores only a number (`data/.htaccess` denies access)
  - `cv/Uldana_CV_{kk,ru,en}.pdf` – one-page CV per language
  - `js/lang/kk.js`, `ru.js`, `en.js` – dictionaries, identical keys
  - `.htaccess` – HTTPS redirect, 404 page, UTF-8, security headers
- `docs/` – report sources, Mermaid diagrams (`docs/diagrams/*.mmd`), AI evidence
- `tests/check_i18n.js` – checks that all three dictionaries have the same keys and every key used in HTML exists
- `tests/e2e.js` – 24 browser tests (Puppeteer + axe-core), results in `docs/test-evidence/`

## Commands
- Run locally: `cd site && python3 -m http.server 8000`, open http://localhost:8000
- Check translations: `node tests/check_i18n.js`
- Browser tests (server running on port 8765): `node tests/e2e.js`
- Render diagrams: `npx @mermaid-js/mermaid-cli -i docs/diagrams/sitemap.mmd -o docs/diagrams/sitemap.png`

## Conventions
- Semantic HTML (`header`, `nav`, `main`, `footer`, one `h1` per page), 2-space indentation.
- Never put visible text directly in HTML; add a key to all three dictionaries.
- Insert text with `textContent` only. No `innerHTML` with dictionary data.
- No frameworks, no build step, no third-party scripts, no analytics, no cookies.
- Every animation must stop under `prefers-reduced-motion`; content must stay visible without JavaScript.
- New colours must pass WCAG AA contrast in both light and dark theme (T-13).
- Keys: `area.item` in lower case, e.g. `edu.title`.

## Never publish
Phone number, home address, email, grades, GPA, UNT scores, ID numbers, documents, names or photos of tutored students, RentLook customers or real prices (the demo prototype screenshot with sample prices is allowed). Do not invent achievements or skills.

## Acceptance criteria (definition of done)
A change is done when AC-01..AC-11 in `docs/01_requirements.md` still pass, `node tests/check_i18n.js` reports no errors, `node tests/e2e.js` passes, and the page works at 360 px and 1440 px widths.

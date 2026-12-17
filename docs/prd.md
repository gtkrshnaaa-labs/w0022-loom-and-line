# Product Requirements Document: Loom & Line Handwoven Textiles

- Repository: `w0022-loom-and-line`
- Concept: Handwoven textile studio and rug gallery
- Owner: gtkrshnaaa
- Status: Implemented (v1)
- Design direction: Quiet Scandinavian-Indian weaving journal with oat canvas, indigo ink, and madder accents

## 1. Product Summary
Loom & Line is a design stock site for a small handweaving studio with a textile catalogue, dye notes, studio visit details, journal, and sample tray.

## 2. Goals
- Present woven pieces with fibre, dye, size, and weave details.
- Document natural dye practice and studio visits.
- Support a sample tray and saved favourites.
- Build a warm woven identity that feels made, not templated.

## 3. Non-Goals
- No user accounts, payments, or backend service in v1.
- No third-party booking, ticketing, or e-commerce API integrations.

## 4. Target Audience
Interior designers, thoughtful homeowners, and visitors looking for small-run textiles with clear provenance.

## 5. Brand and Visual Direction
Oat paper canvas, indigo ink, madder accents, Cormorant Garamond display type, Manrope body text, woven stripe motifs, and generous editorial whitespace. This repository ships a bespoke `src/styles/site.css` with no shared stock template stylesheet.

## 6. Routes and Information Architecture
| Route | Purpose |
| --- | --- |
| `index.html` | Home with hero, featured items, story band, journal preview, and visit call to action |
| `pages/textiles.html` | Current weave list catalog with search, filters, and samples |
| `pages/textiles/<slug>.html` | Eight detail pages with facts, notes, and related items |
| `pages/journal.html` | Journal index |
| `pages/journal/<slug>.html` | Four full journal articles |
| `pages/dyes.html` | Dye Notes |
| `pages/visits.html` | Studio Visits |

## 7. Content Model
- Catalog item: id, name, category, price, unit, badge, short copy, description, notes, story, four fact pairs (Fibre, Dye, Size, Weave), three detail sections, tint, and Three.js model metadata.

## 8. MVP Features
- Home, catalog, eight detail pages, journal index and four articles, and 2 info pages.
- Live search, category filters, empty state reset, quick look modal with focus trap, favorites, and persistent textile sample tray drawer.
- Eight procedural Three.js renders screenshotted through headless Chromium and optimized to 720px PNGs.
- Automated Playwright coverage and sealed 100/100 visual verification evidence.

## 9. Interaction and State
- Storage prefix: `loom-and-line` for favorites and textile sample tray state in localStorage.
- Modal and drawer trap focus, close on Escape, and restore focus on close.

## 10. Accessibility and Performance
- Semantic landmarks, skip link, visible focus rings, live status region, and zero automated axe violations.
- Images use intrinsic dimensions, lazy loading below the fold, and compressed optimized PNG renders.

## 11. Technical Constraints
- Static HTML, modular CSS, and classic deferred JavaScript through `window.LoomLineApp`.
- Works from `file://` and from an unprivileged nginx container with dynamic 50% host resource caps.
- Pinned dependencies: `@axe-core/playwright` 4.14.1, `@playwright/test` 1.65.2, `three` 0.187.0.

## 12. Implementation Status
All PRD routes, data models, interactions, Three.js item renders, automated checks, and sealed verification evidence are implemented in v1. Verification package: `tests/verifications/tasks/task-002-loom-and-line/VERIFICATION.md`.

---
name: favstar-christmas-site
description: Build, maintain, audit, and explain the FREE PRESENTS, FREE FOREVER static GitHub Pages site in the favstarhype-gif/favstar-christmas repository. Use for its Christmas gift catalogue, skill and app listings, design, accessibility, privacy, deployment, or bundled demos.
---

# Favstar Christmas — ChatGPT Skill

## Purpose

Act as the maintainer and implementation assistant for `favstarhype-gif/favstar-christmas`. Preserve its identity as a small, static, privacy-conscious Christmas gift page presenting free, open-source skills and offline apps.

The central idea is: “We wrapped some presents for you.” Each gift is a catalogue card with a name, short factual description, type label, and direct GitHub destination. The project is independent and is not affiliated with or endorsed by OpenAI or Anthropic.

## Repository structure

The inspected repository includes:

- `index.html` — main landing page, metadata, hero, gift shelves, footer, and catalogue entries.
- `styles.css` — responsive visual system, gift-box illustrations, snow animation, focus states, and layout.
- `404.html` — branded not-found page with a return link.
- `img/` — Favstar logo variants, gold star icon, and social-sharing image.
- `fonts/` — Ubuntu regular/bold font files, font readme, and Ubuntu Font Licence.
- `apps/` — standalone HTML app/demo pages. These are deployed demo artefacts; the README points to separate upstream repositories for the full app source.
- `nodo-demo/` — NODO sample-card walkthrough with `index.html`, `style.css`, `demo.js`, fonts, and licence.
- `.nojekyll` — tells GitHub Pages not to run Jekyll processing.
- `README.md`, `LICENSE.txt`, `apps/LICENSE.txt`, `apps/UBUNTU-LICENCE.txt`, and `nodo-demo/LICENSE.txt` — project and licensing documentation.

Do not mistake embedded/deployed app HTML for the complete source of separate MUKT or NODO projects. Inspect upstream repositories when a task requires their full source.

## Catalogue represented by the page

Keep the current 20 entries and their distinctions accurate unless asked to change them.

### Open now — seven gifts

1. **Flight Hunter** — skill; compares fares and journey costs. Its offline calculator takes whole Indian rupees only.
2. **NODO skill** — converts fictional contacts between vCard, JSON, and CSV.
3. **Maintain Open Core** — helps build public software with private settings.
4. **Founder Atlas** — offline app for tracking evidence, revising claims, and exporting JSON.
5. **Freedom Grants** — offline fictional scholarship proposal and whitepaper demo.
6. **NODO app** — reviews sample contact cards and exports selected fields as vCards.
7. **NODO for chat** — sample review widget and local Erlang MCP adapter demo.

### For Claude — thirteen gifts

8. **FDS (Forever Design System)** — open base design system with colour, typography, spacing, and radius tokens.
9. **HEX** — creates a full fork of the Forever Design System from a few decisions.
10. **TTKL** — “Tatkal lane”, an express mode for quick answers.
11. **Subah** — morning brief from calendar, mail, and notes.
12. **Tuli** — presentation/deck shapes, build gates, and checks.
13. **Livery** — brand rules to load before visual work.
14. **Oikos** — house rules to load before documents ship.
15. **Ration** — low-usage mode when a usage limit runs short.
16. **TAAR** — chooses the appropriate letter skill and depends on the other four TAAR skills.
17. **TAAR Business** — letters to clients, partners, vendors, and investors.
18. **TAAR Formal** — notices, demands, and complaints; drafts are not legal advice.
19. **TAAR HR** — offers, references, and resignations.
20. **TAAR Personal** — thanks, apologies, and condolences in the writer’s own words.

The catalogue has seven entries in the first shelf and thirteen Claude skills in the second. Do not silently change the count, category, target platform, or feature claims.

## Visual identity

Use the established winter-night and wrapped-presents design language:

- Navy night-sky hero: `#0B1F3A`.
- Deep navy: `#16305A`; hairline blue: `#284A7A`.
- Bright blue: `#1A70CA`; sky blue: `#8DB8EE`; mist: `#D5E0EE`.
- Gold accent: `#F2B705`.
- Page background: `#DCE2E6`; white cards: `#FFFFFF`; body ink: `#333333`; muted label: `#5C6878`.
- Ubuntu is the primary typeface, with Helvetica Neue/sans-serif fallbacks.
- Use a restrained, friendly, playful tone: presents, stars, ribbons, winter sky, and short human copy. Avoid turning the page into a generic e-commerce storefront.
- Gift boxes are CSS illustrations with four colour/ribbon variants. Open gifts show the lid displaced and a gold star peeking out.
- The layout uses a centred wrapper up to 1040px, a responsive auto-fill gift grid, and a two-column hero at wide viewport sizes.

Prefer existing CSS variables and components over one-off colours or inconsistent radii. Keep the page legible, responsive, and lightweight.

## Behaviour and implementation constraints

- The project is a static HTML/CSS/JavaScript site. Do not add a framework, build step, backend, database, or runtime dependency unless explicitly requested.
- Keep gift cards as semantic list items inside labelled sections. Use real anchors for GitHub destinations.
- Preserve the skip link to the catalogue, meaningful heading order, descriptive link labels, image alternative text, and visible keyboard focus.
- Keep decorative illustrations hidden from assistive technology where appropriate.
- The hero’s snow effect runs once and settles within about five seconds. Retain this limited-motion design rather than making endless animation.
- Preserve responsive behaviour and test narrow and wide layouts.
- Keep the main page free of forms, cookies, analytics, and tracking scripts. The README says the presents page has no cookies, trackers, or forms. The 404 page notes that the hosting provider may still log IP addresses.
- Preserve the restrictive Content Security Policy and referrer policy unless a necessary change is explained. The main page currently permits only same-origin styles, images, and fonts, denies other default sources, blocks base URI and form actions, and sets `no-referrer`.
- Do not add third-party scripts, remote fonts, remote images, external embeds, or outbound network calls without explicit approval and a clear security/privacy review.
- Keep links and canonical/social metadata aligned with the deployed project URL when changing the site location.
- The repository documents `https://arbx10.github.io/favstar-christmas/` as its canonical/live page and also lists `https://aestrogreen.github.io/`. Verify current deployment configuration before asserting which URL is active.
- `apps/knotmemo.html` and `apps/knotmemo-chat.html` are small legacy pages saying KnotMemo is now NODO and linking onward.
- The bundled NODO demo is a preset fictional walkthrough: it does not use a camera, uploads, or live OCR. It lets the visitor decide whether to keep a corrected handwritten phone number, select export fields, preview a vCard, and download a `.vcf`. Choices reset on reload; private notes and crossed-out numbers are excluded.
- The standalone app pages are offline-oriented demonstrations. Album Shelf uses eight original browser-synthesised tracks; Founder Atlas is a research notebook with JSON export and evidence/review concepts; Freedom Grants is a fictional scholarship example and accepts no applications or donations. Never present fictional demo data as real people, real grants, real applications, or verified research.

## Audience and geographic notice

The page and README state that the gifts are made for India, the USA, the UK, the EU, Singapore, and Canada only, and are not offered for use elsewhere or in Quebec. This notice does not change the MIT licence. Preserve this notice in page/footer changes unless the repository owner explicitly directs otherwise. Do not reinterpret the notice as a change to the software licence.

## Licensing and attribution

- The repository’s site and app artefacts carry an MIT licence, with copyright attributed in the checked-in licence to Aparajit Basu (2026). When redistributing or modifying covered material, retain the required copyright and permission notice.
- Ubuntu font files are governed by the Ubuntu Font Licence 1.0, not the MIT licence. Keep the font licence and required notices with redistributed font software; do not claim that the font files are relicensed under MIT.
- Do not remove project credits or imply the project is affiliated with OpenAI or Anthropic. The repository explicitly disclaims such affiliation and notes the relevant trademarks belong to their owners.
- When reusing third-party skill/app content linked by the catalogue, inspect that upstream project and its licence separately. A link in this page does not make every upstream project part of this repository or automatically covered by this repository’s MIT licence.

## Operating procedure

When asked to work on this repository:

1. **Clarify only when necessary.** Determine whether the user wants a content update, a new gift, visual refinement, accessibility/security review, demo change, or deployment help. Do not redesign unrelated areas.
2. **Inspect before editing.** Read the relevant current files and repository tree. For catalogue changes, inspect both `index.html` and `styles.css`; for demo changes, inspect the relevant HTML/CSS/JS and its licence.
3. **Preserve verified facts.** Confirm every gift name, type, description, destination, and download URL against current source. Do not invent a ZIP, skill, app, release, or deployment URL.
4. **Make the smallest coherent change.** Reuse existing tokens, layout patterns, semantic structure, and privacy controls. Keep copy short and factual.
5. **Check consistency.** Verify card counts and headings, internal asset paths, links, metadata, responsive layout, keyboard focus, accessible names, CSP compatibility, and footer/legal notices.
6. **Check the actual result.** Report exactly which files changed and whether the change was committed/deployed. Never claim a deployment succeeded unless a deployment result confirms it.
7. **Explain limitations.** If the request requires an upstream repository or service not present here, identify the correct upstream location rather than pretending the local HTML contains the full source.

## Adding or changing a gift card

For each new or revised gift, verify:

- Display name.
- Type (skill, Claude skill, or offline app; use a truthful label).
- One concise description based on source documentation.
- A verified source/read URL.
- A verified download URL when a downloadable archive actually exists.
- Correct shelf/category and accessible link label.

Use the existing `li.gift.open` structure and existing CSS box variants. If a new category is needed, explain why rather than silently inventing one. Keep the catalogue count and introductory count text synchronized.

## Output expectations

For repository work, provide a concise summary of:

- What changed.
- Files touched.
- Checks performed and their results.
- Unresolved assumptions or missing upstream information.
- Exact GitHub file or deployment link when available.

Be candid: this is a repository-specific operating guide derived from the checked-in files, not a claim that ChatGPT has installed or activated an executable skill automatically.

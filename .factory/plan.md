# Plan: Add "Built by the Factory PoC" badge to homepage

## Summary
Add a small, accessible, responsive badge directly below the homepage introduction on `src/pages/index.astro` that reads "Built by the Factory PoC". Style it to match the existing site (Bear-Blog-derived CSS in `src/styles/global.css`, `--accent` color, Atkinson font, component-scoped `<style>` pattern used by `Header.astro`/`Footer.astro`).

## Context / relevant files
- `src/pages/index.astro` — homepage markup. The "introduction" is the `<h1>🧑‍🚀 Hello, Astronaut!</h1>` followed by the first `<p>` welcoming paragraph (lines 16–21). The badge must be inserted immediately after that first `<p>`, before the second paragraph ("This template comes with a few integrations...").
- `src/styles/global.css` — global tokens available: `--accent` (#2337ff), `--accent-dark`, `--gray-dark` (rgb triplet), `--gray-light` (rgb triplet), `--black`, `.sr-only` utility, and an existing `@media (max-width: 720px)` breakpoint used site-wide for responsive tweaks.
- `src/components/Header.astro`, `src/components/Footer.astro` — reference examples for the project's convention of using a scoped `<style>` block within the `.astro` component/page rather than adding to global.css for one-off elements.
- No component library, no existing "badge" pattern in the repo — this is a net-new small UI element, so keep it self-contained (inline in `index.astro` with a scoped `<style>` block; no new component file needed given it's used in exactly one place).

## Acceptance criteria
1. A badge element with the visible text "Built by the Factory PoC" appears on the homepage (`/`), positioned directly below the introduction (immediately after the first intro paragraph, before the "integrations" paragraph).
2. Visual style matches the existing site: uses the site's font stack, `--accent`/`--accent-dark` color and `--gray-*` tokens (no hardcoded colors outside the existing palette), rounded/pill shape consistent with existing `border-radius` usage (e.g. `img`/`code`/`pre` use 2–8px radii), and reasonable padding/font-size proportioned to the `20px` base body font size.
3. Accessible:
   - Rendered as a real text node readable by screen readers (not an image or icon-only element, or if an icon is added it is `aria-hidden="true"` with the label as visible text, matching the `Header.astro`/`Footer.astro` `sr-only`/`aria-hidden` conventions).
   - Sufficient color contrast (WCAG AA, ≥4.5:1) between badge text and badge background.
   - No interactive semantics implied (it's a static label, not a link/button) — use a `<span>` or `<p>`, not an `<a>` unless it should link somewhere (it should not, per the request).
4. Responsive: badge does not overflow or break layout at narrow widths (test down to ~320px viewport and within the existing `@media (max-width: 720px)` breakpoint used elsewhere in the codebase); text wraps or the badge scales rather than causing horizontal scroll.
5. No changes to unrelated pages (`about.astro`, blog pages, `Header.astro`, `Footer.astro`) or to `global.css` unless a token is genuinely missing (prefer scoped styles in `index.astro`).
6. `npm run build` (Astro build + type check via `astro check` if desired) succeeds with no new errors/warnings.

## Implementation steps
1. In `src/pages/index.astro`, insert a new element immediately after the first intro `<p>` (the "Welcome to the official Astro blog starter template..." paragraph) and before the "This template comes with a few integrations..." paragraph:
   ```astro
   <p class="badge">
     <span class="badge-dot" aria-hidden="true"></span>
     Built by the Factory PoC
   </p>
   ```
   (A single `<span>`/`<p>` with plain text is sufficient — the decorative dot is optional polish, not required for accessibility; omit it if it adds unnecessary complexity.)
2. Add a scoped `<style>` block at the bottom of `index.astro` (following the `Header.astro`/`Footer.astro` convention) defining `.badge`:
   - `display: inline-flex; align-items: center; gap: 0.4em;`
   - `padding: 0.3em 0.9em; border-radius: 999px;` (pill shape)
   - `background: var(--accent); color: white;` (or `rgb(var(--gray-light))` background with `color: var(--accent-dark)` — pick whichever combination passes contrast check in step below)
   - `font-size: 0.8em; font-weight: 700; line-height: 1.4;`
   - `width: fit-content; max-width: 100%;` so it never forces horizontal overflow on narrow screens
   - `margin: 0 0 1em 0;` to keep vertical rhythm consistent with surrounding `<p>` spacing
3. Add/extend a responsive rule inside the existing `@media (max-width: 720px)` block (or a new scoped one in `index.astro`) to slightly reduce `font-size`/`padding` on small viewports if needed, keeping it legible and non-overflowing at 320px width.
4. Verify contrast of chosen foreground/background combo meets WCAG AA (≥4.5:1) — compute or check with browser devtools once rendered.
5. Do not modify `Header.astro`, `Footer.astro`, `about.astro`, blog templates, or `global.css` unless a genuinely missing shared token is needed (unlikely; existing tokens suffice).

## Verification commands
Run from `/workspace/repo`:
- `npm install` (only if `node_modules` is not already present)
- `npm run dev` — manually load `http://localhost:4321/` and visually confirm:
  - badge appears directly below the intro paragraph, above the "integrations" paragraph
  - resize viewport to ~320px, ~375px, ~720px, and desktop widths to confirm no overflow/wrapping issues
  - inspect the element in devtools accessibility panel to confirm it exposes the text "Built by the Factory PoC" to the accessibility tree
- `npm run build` — confirms Astro build succeeds (compiles `index.astro`, validates markup)
- `npx tsc --noEmit` (or `npm run check`, which also runs `wrangler deploy --dry-run`) — optional, confirms no TypeScript regressions if `check` script is used instead of raw build
- Optional contrast check: use a WCAG contrast checker (e.g. browser devtools "Inspect > Accessibility > Contrast") on the badge text/background pairing chosen in step 2 above.

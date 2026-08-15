# Plan: Homepage Badge from `PUBLIC_FACTORY_BADGE_TEXT`

## Summary

Add a small, accessible badge directly below the homepage introduction paragraph on `/` (`src/pages/index.astro`). The badge's visible text is read at build/render time from `import.meta.env.PUBLIC_FACTORY_BADGE_TEXT`. No env value is hard-coded anywhere in source or in this plan.

Note: `.env` already defines `PUBLIC_FACTORY_BADGE_TEXT` (confirmed the key exists; its value was intentionally not inspected or copied here, per the sensitive-values rule). No `.dev.vars` file exists in the repo. `.env` is already git-ignored (`.gitignore` has a blanket `.env*` rule with an `!.env.example` exception), so no env-file handling changes are needed.

## Background / codebase facts

- Framework: Astro 5 (`astro.config.mjs`) with the Cloudflare adapter (`@astrojs/cloudflare`, `platformProxy.enabled: true`).
- The homepage lives at `src/pages/index.astro`. The "introduction" is the first `<p>` inside `<main>` (lines 17–21), which welcomes the visitor to the Astro blog starter template — the badge goes immediately after this paragraph, before the second `<p>`.
- `import.meta.env.<VAR>` is already used elsewhere in the codebase (`src/components/HeaderLink.astro:7` uses `import.meta.env.BASE_URL`), confirming Vite/Astro env access works without extra config. Vite/Astro loads `.env` from the project root automatically for both `astro dev` and `astro build`; `PUBLIC_`-prefixed vars are safe to expose client-side by design (Astro's convention), so inlining this value into the rendered HTML is expected and intentional — it is a public, visible badge, not a secret.
- Visual language to match (from `src/styles/global.css` and `src/components/Header.astro`):
  - CSS custom properties: `--accent: #2337ff`, `--accent-dark: #000d8a`, `--black: 15, 18, 25`, `--gray: 96, 115, 159`, `--gray-light: 229, 233, 240`, `--gray-dark: 34, 41, 57`, `--box-shadow`.
  - Base font: `"Atkinson", sans-serif`; body font-size 20px (18px under the `@media (max-width: 720px)` breakpoint already used site-wide).
  - Rounded corners are used elsewhere at `border-radius: 8px` (images, `pre`); a smaller pill radius is appropriate for a badge.
  - `.sr-only` utility class already exists in `global.css` for visually-hidden but screen-reader-accessible text, useful if the badge needs a non-visual label/prefix (e.g., "Status:" before the visible text) without duplicating hard-coded copy as the *visible* text.
  - `main` is constrained to `width: 720px; max-width: calc(100% - 2em)` and is already responsive; the badge must not force horizontal overflow at narrow widths (long env values should wrap or truncate gracefully, not break layout).

## Acceptance criteria

1. A badge element is rendered directly below the introduction paragraph on the homepage (`/`), before the "This template comes with a few integrations…" paragraph.
2. The badge's visible text is exactly the runtime value of `import.meta.env.PUBLIC_FACTORY_BADGE_TEXT` — no literal/hard-coded string is used as the visible text anywhere in the diff.
3. If `PUBLIC_FACTORY_BADGE_TEXT` is unset or an empty string, the badge does not render as an empty/broken pill (e.g., conditionally render only when the trimmed value is non-empty). This avoids shipping a visibly broken element while still satisfying "text must come from the env var, not hard-coded."
4. Visual style matches the existing design system: uses the site's existing CSS custom properties (`--accent`, `--gray-light`, `--black`, `--box-shadow`, etc.) and font stack rather than introducing new colors/fonts.
5. The badge is responsive: no horizontal overflow or clipped text at narrow viewport widths (test at ≤720px and ≤375px); long values wrap rather than break the layout.
6. The badge is accessible:
   - Rendered as real text (not a background-image or canvas), so it's readable by screen readers and selectable.
   - Sufficient color contrast (≥ 4.5:1 for normal-size text) between text and background.
   - Not conveyed by color alone; no meaning is lost if color is stripped.
   - No interactive semantics (no `<button>`/`<a>` role) unless the badge is actually interactive — it isn't, so a `<span>`/`<p>` with plain text is correct; avoid ARIA roles that aren't warranted (e.g., don't force `role="status"` unless the badge communicates a live update).
7. No other page/route is modified; the badge only appears on the homepage.
8. `.env` / `.dev.vars` are not modified, not committed, and their contents are not printed or copied into any tracked file (including this plan).
9. `npm run build` succeeds and the built homepage HTML contains the badge markup with the env value inlined (confirming the value flows through at build time via Astro/Vite's static env inlining for `PUBLIC_`-prefixed vars).

## Likely files touched

- `src/pages/index.astro` — add the badge markup (right after the intro `<p>`) and a scoped `<style>` block for its appearance. This is expected to be the only file that needs changes.

No changes anticipated to `src/styles/global.css`, `src/consts.ts`, `src/env.d.ts`, `astro.config.mjs`, `wrangler.json`, or any env file.

## Implementation steps

1. In `src/pages/index.astro`, in the frontmatter, read the env var once:
   ```astro
   const badgeText = import.meta.env.PUBLIC_FACTORY_BADGE_TEXT;
   ```
2. Immediately after the first `<p>` (the intro paragraph, currently ending `...a personal website, blog, or portfolio with Astro.</p>`) and before the second `<p>`, conditionally render the badge:
   ```astro
   {badgeText && (
     <p class="badge">{badgeText}</p>
   )}
   ```
   (Use a `<p>` or `<span>` — whichever reads better once written; avoid a heading-level element since this isn't a section title.)
3. Add a scoped `<style>` block in the same file (Astro scopes `<style>` per-component automatically) styling `.badge` as a small pill:
   - `display: inline-block` (or `inline-flex`) so it hugs its content rather than stretching full-width.
   - Background/text colors drawn from existing custom properties (e.g., `background: var(--accent); color: #fff;`), or a lighter treatment (`background: rgb(var(--gray-light)); color: rgb(var(--black)); border: 1px solid var(--accent);`) — pick whichever matches the site's existing accent usage most naturally; verify contrast either way.
   - `border-radius` around `999px`/`1em` for a pill shape (distinct from the `8px` used for images/code blocks elsewhere, since this is a badge not a content block).
   - `font-size` smaller than body text (e.g., `0.85em`) but no smaller than ~14px equivalent, per accessibility criterion 6.
   - `padding` e.g. `0.25em 0.75em`.
   - `max-width: 100%`, `overflow-wrap: break-word` (or `word-break: break-word`) so long values wrap instead of overflowing on narrow screens.
   - No changes needed to the `@media (max-width: 720px)` block in `global.css`; if narrow-viewport spacing needs adjustment, add a scoped media query inside `index.astro`'s own `<style>` instead of touching the shared stylesheet.
4. Do not add any fallback/placeholder literal text as the *visible* badge text — the empty-value case is handled purely by not rendering the element (step 2's conditional), not by substituting a hard-coded string.
5. Do not touch `.env`, create a `.env.example`, or reference the variable's value anywhere outside `import.meta.env.PUBLIC_FACTORY_BADGE_TEXT` in the component.

## Verification commands

Run from the repo root (`/workspace/repo`):

1. Install deps if needed: `npm install`
2. Type-check the project (fast, no network/auth required): `npx tsc --noEmit`
3. Build (verifies the env var is picked up and inlined at build time, and that the page compiles): `npm run build`
4. Confirm the badge markup made it into the built homepage output (structural check only — do not paste this output into any tracked file or commit message):
   `grep -n 'class="badge"' dist/index.html || grep -rln 'class="badge"' dist/`
5. Manual visual/accessibility check with a local dev server:
   - `npm run dev`
   - Open the homepage in a browser; confirm the badge appears directly below the intro paragraph, matches the site's visual style, and reads correctly.
   - Resize the viewport down to ≤375px width (or use browser responsive/device mode) and confirm the badge wraps/resizes without causing horizontal scroll or clipped text.
   - Use browser dev tools (or axe/Lighthouse accessibility audit) to spot-check color contrast on the badge.
6. Confirm no env files were modified or staged: `git status --porcelain` should not list `.env` or any `.dev.vars*` file; `git diff --stat` should show only `src/pages/index.astro` changed.

## Explicitly out of scope

- Modifying `.env`, `.dev.vars`, or any other environment file.
- Hard-coding the badge's visible text as a fallback or default.
- Adding the badge to any page other than the homepage.
- Introducing new dependencies, fonts, or color tokens not already present in `src/styles/global.css`.

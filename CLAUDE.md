# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

Uses `pnpm` and the Node version pinned in `.nvmrc` (run `nvm use`).

- **Dev server**: `pnpm run dev` (serves on http://localhost:5173; add `-- --open` to open a browser)
- **Build / preview**: `pnpm run build`, `pnpm run preview`
- **Format**: `pnpm run format` (Prettier: tabs, single quotes, no trailing commas, width 100)
- **Lint**: `pnpm run lint` (Prettier check + ESLint)
- **Type-check**: `pnpm run check` (svelte-kit sync + svelte-check)
- **Unit tests (watch)**: `pnpm run test:unit`
- **Unit tests (single run)**: `pnpm run test`
- **Single test file**: `pnpm vitest run src/demo.spec.ts`; by name: `pnpm vitest run -t "sum test"` (`-t` is a regex, so escape characters like `+`)
- **Translations**: `pnpm run i18n:pull` / `pnpm run i18n:push` (Tolgee CLI, configured in `.tolgeerc`)

Vitest only picks up `src/**/*.{test,spec}.{js,ts}`. `test-pw.js` / `test-pw2.js` in the root are ad-hoc Playwright scripts run with `node` against a running dev server; they are not part of the test suite.

## Architecture

SvelteKit + Svelte 5 (runes only: `$state`, `$derived`, `$effect`, `$props`, `{@render children()}` — don't use legacy `let x; $: ...` reactivity or `export let`). Bulma 1.x for styling, Tolgee for i18n.

### Layout and shell
- `src/routes/+layout.svelte` imports `bulma/css/bulma.css` and `src/app.css`, creates the Tolgee instance, wraps everything in `<TolgeeProvider>`, renders `<Navbar>`, and keeps `<html lang>` in sync with the current Tolgee language.
- `src/app.css` pulls in FontAwesome (`@fortawesome/fontawesome-free`) and Roboto (`@fontsource/roboto`) and overrides Bulma CSS variables (`--bulma-family-*`). Theme tweaks should be done via Bulma CSS variables here.
- `src/lib/components/Navbar.svelte` is the Bulma navbar (burger on the left, mobile menu rendered as an overlay with a backdrop) and hosts `LanguageSwitcher.svelte`. New top-level pages need a link added here.
- Pages follow the pattern `<section class="section"><div class="container ...">`.

### i18n (Tolgee)
- `src/lib/i18n/index.ts` exports `createTolgee()`, `availableLanguages`, and `defaultLanguage`. Translations are bundled as static data from `src/lib/i18n/<lang>.json` (lazy-imported); `VITE_TOLGEE_API_URL` / `VITE_TOLGEE_API_KEY` (see `.env.example`) optionally enable the Tolgee API and in-context DevTools. The selected language is detected from the browser and persisted via `LanguageDetector` + `LanguageStorage`.
- In components use `const { t } = getTranslate()` and `$t('key', 'Default text')` (always pass the default). Keys are flat dotted strings (`home.heading`, `button.ok`). Parameters use `FormatSimple` (`{name}` placeholders).
- When adding a key, add it to every language JSON file. Adding a language requires updating `availableLanguages`, the `staticData` map in `index.ts`, and adding the JSON file; `LanguageSwitcher` derives display names automatically via `Intl.DisplayNames`.
- Currently only the home page is translated; the About/Configuration pages and navbar labels are hardcoded English.

### Server and offline
- `src/routes/api/random/+server.ts` is a demo `GET` endpoint (returns `{ random }` after an artificial delay), used by the home page's "Random" button.
- `src/service-worker.ts` precaches all build output and `static/` files (cache keyed by build `version`) and uses network-first with cache fallback for other GET requests. Keep this in mind when debugging stale assets.

### Deployment
- `svelte.config.js` uses `@sveltejs/adapter-auto`; `netlify.toml` builds with `pnpm run build` and publishes `build/`.
- `.github/workflows/deploy-to-ionos.yaml` is a leftover IONOS Deploy Now workflow (only triggered via `workflow_dispatch`); the rest of the IONOS workflows were removed.

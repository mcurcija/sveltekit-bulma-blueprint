# SvelteKit Bulma Blueprint

A starter template for SvelteKit (Svelte 5) with [Bulma](https://bulma.io) styling and [Tolgee](https://tolgee.io) internationalization, scaffolded with [`sv`](https://github.com/sveltejs/cli).

## Prerequisites

This project uses `.nvmrc` to ensure the correct Node.js version is used.
It also uses `pnpm` for package management.

```bash
# use the correct node version
nvm use

# install pnpm if you haven't already
npm install -g pnpm
```

## Developing

Once you've installed dependencies with `pnpm install`, start a development server:

```bash
pnpm run dev

# or start the server and open the app in a new browser tab
pnpm run dev -- --open
```

## Code quality and tests

```bash
pnpm run format   # format with Prettier
pnpm run lint     # Prettier check + ESLint
pnpm run check    # type-check with svelte-check
pnpm run test     # run unit tests once (Vitest)
pnpm run test:unit  # run unit tests in watch mode
```

## Translations

Translations live in `src/lib/i18n/<language>.json` (currently `en` and `de`) and are bundled with the app, so no Tolgee account is needed to run it.

To use the Tolgee platform (in-context editing, syncing translations), copy `.env.example` to `.env` and set `VITE_TOLGEE_API_KEY`. To sync with the CLI, set `projectId` in `.tolgeerc`, authenticate with `pnpm exec tolgee login <api-key>`, then use:

```bash
pnpm run i18n:pull  # download translations into src/lib/i18n
pnpm run i18n:push  # upload local translation files
```

To add a language, add its JSON file and register it in `availableLanguages` and `staticData` in `src/lib/i18n/index.ts`.

## Building

To create a production version of your app:

```bash
pnpm run build
```

You can preview the production build with `pnpm run preview`.

> The project uses `@sveltejs/adapter-auto`. To deploy to an environment it doesn't support, install a matching [adapter](https://svelte.dev/docs/kit/adapters) and set it in `svelte.config.js`. A `netlify.toml` is included for Netlify deployments.

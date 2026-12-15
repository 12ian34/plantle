# AGENTS.md

## Project

Plantle is a Svelte 5/Rollup plant-themed Wordle clone deployed to Netlify. The frontend lives in `src/`, Netlify functions live in `netlify/functions/`, and static assets live in `public/`.

## Commands

- `npm install` installs dependencies.
- `npm ci` installs the exact dependency versions in `package-lock.json` for reproducible verification.
- `npm run dev` starts the Rollup watcher and local static server.
- `npm run build` creates the production bundle in `public/build/`.
- `npm test` runs the Vitest game-logic tests.
- `npm audit` should report zero known vulnerabilities.

## Notes

- Daily word selection happens in the Netlify `getWord` function using Supabase.
- Local game state and stats are stored in `localStorage`.
- Keep dependency updates narrow and verify with `npm audit`, `npm test`, and `npm run build`.
- Check GitHub Dependabot alerts as well as `npm audit`; alerts clear after the patched lockfile reaches the default branch and GitHub rescans it.
- Do not print or commit `.env` values.

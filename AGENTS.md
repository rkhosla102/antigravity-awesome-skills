# AGENTS.md

## Cursor Cloud specific instructions

This repo (`antigravity-awesome-skills`) is a monorepo with three parts:

- **`apps/web-app/`** — the primary interactive app: a React 19 + Vite 7 SPA catalog/search UI for the skills. This is what you run to demo the product. It loads `public/skills.json` (a copy of the repo's `skills_index.json`) and uses Supabase only for an optional community "stars" feature (a public URL/anon key is baked in, so no secret is required to run it).
- **`tools/scripts/`** — Node + Python (`pyyaml` only) maintainer/build scripts: validate skills, generate `skills_index.json`/`CATALOG.md`, update README, build the catalog. Run via `npm run <script>` (see root `package.json`).
- **`tools/bin/install.js`** — the published CLI installer (`npx antigravity-awesome-skills`); one-shot, no server.

`data/` and the repo-root generated JSONs are build artifacts. Per CI (`.github/workflows/ci.yml`), **PRs must stay source-only** — do not commit regenerated files (`skills_index.json`, `CATALOG.md`, `data/*`, `apps/web-app/public/skills.json*`, `apps/web-app/public/sitemap.xml`). `apps/web-app/public/skills.json` and `public/skills/` are gitignored; `app:setup` regenerates them.

### Node version (important gotcha)
The default `node` on the PATH (`/exec-daemon/node`) is **v22.14.0**, which is too old for one tooling test: `tools/scripts/tests/jetski_gemini_loader.test.cjs` imports a `.ts` file directly and needs Node's default TypeScript type-stripping (**Node ≥ 22.18 / 24**, which is what CI's `lts/*` uses). An nvm-managed **Node 24** is installed and made the default, and `~/.bashrc` prepends it ahead of `/exec-daemon/node`, so fresh shells use Node 24. If a command unexpectedly uses Node 22.14, run it through a login shell (e.g. `bash -lc '...'`) or prefix `export PATH="$HOME/.nvm/versions/node/v24.18.0/bin:$PATH"`. The web app (dev/build/test) works on either Node version.

### Running the web app (primary product)
- Dev server: `npm run app:dev` (from repo root) — runs `app:setup` (copies skills data into `public/`) then `vite` on `http://localhost:5173/`. Running `vite` directly in `apps/web-app/` without `app:setup` first will leave the catalog empty.
- Build: `npm run app:build`; preview: `npm run app:preview`.
- Tests: `cd apps/web-app && npm test` (vitest; 69 tests).

### Lint caveat (web app)
`cd apps/web-app && npm run lint` currently **fails** on every `.ts`/`.tsx` file with "Parsing error". This is a pre-existing repo issue, not an environment problem: `eslint.config.js` only configures the JS parser for `**/*.{js,jsx}` and `typescript-eslint` is not a dependency, yet the `lint` script runs `eslint . --ext ts,tsx`. The web-app lint is not part of CI. Do not "fix" this as part of unrelated work.

### Tooling tests / validation
- Validate skills: `npm run validate` (warnings about missing `## When to Use` are non-fatal; ends with "All skills passed validation!").
- Test suite: `npm test` runs the local Node + Python suite (passes). Setting `ENABLE_NETWORK_TESTS=1` (as CI does) additionally clones external repos; those network tests can report a non-zero "verdict" due to **upstream** Microsoft-repo name collisions, which is outside this repo's control.
- Other useful scripts: `npm run security:docs`, `npm run catalog`, `npm run chain`.

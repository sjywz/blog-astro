# AGENTS.md

## Cursor Cloud specific instructions

This is a static Astro blog (Chinese content) with Preact integration. No backend, database, or external services required.

### Quick reference

| Task | Command |
|------|---------|
| Install deps | `pnpm install` |
| Dev server | `pnpm dev` (port 4321) |
| Build | `pnpm build` |
| Preview build | `pnpm preview` |
| Type check | `npx astro check` |

### Caveats

- `@astrojs/check` and `typescript` are dev dependencies needed for `astro check`. They are listed in `package.json`; `pnpm install` installs them.
- pnpm may warn about ignored build scripts (esbuild, sharp, @parcel/watcher). The site builds and runs fine without them; do **not** run `pnpm approve-builds` (interactive).
- There is 1 pre-existing type error in `src/pages/api/[id].json.ts` (TS2538). This is in the original repo and does not block build or dev.
- The `ViewTransitions` import in `src/layouts/BaseLayout.astro` triggers a deprecation warning during `astro check`; it still works at runtime.

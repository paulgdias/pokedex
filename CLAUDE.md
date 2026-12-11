# Pokedex

React 19 Pokédex practice app (a testbed for libraries and patterns). Client-side only; all data comes from the PokeAPI GraphQL endpoint (`https://graphql.pokeapi.co/v1beta2`). Official artwork is loaded from GitHub's CDN (`https://raw.githubusercontent.com/`).

Path-scoped rules (loaded only when working on matching files): [`.claude/rules/components.md`](.claude/rules/components.md) (`src/components/**`), [`.claude/rules/utils.md`](.claude/rules/utils.md) (`src/utils/**`), [`.claude/rules/api-proxy.md`](.claude/rules/api-proxy.md) (`api/**`, `src/api/**`).

## Commands

- `npm run dev`: rspack dev server on port 3000 (also type-checks via `TsCheckerRspackPlugin`). `npm run dev:proxy` is the same with `POKEAPI_PROXY=1`: PokeAPI requests go through the local caching proxy in `api/` (run it with `npm run api`, port 3001) instead of `graphql.pokeapi.co`; see Data flow.
- `npm run build`: production build to `dist/` (gitignored). `npm start` serves the production build with `Cache-Control: immutable` (1 year) on content-hashed `.js`/`.css` and `no-cache` on everything else (`devServer.headers` in `rspack.config.ts`, production mode only); a real host must do the same or Lighthouse flags "Use efficient cache lifetimes".
- `npm run type-check`: `tsc --noEmit`
- `npm run biome:lint` / `npm run biome:lint:fix`: Biome linter over the whole repo. Biome honors `.gitignore` (`vcs.useIgnoreFile`), so build output, coverage and reports are skipped; `e2e/`, `.storybook/` and the root configs are covered.
- `npm run biome:format`: Biome formatter over the whole repo (one Biome config). Style: 4 spaces for code, 2 for JSON (`.editorconfig`), double quotes, semicolons, width 80, ES5 trailing commas.
- `npm run biome:check:fix`: Biome linter, formatter, and organize-imports with safe auto-fixes over the whole repo. The Biome `a11y` rules are enabled; where a rule cannot apply (roving/`aria-activedescendant` options, virtualized rows), suppress it inline with `biome-ignore` and a reason.
- `npm test`: `vitest run` (all tests plus every story as a test). `npm run test:coverage`: same with v8 coverage over `src/components` and `src/utils`, failing under 90% for statements, branches, functions and lines. `npm run storybook`: Storybook on port 6006, with `@storybook/addon-docs` used only as the MDX engine (no autodocs): each component has a hand-written `Name.mdx` docs page beside it, and the intro page is `.storybook/Introduction.mdx`.
- `npm run verify`: `biome ci` (`npm run biome:check`), type-check, production build and `test:coverage`, in that order. `npm run verify:full` adds the Playwright e2e tests.

## Stack

React 19, react-router 7 (data router), TanStack Query 5 (cache persisted to IndexedDB, 1 day), Tailwind 4, react-aria-components, lucide-react, sonner (toasts), react-virtualized, react-error-boundary, Rspack, Biome.

Tailwind theme tokens live in the `@theme` block of `src/styles/index.css`. `tailwind.config.ts` is not where the theme is defined.

## Path aliases

`@api`, `@components`, `@styles`, `@customTypes` (-> `src/types`), `@utils`. They are declared once, in `paths` in `tsconfig.json`. Rspack reads that file (`resolve.tsConfig`), and Vitest and Storybook get theirs through `tsconfigAliases.cjs`, so adding an alias needs only a `tsconfig.json` edit.

## Data flow

`src/index.tsx` (providers) -> `createAppRouter` in `src/utils/routes.tsx` -> route loaders call `queryClient.ensureQueryData(pokedexQueryOptions)` (`src/api/pokedex.ts`; the shared `pokedexLoader` lives in `src/utils/pokedexLoader.ts`) -> `convertToPokemonDetailsArray` + `withEvolutions` (`src/utils/pokemon.ts`) -> pages read `useLoaderData`.

- The whole dex is fetched once; search, filter, and sort all run client-side in memory.
- Route ids `"pokedex"` and `"pokemon"` matter: `Nav` reads them with `useRouteLoaderData`.
- Pages other than Home are code-split with React Router's `lazy` in `src/utils/routes.tsx` (`dataRoute` takes `() => import("../pages/X")`). The loader is passed statically, so data fetching runs in parallel with the page chunk. Import `react-virtualized` by deep path (`react-virtualized/dist/es/Grid`), not the barrel, which bundles the whole library; the sonner `Toaster` is lazy-loaded in `Layout`. `rspack.config.ts` splits `framework` (react, react-dom, react-router) into its own chunk and sets a size budget (`performance`); keep the entry under it.
- `/pokedex`, `/pokedex/:pokemon`, `/compare` and `/party` (Party Analyzer) share the same loader. `/types` (type chart) needs no dex data and has no loader.
- Sprite preconnections: `Pokedex.tsx` and `Pokemon.tsx` preconnect to `https://graphql.pokeapi.co` and `https://raw.githubusercontent.com/` (harmless when the proxy is on).
- Optional local proxy (`api/src/pokeapiProxy.js`, Express, mounted at `/pokeapi`): `npm run dev:proxy` routes PokeAPI GraphQL and sprite requests through a disk-caching proxy. It is a build-time switch (`__POKEAPI_PROXY__`); proxied query keys get a trailing `"proxy"`. Vitest, Storybook and e2e never define the flag. Full details in [`.claude/rules/api-proxy.md`](.claude/rules/api-proxy.md) (loaded when working in `api/**` or `src/api/**`).
- The dex query also carries base stats (`stats`, six numbers plus `statTotal` on `PokemonDetails`), evolution methods (`specs.evolution_methods`), `is_default` and the species id. `src/utils/evolution.ts` turns the evolution data into the lanes `EvolutionChain` renders. The dex, info and type-chart query keys include `queryHash(query)` (a hash of the query text, `src/api/pokedex.ts`), so editing a query abandons its persisted cache entry automatically; there is no version to bump. The dex JSON is ~960 KB. The React Query cache is persisted to IndexedDB (`src/utils/idbStorage.ts`, database `pokedex-cache`) rather than localStorage, so there is no ~5 MB quota; the old localStorage key is removed at startup. The router runs its loaders as soon as it is created, before `PersistQueryClientProvider` restores that cache, so `src/index.tsx` passes a `cacheRestored` promise (settled by the provider's `onSuccess`/`onError`) to `pokedexLoader`; without it a reload refetches the dex, and the fetched dex is never written back. It includes the in-game (pixel) sprite URL (`inGameSprite`), so the detail page needs no extra request for it.
- Heavier per-pokémon data is fetched lazily on the detail page with `queryOptions` factories in `src/api/pokedex.ts`: `pokemonInfoQueryOptions` (size, abilities, entries, cry, species facts), and `typeEfficacyQueryOptions` (the 18×18 type chart, fetched once and shared by the matchups section and `/types`). The detail page debounces `pokemonInfoQueryOptions` (300 ms, `Pokemon.tsx`) so skimming with ←/→ does not send a request per stop (PokeAPI answers 429 Too Many Requests when hammered). Keep large datasets (moves, encounters) lazy.
- Theme: `data-theme="light|dark"` on `<html>`, set before first paint by an inline script in `public/index.html` and managed by `src/utils/useTheme.ts` (choice stored in localStorage under `theme`). Dark colors are token overrides in `src/styles/index.css`; the sidebar tokens are the same in both themes. Use tokens (`bg-surface`, `text-ink`, `shadow-hover` ...), not hex values.

## URL is the source of truth for Pokedex state

| Param  | Meaning                                                                                             |
| ------ | --------------------------------------------------------------------------------------------------- |
| `q`    | search text (debounced 250ms before writing to URL; UI filters immediately with `useDeferredValue`) |
| `gen`  | generation id 1-9                                                                                   |
| `type` | comma-separated types                                                                               |
| `only` | `legendary` or `mythical`                                                                           |
| `sort` | `key:direction` (e.g., `id:asc`; keys include `total` and the six stats)                            |
| `view` | `list` for the table view; omitted for cards                                                        |

The Party Analyzer (`/party`) keeps its state the same way: `party` is six comma-separated ids in slot order (`0` = empty; a repeated id fills only its first slot) and `threats` is up to three type names; each param is dropped when empty. The parsing and all of the analysis live in `src/utils/partyAnalyzer`.

URL writes use `replace: true, preventScrollReset: true`. `Nav` preserves the query string on links. Navigating to a detail page passes `{ pokemon, previous: pathname + search }` in router state (`useNavigateToPokemon`) so back navigation returns to the exact same filters and query.

## Conventions

- PascalCase filenames, default-exported components, props inline-typed. Multi-file components are folders with `index.tsx`.
- React 19: `ref` is a plain prop, no `forwardRef`.
- Tailwind classes inline, `twMerge` so a `className` prop can override. Shared class strings are in `src/styles/*.ts`.
- Types live in `src/types/` (PascalCase files, imported via `@customTypes/...`).
- Pages (`src/pages`) default-export the component (they are lazy-loaded, so keep them default exports). Loaders for routes that share the dex live in `src/utils/pokedexLoader.ts`.

## Testing

- Vitest 4 in real Chromium (Playwright, headless): `react-virtualized` and axe color contrast need real layout. `vitest.config.mts` has two projects: `unit` (`*.test.ts(x)`, `vitest-browser-react`) and `storybook` (every `*.stories.tsx`, run through `@storybook/addon-vitest`). Rspack is untouched; Vite is only for tests and Storybook.
- Layout: every component and util is a folder. `Nav/index.tsx` + `Nav/Nav.test.tsx` + `Nav/Nav.stories.tsx`; `utils/sort/index.ts` + `utils/sort/sort.test.ts`. Import paths do not change (`@components/Nav`, `@utils/sort`). `src/components/__tests__/structure.test.ts` fails if a component or util lacks a test file, a component lacks stories, or a story lacks a `play` function that asserts.
- Every story runs its `play` function (interaction test) and an axe check (`@storybook/addon-a11y`). `.storybook/vitest.setup.ts` fails a story whose axe score (passes / (passes + violations)) is under 50%; `.storybook/a11yReporter.ts` prints every story's score after the run, labelled by project.
- Every story runs in both themes: `vitest.config.mts` has `storybook-light` and `storybook-dark` projects that differ only by `VITE_STORYBOOK_THEME`, which `.storybook/preview.tsx` turns into the `theme` global; a global decorator writes it to `data-theme` on `<html>`. In the Storybook UI the toolbar Theme menu switches it.
- Shared fixtures live in `src/components/__fixtures__/` (`makePokemon`, `DEX`, evolution lines, `TestRouter` memory router with a `LocationProbe` for asserting navigation). Sprites are inline SVG data URIs, so nothing touches the network.
- Dependencies are pre-bundled in `optimizeDeps.include` (`vitest.config.mts`). A dependency first seen mid-run makes Vite re-optimize and reload, which can duplicate React; add new runtime imports there if you see "Vite unexpectedly reloaded a test".
- Failure screenshots go to `__screenshots__/` (gitignored).
- **Writing tests: each test must be able to fail for a real regression.**
    - Split by kind. Stories own what a viewer sees per state (computed style, size, text, aria state; they also carry axe in both themes). `.test.tsx` owns logic, callbacks, keyboard paths and edge cases. A check present in both stays on the stronger side; stories do not assert callback payloads, tests do not re-check what a story shows. Moving or removing a story means updating its `.mdx` page.
    - One owner per rule. A `src/utils/*` test owns the semantics (sort order, filters, matchup math); a component test covers only what the component adds (wiring, what it passes, what it does with the result). A component's test does not cover a caller's job (for example the Pokédex page passing the whole dex to `SearchBar`); test that at the caller or in e2e.
    - Avoid: class-list tests that copy the implementation, restated constants, markup snapshots, library behavior (a router following a link, react-aria basics), states the UI cannot reach (a stray `<option>`, a missing required field).
    - A negative test must act: "does not call X" presses or triggers first, or it passes on a no-op. A test name claims only what its assertions check ("default size" asserts the size, it does not count elements).
    - Deleting is fine. Never delete the only guard of a real contract, and do not offset new tests by dropping an independent one. A test cleanup is net-negative in lines unless the PR body justifies growth.
- E2E: `npm run e2e` (Playwright Test, Chromium, `e2e/*.spec.ts`; Vitest ignores `e2e/`). `playwright.config.ts` starts its own `npm run dev -- --port 3100` (or reuses one already on :3100), never :3000, so a `dev` or `dev:proxy` server you have running cannot bypass the mocks. Timing-sensitive specs (the detail page's debounced info request) freeze the page clock with `page.clock` and advance it by hand instead of racing real time. `e2e/mocks.ts` (`mockPokeApi`) answers the three GraphQL operations (`getPokedex`, `getPokemonInfo`, `getTypeEfficacy`) from a 22-pokémon dex and stubs sprites, so PokeAPI is never contacted. Each test has its own browser context, so the IndexedDB cache starts empty. Specs cover browse → detail → back, search/filter/sort, card ↔ list view, compare, the type chart and the detail page. The URL is percent-encoded (`sort=name%3Adesc`), so match `(:|%3A)` in URL regexes. Between ←/→ presses on the detail page, wait for the adjacent-Pokémon buttons so the next key applies to the new pokémon.

## Gotchas

- **Sort semantics**: Default sort is `id:asc` (Bulbasaur #1 first). Each comparator produces natural `"asc"` order; `"desc"` reverses it. Ties always fall back to ascending `id`. See `.claude/rules/utils.md`.
- **`Icons` casing**: the directory is `src/components/Icons/` on disk and in git; imports use `@components/Icons/...`. Keep that exact casing (it would only break on case-sensitive file systems if it drifted).
- **Dev rebuilds**: Tailwind's automatic source detection registers every scanned file and folder as a watched dependency, so `src/styles/index.css` scopes it with `source("..")` (only `src/`); otherwise every save under `api/` (including the proxy's disk cache), `e2e/` or `.claude/` sends a hot update. Development builds use React Refresh (`@rspack/plugin-react-refresh`), so a hot update patches the page in place instead of reloading it. `lazyCompilation: false` makes `rspack serve` compile every page at startup rather than on its first visit, which on a cold server can outlast an e2e timeout.
- **`api/` server**: a small Express server (its own `package.json`; run `npm install` inside `api/`) that only hosts the optional PokeAPI proxy, no database. `api/` is tracked normally (only `/api/.cache` is gitignored, plus the generic `.env` and `node_modules` rules) and is linted and formatted by the root Biome. The old MongoDB routes and the `/teams` page were removed.

## Working agreements

- Run `npm run verify` before calling work done (also available as `/verify`). Lefthook hooks (`lefthook.yml`) run Biome and type-check on commit and `verify` on push; never bypass them with `--no-verify` unless asked. A PostToolUse hook (`.claude/hooks/biome-after-edit.sh`) runs Biome on edited TypeScript, JavaScript, JSON and CSS files.
- Don't push unless asked.
- A PR that changes how the app looks (components, pages, styles) includes screenshots, attached with `gh pr create --attach` / `gh pr edit --attach`, never committed or linked from a branch (`.claude/skills/pr-screenshots`).

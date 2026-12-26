# Svelte islands (`ISLANDS: yes`)

> **TL;DR**
> - An island is one rich widget (editor, canvas, drag-and-drop) inside a server-rendered htmx page, written in Svelte 5. It is the only JS UI the framework has.
> - One entry (`web/src/islands/mount.ts`), a lazy chunk per island, `data-island` plus HTML-escaped JSON `data-props`; unmount before htmx swaps the element away.
> - Type-check with `svelte-check --fail-on-warnings` (`tsc` skips `.svelte` files); Biome needs its full-Svelte support turned on.
> - Types come from Rust through ts-rs, with `TS_RS_LARGE_INT = "number"`.
>
> Read the rest when adding the first island, or writing one.

Reach for an island only when htmx and a few lines of `static/app.js` can't do the job. Everything else stays server-rendered: the page, its routes, sessions and the CSP don't change. The contract with the page (markup, manifest, development loop) is in [frontend-htmx](frontend-htmx.md#islands); this guide is `web/`. A Svelte island's runtime is about 11 KB gzipped.

Verified 2026-10-12 with Node 24, pnpm 12, Vite 8.3, Svelte 5.57, `@sveltejs/vite-plugin-svelte` 7.3, svelte-check 4.7, `@testing-library/svelte` 5.4, Biome 2.5.

## Setup

`web/` is a plain Vite + Svelte project: no SvelteKit, no router, no `@tailwindcss/vite` (the standalone CLI styles islands through `@source "../web/src/islands"`).

1. Scaffold with `pnpm create vite@latest web --template svelte-ts --no-interactive` (Node 24 LTS; pnpm via `corepack enable pnpm`). Delete the demo files: `src/App.svelte`, `src/main.ts`, `src/app.css`, `src/lib/`, `src/assets/`, `public/`, `README.md` and `index.html`. Keep `svelte.config.js` (`export default {}`).
2. `pnpm add svelte`, then `pnpm add -D @sveltejs/vite-plugin-svelte svelte-check @tsconfig/svelte @biomejs/biome vitest jsdom @testing-library/svelte @testing-library/jest-dom @testing-library/user-event`. Pin the package manager: `pnpm pkg set "packageManager=pnpm@$(pnpm --version)"`.
3. `tsconfig.app.json` extends `@tsconfig/svelte/tsconfig.json`, adds `strict`, `noUncheckedIndexedAccess` and `"paths": { "@/*": ["./src/*"] }`, and includes `src/**/*.ts` and `src/**/*.svelte`.
4. `pnpm exec biome init`, then in `biome.json`: `"files": { "includes": ["**", "!dist", "!src/types", "!test-results", "!playwright-report"] }`, `formatter.indentStyle: "space"`, `vcs.enabled: false` (`web/` has no `.git` of its own, so Biome can't read `.gitignore`), and the `html` block [below](#shared-rules).
5. `package.json` scripts: `"build": "vite build"`, `"typecheck"` as [below](#shared-rules), `"test": "vitest"`, `"lint": "biome check ."`.
6. `vite.config.ts`:

```ts
import { fileURLToPath, URL } from "node:url";
import { svelte } from "@sveltejs/vite-plugin-svelte";
import { svelteTesting } from "@testing-library/svelte/vite";
import { defineConfig } from "vitest/config";

export default defineConfig({
  plugins: [svelte(), svelteTesting()],
  resolve: { alias: { "@": fileURLToPath(new URL("./src", import.meta.url)) } },
  build: { manifest: true, rolldownOptions: { input: "src/islands/mount.ts" } }, // Vite 8: rollupOptions is deprecated
  test: { environment: "jsdom", setupFiles: ["src/test-setup.ts"], include: ["src/**/*.test.ts"] },
});
```

`bin/setup` runs `pnpm --dir web install --frozen-lockfile` (after checking for `node` and `pnpm`), `bin/dev` runs the watch build ([why not the dev server](frontend-htmx.md#islands)), and the Dockerfile gets the `web` stage ([deployment](deployment.md#dockerfile-shape)).

## Types: Rust is the source of truth

- `cargo add ts-rs --features chrono-impl,serde-json-impl`. Every struct an island receives, as props or from `/api`, derives `Serialize, TS` with `#[ts(export)]`. `.cargo/config.toml`:

```toml
[env]
TS_RS_EXPORT_DIR = { value = "web/src/types", relative = true }
# i64 ids arrive as JSON numbers, not BigInt (ts-rs defaults i64 to `bigint`, which type-checks but is wrong at runtime).
TS_RS_LARGE_INT = "number"
```

- ts-rs exports during `cargo test`, through the tests it generates, so run `cargo test --lib export_bindings` (or the suite) **before** `pnpm --dir web typecheck`. A renamed Rust field then breaks the TypeScript build. That's the point.
- **Commit `web/src/types/`, never edit it.** The Docker `web` stage and a fresh checkout build before any Rust test. CI checks it's current with `git diff --exit-code web/src/types`.
- **When `.cargo/config.toml` can't be written** (a sandbox that blocks dotfiles, a monorepo whose root config belongs to someone else): put both settings on the types instead, and log it in `docs/decisions.md`. Checked against ts-rs 12.0.1 (`export_to` is relative to `./bindings` when `TS_RS_EXPORT_DIR` is unset):

  ```rust
  #[derive(Serialize, TS)]
  #[ts(export, export_to = "../web/src/types/")]   // = web/src/types/BookJson.ts
  pub struct BookJson {
      #[ts(type = "number")] pub id: i64,
      #[ts(type = "number | null")] pub cover_blob_id: Option<i64>,
      #[ts(type = "Array<number>")] pub tag_ids: Vec<i64>,
      pub title: String,
  }
  ```

  Every `i64`/`u64` field needs its override, or that one field is `bigint`. Check after each export: `grep -rn bigint web/src/types/` prints nothing.

## Shared rules

- **Svelte 5 runes only:** `$props()`, `$state()`, `$derived()`, `{@render children()}`, and `onclick={…}` event attributes. No `export let`, no `$:`, no `on:click`, and no slots.
- **Type-check with `svelte-check`**, never `tsc` alone, because `tsc` can't see inside `.svelte` files. The `typecheck` script is `svelte-check --tsconfig ./tsconfig.app.json --fail-on-warnings && tsc -p tsconfig.node.json`. It was proven to catch type errors in both `.svelte` and `.ts` files. The Definition of Done runs `pnpm --dir web typecheck` when there are islands.
- **Lint and format with Biome, with its full Svelte support turned on.** In its default mode Biome sees only the `<script>` block, so variables used only in the template get flagged as unused (false positives). Add this to `biome.json`:

  ```json
  "html": {
    "experimentalFullSupportEnabled": true,
    "formatter": { "enabled": true, "indentScriptAndStyle": true }
  }
  ```

  With that, Biome lints the template (including a11y rules such as `useButtonType`) and formats it. It reported zero false positives on the reference app, and its output compiles. Its markup formatting is whitespace-preserving like Prettier's (`>` may wrap onto the next line). That's expected; don't fight it. **No Prettier and no ESLint.**
- **Tests:** Vitest + `@testing-library/svelte` + `@testing-library/jest-dom`. Add the `svelteTesting()` plugin from `@testing-library/svelte/vite` to `vite.config.ts`. In Vitest it resolves Svelte's browser build and cleans the DOM after each test, so `test-setup.ts` only imports `@testing-library/jest-dom/vitest`. Name a test file `*.svelte.test.ts` when it needs runes (`$state`) for reactive fakes.
- **Types:** every struct an island receives derives `ts_rs::TS` and is exported to `web/src/types/` ([below](#types-rust-is-the-source-of-truth)). Never write one by hand.
- **Components own their state.** A child must not write into a parent's `$state` (for example through `bind:value={form.title}` on a prop). Svelte warns `ownership_invalid_mutation` in the browser console, and tests don't catch it. Either the component that binds the inputs owns the state, or the parent passes it with `bind:` to a `$bindable()` prop.
- **Initial values from props:** `let count = $state(start)` deliberately captures a prop once and makes svelte-check warn `state_referenced_locally`. When that's the intent, as with island props, put `// svelte-ignore state_referenced_locally` on the line above, with a comment saying why.

## Islands

`web/src/islands/mount.ts` (verified: props round-trip, the lazy CSS chunk loads, and the swap remounts). Each island is `web/src/islands/<Name>.svelte`:

```ts
import { type Component, mount, unmount } from "svelte";

const islands = import.meta.glob<{ default: Component<Record<string, unknown>> }>("./*.svelte");
const mounted = new Map<Element, Record<string, unknown>>();

async function mountAll(scope: ParentNode = document) {
  for (const el of scope.querySelectorAll<HTMLElement>("[data-island]")) {
    if (mounted.has(el)) continue;
    const load = islands[`./${el.dataset.island}.svelte`];
    if (!load) throw new Error(`Unknown island: ${el.dataset.island}`);
    const { default: Island } = await load();
    const props = JSON.parse(el.dataset.props ?? "{}") as Record<string, unknown>;
    mounted.set(el, mount(Island, { target: el, props }));
  }
}

function unmountWithin(scope: Element) {
  for (const [el, instance] of mounted) {
    if (scope.contains(el)) {
      void unmount(instance);
      mounted.delete(el);
    }
  }
}

document.addEventListener("DOMContentLoaded", () => void mountAll());
document.addEventListener("htmx:afterSwap", (e) => void mountAll(e.target as Element));
document.addEventListener("htmx:beforeSwap", (e) => unmountWithin(e.target as Element));
```

A component's `<style>` block compiles to its own CSS file, which Vite loads with the island's chunk. That's allowed under `style-src 'self'`.

An island talks to the server through JSON endpoints under `/api` ([controllers](controllers.md#json-api)): `fetch` with a relative path and `credentials: "same-origin"`, in one `web/src/lib/api.ts` that turns a 422 into its `errors`. An island that listens to a stream opens one `EventSource("/streams/…?since=<cursor>")` and closes it when it unmounts ([realtime](realtime.md#client-side)).

## Gotchas agents get wrong

- **A child binding inputs to a parent's state** triggers `ownership_invalid_mutation` in the browser console only; svelte-check and Vitest stay green. This is one reason the real-browser smoke (test-standards §9) is required.
- **`tsc -b` as the type-check:** it skips `.svelte` files. Use `svelte-check --fail-on-warnings`.
- **Running the type-check before the Rust tests,** then "fixing" the errors by editing generated types.
- **Biome without `html.experimentalFullSupportEnabled`:** template-only usage looks unused, and agents "fix" it by deleting code.
- **`localhost` URLs in an island.** Always relative `/api/…` paths: same origin needs no CORS.
- **SvelteKit, or any second server or router.** Rust is the only server, and htmx pages are the only pages.

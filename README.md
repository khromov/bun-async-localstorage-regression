# Bun 1.4.0 `AsyncLocalStorage` regression

Bun **1.4.0** silently drops the active `AsyncLocalStorage` store across promise `.then()`
continuations. `als.getStore()` starts returning `undefined` inside code that is still
logically running within `als.run(store, fn)` — and once it happens, it happens to every
`als.run()` chain in the process from then on.

Bun **1.3.14** and Node.js (v24 checked) both behave correctly on the identical scripts.

This repo has two reproductions:

| Folder | What it shows | Dependencies |
| --- | --- | --- |
| [`node-repro/`](node-repro) | The raw runtime bug, minimal | none (`node:async_hooks`) |
| [`svelte-repro/`](svelte-repro) | The same bug breaking **Svelte 5**'s own async SSR | `svelte` |

## 1. `node-repro/` — the raw bug

```sh
bun node-repro/repro.mjs
```

No dependencies. It models the `.then()`-chaining shape Svelte's async server renderer uses:
scoped chains created with `als.run()` run concurrently with un-scoped "background" chains,
and it asserts every scoped chain still sees its own store.

```
Bun 1.3.14 -> PASS: all 3200 scoped renders kept their context
Bun 1.4.0  -> FAIL: 3200/3200 scoped renders LOST their AsyncLocalStorage context
```

### Trigger conditions

- Needs **manual `.then()` chaining**. Plain `async`/`await`, `Promise.all`, `Bun.sleep`, and
  timers all propagate the store correctly.
- Onset is a **one-way cliff**: propagation works for the first N chains (N varies per run —
  JIT/GC-timing shaped), then the first drop occurs and *every subsequent* `als.run()` chain
  in the process loses its store. A fully sequential loop trips it eventually; the concurrent
  un-scoped chains just cross the cliff early and reliably.
- The store is dropped to `undefined` — never crossed with a different chain's store.

## 2. `svelte-repro/` — it breaks Svelte itself

```sh
cd svelte-repro
bun install
bun start
```

No framework and no user `AsyncLocalStorage` — just Svelte. Svelte 5's server renderer keeps
its render context in its **own** `AsyncLocalStorage`
(`svelte/src/internal/server/render-context.js`): `get_render_context()` returns
`context ?? als.getStore()`, where `context` is a module variable set only during the
synchronous phase of a render. Once a component goes async (a top-level `await`, or `await` in
a `$derived`), the code after the await runs in a `.then()` continuation where `context` is
`null`, so Svelte relies on `als.getStore()`. `hydratable()` calls `get_render_context()`, so
under Bun 1.4.0 it throws Svelte's `server_context_required` mid-render.

```
Bun 1.3.14 -> PASS: 320 renders OK, 0 threw server_context_required
Bun 1.4.0  -> FAIL: ~280 renders threw Svelte's server_context_required (...)
```

This means **any** app that stores per-request state in `AsyncLocalStorage` during Svelte SSR
(a very common pattern for request context / cookies / locals) is affected, and Svelte's own
`hydratable()` / async-SSR features are broken independently of that.

## Switching Bun versions

```sh
# install the last good version
curl -fsSL https://bun.com/install | bash -s "bun-v1.3.14"
# go back to the latest canary (1.4.0)
bun upgrade --canary
```

## Environment where observed

macOS arm64 (Darwin 25.5.0); Bun `1.4.0-canary.1+b05b4fab0`; Svelte `5.56.4`. Regression is
between Bun 1.3.14 (good) and 1.4.0.

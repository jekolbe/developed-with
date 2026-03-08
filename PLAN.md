---
title: Developed-With Package – Technical Plan
---

# Developed-With Package – Technical Walkthrough

This plan walks through the technical design step by step. No code is written yet; this is the blueprint.

**Naming conventions:**

- **Package name**: `developed-with`
- **Prefix for storage / globals / script IDs**: `developed-with` (e.g. sessionStorage key `developed-with`, script tag `id="developed-with-config"`)
- **CSS class prefix**: `dw` (e.g. `dw-overlay`, `dw-close`, `dw-section`)

---

## Step 1: Package structure and build

- **Name**: `developed-with`
- **Language**: TypeScript for development; compile to JS for distribution.
- **Output**: ESM + CJS so it works in Vite, Next, CRA, and plain script tags.
- **Entry points**:
  - **Main**: `dist/index.js` – exports `initDevelopedWith`, `showDevelopedWith`, `hideDevelopedWith`, `runAutoMode`, and types.
  - **Auto script** (optional): `dist/auto.js` – standalone entry that runs the URL listener and loads config from JSON file or script tag; for "include script, no app code" usage.
- **Dependencies**: None or minimal. Overlay = vanilla DOM + CSS.
- **Build**: TypeScript + bundler (tsup, unbuild, or rollup) producing one or two small dist files.

**File layout (conceptual):**

```
developed-with/
  package.json
  tsconfig.json
  src/
    index.ts        # initDevelopedWith, showDevelopedWith, hideDevelopedWith, runAutoMode, types
    schema.ts       # DevelopedWithConfig type
    storage.ts      # sessionStorage read/write (key: "developed-with", value: { active, config })
    activation.ts   # URL param check (developedWith=1 / 0)
    overlay.ts      # create/mount/update overlay DOM, close button → hide + active=false
    auto.ts         # runAutoMode: load config (JSON file or script tag), init storage, listen URL
  dist/             # built output
```

---

## Step 2: Config schema

Single, consistent shape that every app passes (or that you document for manual mode). All fields optional so apps can omit what they don't use.

**Suggested TypeScript shape:**

```ts
interface DevelopedWithConfig {
  framework?: string | { name: string; version?: string; url?: string };
  author?: string | { name: string; url?: string; email?: string };
  infrastructure?: string | string[];   // e.g. "Vercel", ["Cloudflare", "Supabase"]
  design?: string | string[];          // e.g. "Tailwind", design system name
  dataPrivacy?: string | string[];     // short bullets or paragraph
  remarks?: string;                    // free-form notes, credits, "Built with ..."
}
```

- **framework**: Either a string ("Next.js 14") or an object (name, optional version, optional link).
- **author**: String or object (name, optional url, optional email).
- **infrastructure / design / dataPrivacy**: String or array of strings for flexibility.
- **remarks**: Single string for anything else.

You can add a **default / empty** config so that in auto mode, if only sessionStorage is set (e.g. from a different page), you still have a valid config object (possibly with only some fields filled from storage, see Step 3).

---

## Step 3: Session storage shape and usage (Option B)

**Goals:**

- Remember "overlay is activated" across navigations (SPA routers may strip the query param).
- Store both the active flag and the config so the overlay can be shown on next page load without re-fetching or re-passing config.

**Key and value:**

- **Key**: `developed-with`
- **Value**: JSON string: `{ "active": boolean, "config": DevelopedWithConfig }`

**Behaviors:**

- **initDevelopedWith(config)** (manual): Writes `{ active: false, config }` to sessionStorage (init only; does not show overlay).
- **showDevelopedWith()**: Sets `active: true` in storage and shows the overlay (no check—just set and show). Uses config already in storage (from init or from auto mode).
- **hideDevelopedWith()**: Sets `active: false` in storage and hides the overlay.
- **Close button (X)**: Same as hide—hides overlay and sets `active: false` in sessionStorage.
- **Auto mode**: When config is loaded (from JSON file or script tag), write `{ active: false, config }` to storage (same logic as init). URL param then toggles `active` and visibility (see Step 4).
- Storage is session-scoped: closing the tab clears it.

---

## Step 4: Manual mode vs auto mode

**Manual mode**

- **initDevelopedWith(config, options?)**: Initializes the overlay and session storage. Writes `{ active: false, config }` to sessionStorage (key `developed-with`). Does **not** show the overlay. Call this once (e.g. at app boot).
- **showDevelopedWith()**: Shows the overlay and sets `active: true` in sessionStorage. Does not "check" the flag—it always sets it to true and shows. Uses config from storage (from the previous init).
- **hideDevelopedWith()**: Hides the overlay and sets `active: false` in sessionStorage.
- No URL listening. The app controls show/hide entirely via these two functions.

**Auto mode**

- **Config source**: Config is loaded from (1) a JSON file at the app root, or (2) a JSON script tag in the page (see Step 5). The app must either serve `developedWith.json` (e.g. from `public/`) or embed config in a script tag.
- **On runAutoMode()** (or when the auto script loads):

  1. Load config from `developedWith.json` (fetch from `/developedWith.json` or configurable path) **or** from a script tag (e.g. `id="developed-with-config"`). Use the same "write to sessionStorage" logic as `initDevelopedWith`: write `{ active: false, config }` so storage is initialized.
  2. Optionally: if the app later calls `initDevelopedWith(config)`, that overrides the stored config (developer can replace/merge config from code).
  3. Start listening for URL changes (initial load + SPA navigation). When `developedWith=1` is in the URL → show overlay (set `active: true`, display overlay). When `developedWith=0` is in the URL → hide overlay (set `active: false`, hide overlay).

- So: auto mode owns the URL param; manual mode owns explicit show/hide. Both use the same sessionStorage shape and overlay.

**Close button (X)**

- In both modes: clicking the overlay's "X" hides the overlay and sets `active: false` in sessionStorage.

---

## Step 5: How auto mode gets the config

Auto mode supports two config sources (one or both, with configurable order):

1. **developedWith.json at app root**: The app places `developedWith.json` in its **public/static** root so it is served at e.g. `/developedWith.json`. Auto mode fetches it (or a configurable path), parses the JSON, and writes `{ active: false, config }` to sessionStorage (same as `initDevelopedWith`). The package does not read the filesystem—the app must serve the file.
2. **JSON script tag**: The app embeds `<script type="application/json" id="developed-with-config">{"framework":"Next.js",...}</script>` in HTML. Auto mode reads it via `document.getElementById('developed-with-config')?.textContent` and `JSON.parse`. No network request; useful for SSG or when the app prefers not to expose a JSON file.

**Behavior:** Support both sources. Optionally: try script tag first (instant), then fall back to fetch; or make the order configurable in `runAutoMode(options)`. If the app later calls `initDevelopedWith(config)`, that overrides the stored config.

---

## Step 6: Activation flow (combined)

```mermaid
flowchart TD
  subgraph auto [Auto mode]
    A[Page load or SPA nav] --> B{developedWith in URL?}
    B -->|yes| C[Set sessionStorage active true]
    B -->|no| D[Leave storage as-is]
    C --> E[Config available?]
    D --> E
    E -->|yes| F[Show overlay]
    E -->|no| G[Wait for initDevelopedWith]
  end
  subgraph manual [Manual mode]
    H[App calls initDevelopedWith config] --> I[Write config to storage, no show]
    H --> J[showDevelopedWith / hideDevelopedWith set active and visibility]
  end
  G --> H
```

- **Auto**: Load config from JSON file or script tag → init storage; on URL `developedWith=1` show, `developedWith=0` hide. Use **popstate** for URL observation.
- **Manual**: Init writes config to storage (no show); `showDevelopedWith()` / `hideDevelopedWith()` set active and visibility (no storage check).

---

## Step 7: Public API surface

**Exports (main entry):**

- `initDevelopedWith(config, options?)` – init overlay and session storage (writes config; does not show). Call once at app boot.
- `showDevelopedWith()` – show overlay and set `active: true` in storage. No check—just set and show.
- `hideDevelopedWith()` – hide overlay and set `active: false` in storage.
- `runAutoMode(options?)` – load config from `developedWith.json` or script tag, init storage, then listen for URL: `developedWith=1` → show, `developedWith=0` → hide.
- Types: `DevelopedWithConfig` (and optionally `DevelopedWithOptions`) exported for TypeScript users.

**Options (examples):**

- `paramKey`: default `"developedWith"` (query param for auto mode: `=1` show, `=0` hide).
- `storageKey`: default `"developed-with"` for sessionStorage key.

---

## Step 8: Overlay implementation (vanilla, single instance)

- **Single instance**: A module-level variable or closure holds the overlay root; `initDevelopedWith` / auto mode create it once and reuse. Further inits only update config or no-op.
- **DOM**: Create a fixed-position container (top-right), with a close button, and sections for each key in config that is present (framework, author, infrastructure, design, dataPrivacy, remarks). Render strings or arrays as paragraphs/lists.
- **Styling**: One small CSS file (or inline critical CSS) for layout and default look; use class names like `dw-overlay`, `dw-section`, `dw-close`. Expose CSS variables (e.g. `--dw-bg`, `--dw-text`) so the app can theme. No dependency on a CSS framework.
- **Close**: Clicking the overlay "X" hides the overlay and sets `active: false` in sessionStorage (same in both modes).
- **Accessibility**: Focus trap when open, Escape to close, `aria-label` for overlay and close button.

---

## Step 9: Styling (minimal for now)

- Ship a default stylesheet (or inject a `<style>`) with `dw-*` class names. Minimal default look; theming (CSS variables, theme options) will be added later.

---

## Step 10: Order of implementation (suggested)

1. **Schema + types**: Define `DevelopedWithConfig` and document it.
2. **Storage helper**: Read/write the sessionStorage flag and config (Option B).
3. **Activation helper**: Parse URL for param (`developedWith=1` / `0`), update storage, return "should show."
4. **Overlay**: Create/mount/update/unmount DOM from config; single instance; close button.
5. **Manual mode**: `initDevelopedWith(config)` inits storage; `showDevelopedWith()` / `hideDevelopedWith()` control visibility.
6. **Auto mode**: `runAutoMode()` – load config (JSON file or script tag), init storage, listen URL via **popstate** (`=1` show, `=0` hide).
7. **Build**: Package entry points, ESM/CJS, no heavy deps.
8. **Docs**: README per Documentation section below—concise top (install, quick usage, query param / API), then full schema, config file, script tag, storage; see [Documentation (README)](#documentation-readme).

---

## Summary

| Topic | Decision |
|-------|----------|
| **Config schema** | `framework`, `author`, `infrastructure`, `design`, `dataPrivacy`, `remarks`; all optional; framework/author can be string or object. |
| **Session storage** | Key `developed-with`; value `{ "active": boolean, "config": DevelopedWithConfig }` (Option B). |
| **Modes** | **Manual**: `initDevelopedWith(config)` inits storage (no show); `showDevelopedWith()` / `hideDevelopedWith()` control visibility and set active. **Auto**: `runAutoMode()` loads config from developedWith.json or script tag, inits storage, listens URL via popstate: `=1` show, `=0` hide. |
| **Config in auto** | From `developedWith.json` (project root / public/) or JSON script tag `id="developed-with-config"`. `initDevelopedWith(config)` can override stored config. |
| **Overlay** | Vanilla JS, one instance, top-right, closable (X sets active=false), sections per config key, `dw-*` CSS. Theming later. |

---

## Clarified decisions

- **Config file path**: `developedWith.json` lives in the **root of the project** (e.g. app serves it from public/ so it is available at `/developedWith.json`).
- **URL observation**: Use **popstate** for observing URL changes in auto mode (no pushState/replaceState override or framework-specific hooks for v1).
- **Script tag**: Use **id="developed-with-config"** for the JSON script tag; document in README.

---

## Documentation (README)

The package must have a **concise, short README** aimed at other developers.

**Structure:**

- **Top**: Put the most important information first—what the package does, install, minimal usage (manual and auto), and how to show the overlay (query param or API). One short code example for each mode so a developer can get going in under a minute.
- **Later**: Expand with more detail—full config schema (framework, author, infrastructure, design, dataPrivacy, remarks), `developedWith.json` location and format, script tag option (`id="developed-with-config"`), sessionStorage key and shape, and optional sections (e.g. SPA/router notes, build integration). Keep paragraphs short; use lists and code blocks.

**Tone:** Direct and scannable; avoid long intros. Developers should find "install → add config → open with ?developedWith=1" (or call `showDevelopedWith()`) without scrolling.

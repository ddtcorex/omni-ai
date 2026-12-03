# AGENTS.md: Omni AI Chrome Extension

> `CLAUDE.md` at the repo root is a symlink to `AGENTS.md` (same convention as the maestro-harness workspace). Claude Code follows the same rule set as every other agent. **Only edit `AGENTS.md`**, never edit `CLAUDE.md` directly or replace the symlink with a copy.

Welcome, agent. This is the handbook for working on **Omni AI**, a Manifest V3 Chrome extension ("Your All-in-One AI Browser Companion") built with **zero frameworks and zero build step**. Current version: **2.5.0**. Follow these directives for consistency, performance, and UI quality.

---

## 🎯 Core Directives

1.  **Stick to Vanilla**: No React, Vue, Tailwind, or bundler. Plain **ES modules (ES6+)** + modern CSS. The browser loads source files directly, so there is no compile step in the dev loop.
2.  **Manifest V3 Compliance**: Service worker background (`"type": "module"`), no remote code, no MV2 APIs.
3.  **Shadow DOM Isolation (since v2.0)**: All content-script UI mounts inside a shadow root (`ensureUiRoot()` in `content/content.js`). Never inject overlay elements into the page DOM directly. Styles are fetched from `lib/design-tokens.css`, `lib/design-system.css`, and `content/overlay.css` (in that order) and injected as a single `<style>` inside the shadow root.
4.  **Provider Pattern**: All AI traffic goes through `lib/ai-service.js` → `lib/providers/*`. Never call `fetch()` against an AI API from UI code. Enforced via `eslint.config.js`'s `no-restricted-syntax` rule, not just this prose: a handful of legitimate local-resource fetches (CSS/i18n) carry documented inline `eslint-disable` exceptions.
5.  **Storage Areas are a Contract**: Preferences that follow the user → `chrome.storage.sync`. Secrets & machine-local config → `chrome.storage.local`. See the Storage Map below and never mix areas (a mismatch shipped to prod before). Enforced via `eslint.config.js`'s `no-restricted-syntax` rule, not just this prose: only `lib/storage.js`, `lib/theme-manager.js`, and `lib/history.js` may call `chrome.storage.*` directly; every other read/write goes through `lib/storage.js`.
6.  **Safety First**: Text read/replace must handle `input`, `textarea`, and `contenteditable` through `content/editor-adapters.js`. Always fall back gracefully.
7.  **i18n (MANDATORY: every user-visible string)**: Omni AI ships 52 locales and any of them may be active. EVERY string a user can see (overlay cards, toasts, buttons, menu labels, hints, placeholders, error/notification copy) MUST come from `chrome.i18n.getMessage()` / `lib/i18n.js` with its key added to `_locales/en/messages.json` in the same commit (other locales may follow later). A hardcoded user-facing string in source is a **review blocker**, not a nitpick. Developer-only `console.*` output is exempt.

    **Exception, reference data:** `lib/languages.js` holds the translation language registry (code, English name, native name) and is deliberately NOT duplicated into `_locales`. A language's own name is data, and 43 languages x 52 locales of translated names would be machine-translated noise. Every other string this extension shows a user, including the language picker's search placeholder and its optgroup labels, still goes through `_locales`. The maintainer approved this carve-out on 2026-09-13.

---

## 🧠 Skills Protocol (MANDATORY)

Every agent session in this repo follows the 3-phase process: brainstorm the change, plan it when it needs more than one commit, then execute it with TDD. The skills that carry it (`maestro-brainstorming`, `maestro-plan`, `maestro-execute`, `maestro-tdd`) come from the agent environment's process plugin, not from this repo: nothing is vendored or symlinked here. This file only defines **when** each phase applies.

1.  **Brainstorm before code** for a new feature, component or behaviour change, and stop at the design until the human approves it.
2.  Match the trigger, run the phase FIRST, no exceptions, no rationalizing "it's a small change":

| Trigger                                    | Phase                                                                                       |
| ------------------------------------------ | ------------------------------------------------------------------------------------------- |
| New feature / component / behaviour change | brainstorm, then plan if the work spans commits                                             |
| Bug, test failure, unexpected behaviour    | find the cause before changing code: reproduce, read the evidence, one hypothesis at a time |
| Implementing any feature or bugfix         | TDD: failing test first, verify RED, implement, verify GREEN                                |
| Multi-step work with requirements          | plan it, then one task per commit                                                           |
| About to claim done / commit / PR          | run the repo's checks and quote the output, never a success claim without evidence          |
| Finished major task / pre-merge            | review the diff against the need before opening the PR                                      |
| Received review feedback                   | check each comment before applying it                                                       |

3.  Design records live in `docs/specs/YYYY-MM-DD-<name>-design.md`. Plans are transient and are not kept in this repo; see `docs/FOLLOWUPS.md` for anything still outstanding from a finished one.
4.  Direct human instructions and this file take precedence over any skill; skipping a mandated phase requires the human to say so explicitly.

---

## 🏗️ Architecture Overview

### File Map

```
omni-ai/
|-- manifest.json            # MV3; SW module; <all_urls> content script; commands; side_panel
|-- background/
|   `-- service-worker.js    # Message router, context menus, commands, side panel registration, history writes
|-- content/
|   |-- editor-adapters.js   # Classic-script registry for standard/rich-text/static editors
|   |-- positioning.js       # Pure helpers: clampToViewport, getRectEndPoint, placeCard, revealSide, toolbarCandidates, lastLineStart, samplePoints, clearOfCover (classic script, tested via tests/content/positioning.test.js)
|   |-- ui/motion.js         # OMNI_MOTION: spring/morph/swap helpers on the Web Animations API (classic script, tested via tests/content/motion.test.js)
|   |-- ui/surface.js        # OMNI_SURFACE: the single morphing card (`.omni-ai-overlay` + `.omni-ai-surface-inner`) and its menu/pageCard/ask/loading/result/error state machine (tests/content/surface.test.js)
|   |-- ui/render-helpers.js # OMNI_RENDER: escapeHtml + diffHtml; every AI/page/error string reaches overlay markup through it (tests/content/render-helpers.test.js)
|   |-- content.js           # ~2300 lines: selection tracking, floating button, menus,
|   |                        #   overlay cards, text replacement, Shadow DOM host
|   `-- overlay.css          # Styles injected INTO the shadow root via fetch()
|-- sidepanel/                # Page Tools (Summarize / Smart Translate / Explain the
|                             #   active tab) -- opened via chrome.sidePanel, registered
|                             #   with chrome.sidePanel.setPanelBehavior({openPanelOnActionClick: true})
|                             #   in background/service-worker.js. Replaced the old Quick
|                             #   Ask chat popup (both the action.default_popup and the
|                             #   later standalone-window versions): a side panel is
|                             #   docked to the browser window and doesn't force-close on
|                             #   blur, so it never had the ibus/Super+Space IME bug those
|                             #   two popup mechanisms did.
|-- settings.{html,js,css}   # Options dashboard: providers, languages, theme, usage stats
|-- lib/
|   |-- design-tokens.css    # Canonical --omni-* custom properties (see docs/design-system/MASTER.md)
|   |-- design-system.css    # Shared component classes: .ds-icon-btn, .ds-btn-*, .ds-spinner, .ds-card, .ds-surface, .ds-pill, .ds-field, .ds-shimmer, body.ds-backdrop (see docs/design-system/MASTER.md)
|   |-- ai-service.js        # Action functions (improveText, translateText, ...) +
|   |                        #   generateContent() dispatcher
|   |-- ai-providers.js      # AI_PROVIDERS registry: models, key-setting names, routing
|   |-- providers/           # gemini.js, openai.js, groq.js, anthropic.js, custom-gateway.js, index.js
|   |-- history.js           # History + usage stats (storage.local)
|   |-- i18n.js              # Shared i18n wrapper (web_accessible_resource)
|   |-- languages.js         # Translation language registry (43 codes): single source
|   |                        #   of truth for prompt names + the Settings pickers;
|   |                        #   UI_LOCALE_CODES lists the _locales/ dirs that ship
|   |-- storage.js           # Typed owner for the remaining Storage Map keys (languages, API keys/model/preset, custom-gateway config, settings bag)
|   `-- theme-manager.js     # Theme apply/broadcast (storage.sync: omni_ai_theme)
|   |-- sidebar-chat.js      # Sidebar Chat helpers: buildChatPrompt() (page context + history
|   |                        #   + user message; PAGE_CONTEXT_MAX_CHARS = 8000) shared by SW + UI
|   `-- omni-chat-port.js    # Streaming chat Port handler: wires chrome.runtime Port "omni-chat"
|                            #   to the streaming provider; pure logic + injected deps (testable)
|-- _locales/                # chrome.i18n messages
|-- scripts/publish.sh       # Strips manifest "key", zips dist/
`-- tests/                   # Jest 30 + jsdom + tests/helpers/chrome-mock.js (`npm test`)
```

### Message Protocol

Content script ⇄ service worker (`chrome.tabs.sendMessage` / content `runtime.onMessage`):

| Type                     | Direction           | Purpose                                                                                                                                                                                                                         |
| ------------------------ | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `GET_SELECTION`          | bg → content        | Return `{ selection, isInput }` for the current selection                                                                                                                                                                       |
| `PROCESSING_START`       | bg → content        | Open the card in its loading state `{ action? }`; the action names the header, absent means the generic "Working…" header                                                                                                       |
| `SHOW_RESULT`            | bg → content        | Render result card `{ action, result, error?, originalText?, isInput? }`; `error: true` (or an `"Error: "` prefix) opens the error state; dropped when it answers a keyboard command or retry whose card was closed or moved on |
| `REPLACE_SELECTION`      | bg → content        | Swap selection with the AI result                                                                                                                                                                                               |
| `SHOW_QUICK_ASK_OVERLAY` | bg → content        | Open Quick Ask overlay (keyboard command)                                                                                                                                                                                       |
| `SHOW_QUICK_ACTION_MENU` | bg → content        | Open the quick-action menu at the current selection (Alt+O), same menu the floating icon's click opens; no-ops if there's no selection                                                                                          |
| `THEME_CHANGED`          | bg → all tabs       | Re-read theme after `omni_ai_theme` sync change                                                                                                                                                                                 |
| `GET_PAGE_CONTENT`       | sidepanel → content | Page content for the side panel's Page Tools actions (`sidepanel.js` `getActivePageContent()`)                                                                                                                                  |
| `RERUN_ACTION`           | content → bg        | Retry of a worker-run result `{ action, text, isInput }`; the worker re-runs it, replies `{ success }` synchronously, then sends `SHOW_RESULT` to the sender frame                                                              |

Side panel/settings ⇄ service worker (`chrome.runtime.sendMessage`; handler MUST return `true` for async!):

| Type              | Purpose                                                                                                                                                                                                |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `QUICK_ASK`       | In-page Quick Ask overlay query (no default shortcut, so bind it at `chrome://extensions/shortcuts`, or use right-click "Ask Omni AI"), sent from `content.js`'s `handleAskAction()`, not from a popup |
| `WRITING_ACTION`  | Action request with explicit text                                                                                                                                                                      |
| `QUICK_ACTION`    | Floating-menu actions (translate / smart_translate / grammar / rephrase / tone / …), also used by the side panel's Page Tools buttons (summarize / smart_translate / explain)                          |
| `VALIDATE_CONFIG` | Test provider credentials with a tiny prompt                                                                                                                                                           |
| `LIST_MODELS`     | Fetch one provider's model catalog (`{ provider, key?, baseUrl?, keyless? }`); the reply carries `{ success, models, truncated, fetchedAt, cached }`                                                   |
| `GET_API_KEY`     | Read Gemini key                                                                                                                                                                                        |

**Rule**: any `onMessage` listener case that responds asynchronously MUST `return true` immediately. A missing `return true` silently drops the response _and_ falls through to the next `case` (a bug of exactly this shape has shipped here before).

### Provider System

- Registry: `AI_PROVIDERS` in `lib/ai-providers.js`: each entry declares `id`, `name`, `keySetting` (storage key of its API key), and `models[]`.
- Routing: `getProvider(modelId)` in `lib/providers/index.js` looks the model up in `AI_PROVIDERS` (via `getProviderByModel()`) and returns that provider's module. Model IDs are not required to follow any naming convention. `custom-gateway` routes to the OpenAI-compatible gateway provider (SSE streaming + DeepSeek-style `reasoning_content` support).
- Every provider module exports `async generateContent(prompt, config)` where `config = { apiKey, model, maxTokens, temperature, topP, baseUrl? }`.
- Every provider module ALSO exports `async generateContentStream(prompt, config, onChunk, signal)`, the streaming entry point used by Sidebar Chat. It calls `onChunk(textChunk)` for each token/line and honors an `AbortSignal` (`signal`) for cancellation. `lib/providers/index.js`'s `generateContentStream()` is the dispatcher (same routing as `generateContent`) and throws if the resolved provider does not implement streaming.
- Sidebar Chat wiring: `sidepanel/sidepanel.js` opens a `chrome.runtime.connect({ name: "omni-chat" })` Port; the service worker's `onConnect` listener hands the Port to `createOmniChatHandler()` from `lib/omni-chat-port.js`, which resolves chat config via `getChatConfig()` and streams the reply from `generateContentStream()`. `lib/sidebar-chat.js` `buildChatPrompt()` assembles page context (capped at `PAGE_CONTEXT_MAX_CHARS = 8000`) + history + the latest message.
- Custom models use the `-custom` suffix convention; the actual model name comes from storage (`customModelName` / `customGatewayModelName`).
- Listing: every provider module also exports `async listModels(config)` returning `{ models, truncated }`, where each model is `{ id, label, createdAt, state, methods }`. `listModels(providerId, config)` in `lib/providers/index.js` dispatches through the same `MODULES` map and throws for an id that is not in it (a listing call carries a credential, so it never falls back to Gemini). Anthropic and Gemini paginate; every listing call stops at `LIST_PAGE_CAP` (5) and reports `truncated`. The wire calls live in `lib/providers/model-listing.js` (shared by the OpenAI-shaped trio) so the Provider Pattern rule keeps holding.
- Catalog: `lib/model-catalog.js` holds the pure logic (chat filters `CHAT_ID_RULES`, ranking and dedupe in `buildPickerModel`, the first view cut in `pickerRows` with `FIRST_VIEW` 12 and `FILTER_THRESHOLD` 30, `isCacheFresh`). Settings is provider first: a row of provider buttons, that provider's credentials, then its fetched models as radio buttons with More and a filter, and a custom model name field. A key or base URL blur sends `LIST_MODELS` only (the listing is the key check); Check configuration sends `VALIDATE_CONFIG`. No shipped model renders as a button: `AI_PROVIDERS[].models` is frozen and only maps stored shipped ids to their provider and API name, names fetched ids it knows, and keeps the `-custom` / `custom-gateway` entries the runtime routes through; `recommended` seeds the top of each list.
- Selection: `lib/model-selection.js` maps the Settings choice onto the storage keys and back (`selectionFromStored`, `selectionToStored`). A typed name saves the provider's custom entry plus `customModelName` / `customGatewayModelName`; a button saves its API name; a saved model still selected is written back byte for byte, always with `apiProvider`. A provider chosen with no model makes Save refuse the whole provider card (model, keys, base URL), so an edit for a model not chosen yet never changes what the saved model runs on; preferences still save.
- Setup walkthrough: `npm run demo:setup` (`scripts/record-setup-demo.cjs`, needs ffmpeg) re-records `docs/assets/ai-model-setup.gif`, the README's AI model setup capture, against stubbed providers. Re-run it whenever the AI provider card in Settings changes.
- Fixtures: `npm run capture:models` (`scripts/capture-model-fixtures.mjs`) rewrites `tests/fixtures/models/<provider>.json` from a live response, keeping the first five entries verbatim and skipping a provider whose key is not in the environment. It never prints or stores a key. Run it after a provider changes its payload; `tests/lib/providers/captured-fixtures.test.js` pins the OpenAI-compatible normalizer against the captured OpenRouter payload.
- Cache: one `chrome.storage.local` key `modelCatalog`, `{ [providerId]: { fetchedAt, models, truncated, baseUrl? } }`, owned by `getModelCatalogCache` / `setModelCatalogCache` in `lib/storage.js` (writes are chained, so concurrent listings never drop an entry), seven day TTL. The `LIST_MODELS` message takes `{ provider, key?, baseUrl?, keyless? }` and refreshes exactly one provider per call; `keyless` (Custom Gateway only, sent while its key field is empty) lists the given URL with no key, never the stored one. Only a listing made with the saved credential is cached (`cached: true` in the reply); a Custom Gateway entry records its `baseUrl` and Settings ignores it once the saved URL differs. A caller supplied `baseUrl` is used only with a caller supplied key, or when no key exists at all, so a stored key never reaches a host the caller chose and a typed key never reaches the old gateway.

### Storage Map (the contract)

| Area      | Keys                                                                                                                                                                                                                                                               |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `sync`    | `primaryLanguage`, `defaultLanguage`, `omni_ai_theme`                                                                                                                                                                                                              |
| `local`   | `geminiApiKey`, `openaiApiKey`, `groqApiKey`, `anthropicApiKey`, `customGatewayApiKey`, `apiModel`, `apiProvider`, `modelCatalog`, `currentPreset`, `customGatewayBaseUrl`, `customGatewayModelName`, `customModelName`, history/stats keys (see `lib/history.js`) |
| `session` | `omni_ai_active_frame_<tabId>` (most recently focused editor frame for command routing)                                                                                                                                                                            |

---

## 🛠️ Common Operations

### Adding a New AI Provider

1. Create `lib/providers/[name].js` exporting `generateContent(prompt, config)`.
2. Register it in `lib/providers/index.js`: import the module and add one line to the `MODULES` map (`providerId: Module`).
3. Add the registry entry (models + `keySetting`) to `AI_PROVIDERS` in `lib/ai-providers.js`.
4. Export `listModels(config)` from the module, route it through `MODULES`, and add that provider's keep/drop rule to `CHAT_ID_RULES` in `lib/model-catalog.js`. Add a `recommended` id to the registry entry. Do **not** add entries to `models[]`: that array is frozen and only carries ids this extension has already shipped.
5. Add tests under `tests/lib/providers/`.

### Adding a Writing Action (e.g. "Simplify")

1. Add the action function/prompt in `lib/ai-service.js` (system prompts live in `getSystemPrompt()`).
2. Route it in `handleQuickAction()` in `background/service-worker.js`.
3. Add the button + icon to `buildMenuMarkup()` in `content/content.js` (called by `renderMenuState()`; `showQuickActionMenu()` only opens the surface).
4. Add display-name mapping and i18n keys in `_locales/*/messages.json`.

### Adding a Translation Language

1. Add one `{ code, name, native }` entry to `lib/languages.js`, keeping the array sorted by `name`.
2. Run `env -u NODE_ENV npx jest tests/lib/languages.test.js`; the count assertion and the sort assertion both fail until the entry is right.
3. Nothing else needs touching: the Settings pickers, the prompt names and the overlay labels all read that one list. The language's display name is reference data and deliberately does not get an `_locales` key; see core directive 7.

### Editing Content-Script UI

All markup/styles live inside the Shadow DOM root. To style: use the shared `--omni-*` tokens (`lib/design-tokens.css`) and `.ds-*` component classes (`lib/design-system.css`) where possible, and edit `content/overlay.css` for overlay-specific rules (fetched into the shadow root along with the two shared files, so keep it self-contained and free of any reliance on page styles). Keep the `.omni-ai-*` class prefix inside the shadow tree.

---

## 🧪 Testing & Verification

```bash
npm test                  # Jest 30 (jsdom + the shared chrome mock in tests/helpers/)
bash scripts/publish.sh   # Build zip into dist/ (strips the dev key)
```

- Tests import ES modules through babel-jest; `jest.setup.js` installs `tests/helpers/chrome-mock.js` as the global `chrome`.
- When you change prompt wording in `lib/ai-service.js`, update `tests/lib/ai-service.test.js` **in the same commit**, because its assertions are exact substrings.

### Manual smoke checklist (load unpacked)

- [ ] Selection floating button appears; menu opens on plain pages AND inside inputs/textareas/contenteditable editors
- [ ] Replace works for both plain inputs and rich editors
- [ ] Context-menu items (Translate / Rephrase / Add Emoji / Summarize / Ask Omni AI) show result cards; Ask opens the Quick Ask overlay instead
- [ ] Keyboard shortcuts fire (Alt+O quick-action menu, Alt+R rephrase, Alt+T translate, Alt+F grammar). Chrome only auto-binds up to 4 declared `suggested_key` shortcuts per extension, so `manifest.json`'s `commands` is deliberately kept at exactly 4 so all of them actually work on install; don't add a 5th `suggested_key` without reading `docs/FOLLOWUPS.md` #8 first (Playwright's test Chromium channel hangs loading the extension past that limit). `quick_ask` (Alt+A) gave up its default binding to make room for `quick_menu`'s Alt+O. It's still a fully working command, just not auto-bound; users assign it manually at `chrome://extensions/shortcuts` if they want it.
- [ ] Settings save/reload round-trips (keys stay local, languages/theme stay sync)
- [ ] Provider "Validate" passes for at least Gemini + Custom Gateway
- [ ] Clicking the toolbar icon opens the side panel (not a popup or a new window); Summarize/Smart Translate/Explain work against a real page and the panel stays open across tab switches
- [ ] Floating button and result card stay fully on-screen when a selection/focus is near each of the four viewport edges (regression check for the design-system plan's clampToViewport fix)
- [ ] "Back" button returns to the action menu after both a click-triggered AND a keyboard-shortcut-triggered (Alt+R/T/F) result
- [ ] Service worker console clean after idle (no unhandled promise rejections)

### Pre-Push Gate (mandatory, mirrors the GitHub pipeline)

`master` is branch-protected: a PR cannot merge unless **both** CI checks are
green (`verify`: typecheck → lint → format:check → test:coverage, and
`e2e (playwright)`) and the branch is up to date with `master`. This is not a
formality: an agent MUST run the **local equivalent of the full pipeline** and
confirm it is green _before_ pushing any code to GitHub. Do not push and hope CI
catches it.

Local gate (must all pass before `git push`):

1. `npm run verify`: `tsc --noEmit` (typecheck) + ESLint (`--max-warnings 0`) +
   Prettier (`--check`) + Jest coverage (`./lib/providers/` functions ≥ 65%).
2. `npx playwright test`: the Playwright E2E suite (extension loads in MV3,
   side panel, smoke). Needs `npx playwright install chromium` once.
3. Only after BOTH are green may the agent push the feature branch and
   open/update the PR.

If either is red locally, fix the root cause and re-run; never push a known-red
state. The CI job commands in `.github/workflows/ci.yml` are the source of truth
for the exact invocations; keep them in sync with this gate.

---

## 🚀 Dev Loop & Tooling (speed)

- **Load unpacked** from `chrome://extensions` (dev mode). After edits: refresh the extension card (service worker / manifest changes) and reload target tabs (content-script changes). There is no HMR by default; see `docs/DEV-TOOLING.md` for the recommended speed stack (auto-reload, lint, typecheck, E2E).
- The `manifest.json` `"key"` field pins a stable extension ID in dev; `scripts/publish.sh` strips it for store builds. Never change `key` casually.
- Debugging surfaces: SW inspector via `chrome://extensions` → "Inspect views: service worker"; content-script logs in page DevTools console (filter `[Omni AI]`).

## 📦 Release Flow

1. Bump `version` in `manifest.json` (+ `package.json`), update `CHANGELOG.md`, and update the version badge in `README.md` (`img.shields.io/badge/version-X.Y.Z-blue`), the only remaining hardcoded copy; nothing enforces it matches. (`settings.html`'s displayed version is read live from `chrome.runtime.getManifest().version` in `settings.js` `init()`. Don't hardcode it there again.) In `CHANGELOG.md`, rename the `## [Unreleased]` heading to `## [X.Y.Z] - <date>` at release time and leave no empty `Unreleased` heading above it, which is the shape every released section in that file already has.
2. `npm run verify` + `npx playwright test` + `bash scripts/publish.sh` (confirms `dist/omni-ai-vX.Y.Z.zip` builds cleanly and the dev `manifest.json` (including its pinned `"key"`) is restored afterward).
3. Land the version bump on `master` through a pull request (branch `chore/release-vX.Y.Z`). A direct push is rejected, verified on the v2.5.0 release: `GH006: Protected branch update failed` with `Changes must be made through a pull request` and `2 of 2 required status checks are expected`, because branch protection requires a PR and both checks even for admins. Then, with `master` checked out and up to date, `git tag -a vX.Y.Z -m "Release vX.Y.Z"` and `git push origin vX.Y.Z`. The tag push triggers `.github/workflows/release.yml`, which builds the store zip and publishes the GitHub Release automatically; do not run `gh release create` manually.
4. Before uploading, check `docs/CHROME_WEBSTORE_LISTING.txt` and `docs/PERMISSION_JUSTIFICATIONS.txt` against what actually changed: the feature list, the keyboard shortcuts, the context-menu items, the language counts (43 translation languages in `lib/languages.js`, 52 interface locales in `UI_LOCALE_CODES`), and the permission set. Update both in the same commit if they drifted. The listing is the source of truth for the CWS dashboard fields and nothing enforces it stays in sync, the same class of drift as the hardcoded version strings in step 1.
5. Upload the built zip to the Chrome Web Store dashboard when ready to ship publicly (not automated; see the commented CWS upload block in `release.yml` for wiring it up), pasting `docs/CHROME_WEBSTORE_LISTING.txt`'s content into the description field if it changed.

---

## ⚠️ Known Issues (fix on sight; do not copy these patterns)

- **Never add `background.scripts` to `manifest.json`.** It is an MV2-only key; Chrome refuses to load an MV3 manifest that declares it alongside `background.service_worker`, with exactly the error `'background.scripts' requires manifest version of 2 or lower`. It was added once to silence `web-ext lint`'s `BACKGROUND_SERVICE_WORKER_NOFALLBACK` warning, which is Firefox-only, non-blocking (`continue-on-error: true` in `.github/workflows/ci.yml`), and already ruled inapplicable to this Chrome-only MV3 extension (see `tests/eslint-config.test.js`'s "verify script runs format:check but not lint:webext" test). `tests/manifest.test.js` guards against this regressing again.

- **`chrome://extensions/shortcuts` ignores `commands._execute_action.description`.** Confirmed by loading the unpacked extension in Playwright and inspecting the real page: no matter what string is set there (`manifest.json`), Chrome always renders the reserved `_execute_action` row with its own built-in label ("Activate the extension" in en-US), grouped under the extension's name/icon heading above it. Only the other, non-reserved `commands` entries (`quick_ask`, `quick_rephrase`, …) show a custom description. `manifest.json`'s `_execute_action.description` and the matching row in `settings.html`'s own shortcuts list are still worth keeping accurate (the latter IS rendered as written, since it's our own markup, not Chrome's native page). Just don't expect editing that manifest string to change anything on Chrome's own shortcuts page, and don't go looking for it there under the description text.

---

## ✅ Agent Checklist (before you finish)

- [ ] No framework imports, no bundler assumptions; files still load raw in the browser
- [ ] New UI renders inside the Shadow DOM root using tokens (`--omni-accent`, `--omni-glass-bg`, …) from `lib/design-tokens.css` / components from `lib/design-system.css`. Never hardcode colors
- [ ] Every new `onMessage` case that replies asynchronously returns `true`
- [ ] Text replacement verified for `input` + `textarea` + `contenteditable`
- [ ] Every user-facing string goes through i18n (`_locales/en/messages.json`), zero hardcoded visible text
- [ ] `npm test` green; no leftover `console.log`s (warnings/errors OK)

---

_Maintained by ddtcorex with AI coding agents. Keep this file accurate. It is the single source of truth for agents working on Omni AI._

# KoreForge.Jex.Vue — Specification

**Status**: Draft v0.1 — design only, implementation not started.

## 1. Overview

`KoreForge.Jex.Vue` is a Vue 3 component library that provides a complete authoring, testing, and runtime-introspection UI for Jex scripts. It is a sibling of [KoreForge.Scripts.Vue](../../KoreForge.Scripts.Vue/doc/specification.md): where `Scripts.Vue` is generic script-management UI (CRUD + history + tester), `Jex.Vue` adds Jex-aware authoring features (semantic syntax highlighting, Jex-specific completions, runtime model inspection, shadow-test result viewers).

It is consumed by:

- The [`KoreForge.Monitoring.Shell`](../../KoreForge.Monitoring.Shell/doc/specification.md) (registered as the `jexScripts` capability component).
- Any application built on `KoreForge.Jex` that wants a drop-in Jex authoring panel.

### Design Goals

1. **Jex-first** — Components understand Jex grammar, types, identifier resolution, and runtime profile concepts.
2. **Reusable beyond the shell** — Any Vue 3 app using `KoreForge.Jex` (NuGet) can embed these panels via standalone routes.
3. **Composable** — Headless composables underlie every component. Apps with their own UI library (DevExtreme, Vuetify, PrimeVue) can use the composables and skip the default markup.
4. **Real-time aware** — Subscribes to the monitoring SignalR hub for live runtime-model and script-evaluation telemetry.
5. **Single source of grammar** — The TextMate grammar and language configuration are imported from `KoreForge.Jex.VSCodeExtension`. There is exactly one place where Jex syntax is defined.

### Package Identity

| Field | Value |
|-------|-------|
| NPM Name | `@koreforge/jex-vue` |
| Repository | `eco-web/KoreForge.Jex.Vue` |
| License | MIT |
| Vue Version | `^3.5.0` |
| Build Tool | Vite (library mode) |
| Backend | `KoreForge.Jex` (NuGet), `KoreForge.Scripts` (for persistence), `KoreForge.Monitoring.AspNetCore` (for runtime metadata) |

## 2. Architecture

```
@koreforge/jex-vue
├── composables/                  ← Headless logic
│   ├── useJexEditor              ← Single-script editing with Jex compiler hooks
│   ├── useJexCompiler            ← Calls /jex/compile, returns diagnostics
│   ├── useJexShadowTest          ← Submits scripts for shadow execution against live data
│   ├── useJexRuntimeModel        ← Queries /monitoring/runtime-model
│   └── useJexScriptApi           ← Thin wrapper over @koreforge/vue-scripts API
├── components/
│   ├── JexScriptPanel            ← Self-contained list + edit + test for a script set
│   ├── JexEditorPanel            ← Full-screen Monaco editor for a single script
│   ├── JexTestPanel              ← Shadow-test runner with input/output viewers
│   ├── JexResultViewer           ← Pretty-prints a JexTestResult (reusable)
│   └── JexRuntimeModelPanel      ← Live runtime-model viewer (loaded model, profiles)
├── language/                     ← Monaco language registration
│   ├── jex.tmLanguage.json       ← Re-exported from KoreForge.Jex.VSCodeExtension
│   ├── language-configuration.json
│   └── registerJex.ts            ← Hooks Jex into a Monaco instance
└── theme/
    └── default.css
```

### 2.1 Two-Layer Design

**Layer A — Composables** return reactive state and methods. No DOM.

```typescript
import { useJexEditor } from '@koreforge/jex-vue'

const { content, diagnostics, isCompiling, save } = useJexEditor({
  endpoint: '/monitoring/scripts/ingest',
  scriptId: 42
})
```

**Layer B — Default components** wire the composables to Monaco-backed UI.

```vue
<JexScriptPanel
  endpoint="/monitoring/scripts/ingest"
  scriptSet="IngestClassifier"
  :editable="true"
  :testable="true"
  shadowTestEndpoint="/monitoring/shadow-test/ingest"
/>
```

### 2.2 Relation to KoreForge.Scripts.Vue

`KoreForge.Jex.Vue` depends on `@koreforge/vue-scripts` as a peer dependency for the underlying script CRUD/history/test composables. It adds:

- A registered `jex` Monaco language with TextMate-based syntax highlighting and completions.
- Jex-specific diagnostic shapes (`JexDiagnostic` extends `CompilationDiagnostic` with `expressionKind`, `expectedType`, `actualType`).
- Shadow-test integration that submits the candidate script against live production traffic and collects pass/fail/divergence results from the SignalR hub.
- A runtime-model viewer (which loaded model version, which profiles are active, last reload time).

## 3. Components

### 3.1 JexScriptPanel

Self-contained panel for managing a named set of Jex scripts on a backend endpoint.

**Props:**

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `endpoint` | `string` | required | Base URL for the script set, e.g. `/monitoring/scripts/ingest` |
| `scriptSet` | `string` | required | Display label for the set |
| `editable` | `boolean` | `false` | Show save controls |
| `testable` | `boolean` | `false` | Show test panel and Run button |
| `shadowTestEndpoint` | `string?` | — | Endpoint for shadow tests against live data |
| `theme` | `'light' \| 'dark' \| 'auto'` | `'auto'` | Theme override |

**Events:**

| Event | Payload | Description |
|-------|---------|-------------|
| `@scriptSaved` | `{ id, version }` | Script saved successfully |
| `@testStarted` | `{ sessionId }` | Shadow test execution begun |
| `@testComplete` | `{ sessionId, result }` | Shadow test complete |

**Behaviour:**

- The panel is fully self-fetching. It calls `GET {endpoint}/list` on mount, paginates the script list, and loads selected scripts on demand.
- Save is gated on a successful compile; compile errors block saving and are highlighted in the editor gutter.
- The test panel runs against either persisted scripts (by id) or unsaved content (`POST {endpoint}/test`).
- Shadow tests open a SignalR connection to the configured hub URL, join a session group, and stream divergence events into the result viewer.

### 3.2 JexEditorPanel

A full-screen Monaco editor for a single script with no surrounding chrome. Used when the host application wants its own list/navigation surface.

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `scriptId` | `number?` | — | Persisted script to load |
| `content` | `string?` | — | Inline content (overrides scriptId) |
| `apiBaseUrl` | `string` | required | KoreForge.Scripts API base |
| `language` | `string` | `'jex'` | Monaco language id |
| `height` | `string` | `'100%'` | Editor height |
| `readOnly` | `boolean` | `false` | Disable editing |

### 3.3 JexTestPanel

Side-by-side input/output runner with shadow-test toggle.

| Prop | Type | Description |
|------|------|-------------|
| `scriptId` | `number?` | Persisted script id |
| `content` | `string?` | Ad-hoc content |
| `endpoint` | `string` | Base endpoint (test or shadowTest) |
| `mode` | `'unit' \| 'shadow'` | Default `unit` |

### 3.4 JexResultViewer

Pretty-prints a `JexTestResult`:

- **Output JSON** with collapsible nodes.
- **Diagnostics list** (errors/warnings/info) with file/line links that emit `@goto-line`.
- **Execution timing** (compile + execute).
- **Shadow divergence summary** when the result came from a shadow test.

### 3.5 JexRuntimeModelPanel

Calls `GET /monitoring/runtime-model` and renders:

```
Runtime Model v42      Loaded 2026-04-30 11:03 UTC
─────────────────────────────────────────────
Profiles (7)                              Active
  IngestClassifier  (3 scripts)              ✓
  OutputTransformer (2 scripts)              ✓
  AuditFilter       (1 script)               
  ...
```

Auto-refreshes when a `RuntimeModelChanged` SignalR event arrives.

## 4. Composables

### 4.1 useJexEditor

```typescript
interface UseJexEditorOptions {
  endpoint: string
  scriptId?: number
  scriptName?: string
  autoCompileMs?: number   // default 800
}

interface UseJexEditorReturn {
  content: Ref<string>
  diagnostics: Ref<JexDiagnostic[]>
  isCompiling: Ref<boolean>
  isSaving: Ref<boolean>
  isDirty: ComputedRef<boolean>
  save(comment?: string): Promise<ScriptRecord>
  compile(): Promise<JexCompilationResult>
  reset(): void
}
```

### 4.2 useJexCompiler

Pure compile-only client. Submits `{ content, language: 'jex' }` to `POST {apiBaseUrl}/compile` and returns a `JexCompilationResult`.

### 4.3 useJexShadowTest

```typescript
interface UseJexShadowTestOptions {
  endpoint: string
  hubUrl: string
}

interface UseJexShadowTestReturn {
  sessionId: Ref<string | null>
  status: Ref<'idle' | 'running' | 'completed' | 'failed'>
  result: Ref<JexShadowTestResult | null>
  start(scriptId: number, durationSeconds: number): Promise<void>
  cancel(): Promise<void>
}
```

The composable opens a SignalR connection, calls `POST {endpoint}/start`, joins the returned session group, listens for `Divergence` and `Completed` events, and resolves on completion.

### 4.4 useJexRuntimeModel

Returns the current loaded runtime model and refreshes on `RuntimeModelChanged` SignalR events.

## 5. Backend Contracts Consumed

`KoreForge.Jex.Vue` consumes these endpoints (provided by the application's `KoreForge.Monitoring.AspNetCore` capability registration):

| Endpoint | Purpose |
|---|---|
| `GET  {endpoint}/list` | List scripts in the configured script set |
| `GET  {endpoint}/{id}` | Load a single script |
| `PUT  {endpoint}/{id}` | Save a script (with optimistic concurrency) |
| `POST {endpoint}/compile` | Compile a script and return diagnostics |
| `POST {endpoint}/test` | Run a script against inline JSON input |
| `POST {shadowTestEndpoint}/start` | Start a shadow-test session |
| `POST {shadowTestEndpoint}/cancel` | Cancel a session |
| `GET  /monitoring/runtime-model` | Current loaded model snapshot |
| SignalR `/monitoring/hub` | `RuntimeModelChanged`, `ShadowDivergence`, `ShadowCompleted` events |

DTO types live in `@koreforge/jex-vue/types` and mirror the C# records in `KoreForge.Jex.Contracts` (planned NuGet package).

## 6. Theming

Inherits the `--kf-*` CSS custom properties defined by `@koreforge/vue-scripts`. Adds a small set of Jex-specific tokens:

```css
--kf-jex-keyword-color:    #c586c0;
--kf-jex-identifier-color: #9cdcfe;
--kf-jex-jsonpath-color:   #d7ba7d;
--kf-jex-function-color:   #dcdcaa;
--kf-jex-error-marker:     var(--kf-color-error);
--kf-jex-warning-marker:   var(--kf-color-warning);
```

## 7. Build & Distribution

Same Vite library-mode setup as `KoreForge.Scripts.Vue`. Externals:

- `vue`
- `monaco-editor`
- `@microsoft/signalr`
- `@koreforge/vue-scripts`

Published to `npmjs.org` as `@koreforge/jex-vue`. CI tag pattern: `KoreForge.Jex.Vue/v*`.

## 8. Non-Goals (v1)

- Multi-file Jex projects — single-script editing only.
- Visual rule designer — text editing only.
- Dependency graph between scripts — out of scope; belongs in the runtime model viewer if anywhere.
- Authoring outside the browser — no Electron, no SSR.

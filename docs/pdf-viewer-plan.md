> Planning document for the custom PDF viewer, written before implementation.

# Requirements

### Overview & Goals
The objective is to implement a robust, performant custom PDF viewer for the blanketi platform using EmbedPDF (`@embedpdf` 2.15.0) and PDFium WebAssembly. The current implementation is incomplete, uses unstable low-level engine calls and global engine caches, suffers from state leakage between Alpine.js and internal rendering, and fails to handle document virtualization and cleanup deterministically.

The goal is to adopt EmbedPDF's **Svelte headless components** inside an isolated Svelte island hosted within the existing Alpine.js and Laravel Blade architecture (Path A from the Runbook). This architecture ensures proper document lifecycle management, native virtualized page scrolling, robust zoom with cursor anchoring, high-contrast dark theme filtering, zero duplicate initialization, and deterministic disposal on destroy/remount.

### Scope
- **In Scope:**
  - Setup of Svelte 5 and `@sveltejs/vite-plugin-svelte` in Vite/Bun pipeline.
  - Svelte headless island (`PdfViewerIsland.svelte`) utilizing `@embedpdf/core/svelte`, `@embedpdf/engines/svelte`, `@embedpdf/plugin-scroll/svelte`, `@embedpdf/plugin-render/svelte`, `@embedpdf/plugin-zoom/svelte`, and `@embedpdf/plugin-document-manager/svelte`.
  - Host boundary architecture: Alpine component (`index.js`), host controller (`host-controller.js`), host state model (`host-state.js`), host theme manager (`host-theme.js`), and debug utilities (`debug.js`).
  - Viewport virtualization, page geometry management, and first-page readiness gating.
  - Toolbar controls (fit-page, fit-width, numeric zoom presets, dark/light/device theme toggle, fullscreen toggle).
  - Modifier-key wheel zoom (Ctrl/Cmd + wheel) with cursor-anchor preservation and debounced commit.
  - Document-only theme styling using SVG luminance inversion (`#invert-luminance`).
  - Safe error recovery, retry lifecycle, and complete resource teardown.
  - Removal of obsolete manual render loops, canvas conversion hacks, and module-global engine caches.
- **Out of Scope:**
  - Changes to Word document preview (`.doc`/`.docx` Google Drive viewer iframe fallback).
  - Backend PDF file serving or derived PDF generation logic in Laravel (`DerivedPdfService`, `TestViewController`).

### User Stories
- **As a student**, I want to view exam blanket PDFs smoothly on mobile and desktop so that pages load quickly and scroll naturally without freezing or crashing.
- **As a student**, I want to zoom in/out via toolbar buttons or Ctrl/Cmd + mouse wheel centered on my cursor so that I can read fine math equations clearly.
- **As a student**, I want to toggle between Light, Dark, and Device themes so that reading blankets in low-light environments does not strain my eyes.
- **As a student**, I want a clear loading and error interface with a retry button so that temporary network issues do not leave the viewer permanently broken.

### Functional Requirements
1. **Host & Toolbar UI:**
   - Display document title, zoom controls (zoom out, zoom in, zoom level indicator/select with Fit Page, Fit Width, 50%–400%), theme selector (Light, Dark, Device), and fullscreen toggle.
   - Alpine.js owns only host-level presentation state and controls; Svelte island manages internal PDFium rendering.
2. **Document Loading & Lifecycle:**
   - Sequential lifecycle: `idle` -> `booting` -> `loading-document` -> `preparing-layout` -> `rendering-first-page` -> `ready`.
   - `isReady: true` is emitted only after the first visible page finishes base rendering and has non-zero dimensions.
3. **Continuous Scrolling & Virtualization:**
   - Native continuous vertical scrolling over the entire document height.
   - Virtualization mounts only visible pages plus one viewport overscan above/below to conserve memory.
   - Only 1 wrapper element per page index (specifically `data-page-index="0"` count is exactly 1).
4. **Zoom & Gestures:**
   - Toolbar zoom updates visual scale and triggers high-resolution tile/layer re-render.
   - Ctrl/Cmd + wheel zooms with pointer anchoring and debounced rendering (180–220ms). Normal wheel scrolls natively.
5. **Theme Support:**
   - Respects user preference (`light`, `dark`, `device`) synced with the global `app-theme-changed` Alpine store.
   - Applies `#invert-luminance` SVG filter strictly to PDF render surfaces (`.pdf-doc-dark .pdf-page [data-pdf-render-surface]`).
6. **Error Handling & Teardown:**
   - Standardized error codes: `engine_boot_failed`, `worker_asset_failed`, `document_load_failed`, `unauthorized`, `unsupported_document`, `first_page_render_failed`.
   - Never exposes raw URLs, tokens, or stack traces in user-facing error UI.
   - Clean destruction: aborts render tasks, disconnects observers, unmounts Svelte island, and disposes PDFium worker.

### Non-Functional Requirements
- **Performance:** First page visible in < 500ms on local test files; bounded memory usage for 100+ page PDFs.
- **Accessibility:** Toolbar controls have proper `aria-label`, `role="toolbar"`, and `role="region"`.
- **Bundle & Tooling:** Uses Bun exclusively for package management; zero Vite compilation warnings.

# Technical Design

### Current Implementation
The existing implementation in `resources/js/pdf-viewer/` attempts a custom low-level integration with `@embedpdf` 2.15.0:
- `engine.js` creates an engine instance with a module-global `_engine` cache that interferes with teardown and remount.
- `registry.js` manages plugins manually and leaks internal plugin handles.
- `viewer-controller.js` contains uninitialized observer references, manual Blob URL / canvas drawing pipelines, and manual page render queues.
- `dom/layout.js`, `dom/toolbar.js`, and `zoom.js` contain legacy single-canvas and ad-hoc DOM manipulation routines.
- `resources/views/viewer.blade.php` embeds the viewer toolbar and container, but encounters synchronization issues with the underlying controller.

### Key Decisions
1. **Adopt Svelte Island Architecture (Path A):**
   - *Decision:* Mount a lightweight Svelte 5 island (`PdfViewerIsland.svelte`) into the viewer DOM element created by Alpine.
   - *Rationale:* Installed `@embedpdf` 2.15.0 packages directly export Svelte headless components and stores (`<EmbedPDF>`, `<Scroller>`, `<RenderLayer>`, `<PdfEngineProvider>`). This eliminates hundreds of lines of fragile manual virtualization, canvas pipelines, and engine management code.
2. **Strict Host Boundary & State Isolation:**
   - *Decision:* Alpine owns the outer UI shell (toolbar, fullscreen, loading/error modals) and communicates with the Svelte island solely via a unidirectional snapshot event bridge (`host-controller.js` -> `host-state.js`).
   - *Rationale:* Prevents Alpine reactivity from attempting to track large canvas/engine objects, which caused memory leaks and duplicate renders.
3. **Direct Raw Image Painting / Headless RenderLayer:**
   - *Decision:* Use EmbedPDF's headless `<RenderLayer>` and raw buffer rendering instead of `URL.createObjectURL` or `ImageBitmap` pipelines.
   - *Rationale:* Eliminates intermediate object URL allocations, memory leaks, and DOM image decoding delays.
4. **Luminance-Inversion Dark Mode Filter:**
   - *Decision:* Use SVG `#invert-luminance` filter scoped to `.pdf-doc-dark [data-pdf-render-surface]`.
   - *Rationale:* Preserves color fidelity of colored diagram annotations while dark-inverting white document backgrounds without touching toolbar UI.

### Proposed Changes
1. **Tooling & Build:**
   - Add `svelte` and `@sveltejs/vite-plugin-svelte` via Bun.
   - Update `vite.config.js` to compile `.svelte` files.
2. **Host Boundary (`resources/js/pdf-viewer/`):**
   - `index.js`: Exposes `initPdfViewer(config)` factory for Alpine.
   - `host-controller.js`: Instantiates/mounts `PdfViewerIsland`, handles lifecycle, forwards public actions (`zoomIn`, `setZoom`, `retry`, `destroy`), and updates Alpine state.
   - `host-state.js`: Pure data structure for host reactive state.
   - `host-theme.js`: Subscribes to `app-theme-changed` and persists PDF theme preferences.
   - `debug.js`: Scoped debug logger for lifecycle tracking.
   - `styles.css`: Viewer container, scroller, and dark mode filter styles.
3. **Svelte Island Subsystem (`resources/js/pdf-viewer/svelte/`):**
   - `PdfViewerIsland.svelte`: The headless viewer island wrapping `<PdfEngineProvider>`, `<EmbedPDF>`, `<Scroller>`, `<RenderLayer>`.
   - `embedpdf-adapter.js`: Encapsulates engine initialization (`createPdfiumWorkerEngine`), plugin bundle setup, and document loading.
   - `viewer-events.js` & `viewer-types.js`: Canonical types and snapshot emitters.
4. **Blade View Integration:**
   - Adjust `resources/views/viewer.blade.php` to provide the clean `x-ref="viewerRoot"` container and toolbar bindings.
5. **Legacy Cleanup:**
   - Remove obsolete files (`dom/layout.js`, `dom/toolbar.js`, `zoom.js`, `engine.js`, `registry.js`, `viewer-controller.js`).

### Data Models / Contracts

#### Host State Contract (`host-state.js`)
```javascript
export function createInitialPdfHostState(config = {}) {
    return {
        lifecycleState: 'idle', // 'idle' | 'booting' | 'loading-document' | 'preparing-layout' | 'rendering-first-page' | 'ready' | 'error' | 'destroying' | 'destroyed'
        isLoading: true,
        loadingMessage: 'Starting PDF viewer',
        isReady: false,

        errorType: null,
        errorMessage: '',
        canRetry: false,

        currentPage: 0,
        pageCount: 0,

        zoomLevel: 1,
        zoomMode: 'fit-page',
        isAtMinZoom: false,
        isAtMaxZoom: false,

        pdfTheme: config.theme ?? 'device',
        docTitle: config.title ?? '',
        isFullscreen: false,
    };
}
```

#### Viewer Adapter Interface (`embedpdf-adapter.js`)
```typescript
export interface ViewerAdapter {
    init(): Promise<void>;
    openDocument(input: { url: string; documentId?: string }): Promise<void>;
    zoomIn(): Promise<void>;
    zoomOut(): Promise<void>;
    setZoom(value: number | 'fit-page' | 'fit-width'): Promise<void>;
    setTheme(mode: 'light' | 'dark' | 'device'): Promise<void>;
    destroy(): Promise<void>;
}
```

### Components
- **`initPdfViewer` (Alpine Component):** Reactive shell managing toolbar UI, fullscreen toggle, loading spinner, and error overlay.
- **`PdfHostController` (JS Host Controller):** Mounts and controls the Svelte island, manages retry and teardown, dispatches events.
- **`PdfViewerIsland.svelte` (Svelte Component):** Headless rendering host managing EmbedPDF engine, scroller, virtualized pages, and readiness detection.
- **`embedpdf-adapter` (Adapter Module):** Interfaces with `@embedpdf/engines`, `@embedpdf/core`, and plugin packages.

### File Structure
```text
resources/
├── js/
│   ├── app.js                           # Alpine initialization and global theme store
│   ├── viewer/
│   │   └── embedpdf.js                  # Outer page wrapper (delegates to inner viewer)
│   └── pdf-viewer/
│       ├── index.js                     # Alpine component factory
│       ├── host-controller.js           # Host lifecycle and Svelte mounting controller
│       ├── host-state.js                # Host state initialization helper
│       ├── host-theme.js                # Theme synchronization
│       ├── debug.js                     # Structured logger
│       ├── styles.css                   # Scoped viewer CSS & dark mode styling
│       └── svelte/
│           ├── PdfViewerIsland.svelte   # Svelte headless island component
│           ├── embedpdf-adapter.js      # EmbedPDF engine/plugin configuration
│           ├── viewer-events.js         # Event emission and error formatting
│           └── viewer-types.js          # Shared types and constants
└── views/
    ├── viewer.blade.php                 # Blade template with toolbar & viewer mount point
    └── components/
        └── pdf-dark-filter.blade.php    # SVG #invert-luminance filter definition
```

### Architecture Diagram
```mermaid
graph TD
    subgraph Blade ["Laravel Blade View (viewer.blade.php)"]
        Toolbar["Toolbar UI & Controls"]
        MountRoot["Viewer Root Container (x-ref='viewerRoot')"]
        Overlays["Loading & Error Overlays"]
    end

    subgraph AlpineHost ["Alpine.js Host Layer (pdf-viewer/index.js)"]
        HostState["Host State (host-state.js)"]
        HostCtrl["Host Controller (host-controller.js)"]
        ThemeSync["Theme Sync (host-theme.js)"]
    end

    subgraph SvelteIsland ["Isolated Svelte Island (svelte/PdfViewerIsland.svelte)"]
        Adapter["EmbedPDF Adapter (embedpdf-adapter.js)"]
        EmbedPDFComp["<EmbedPDF> Provider"]
        ScrollerComp["<Scroller> (Virtualization)"]
        RenderComp["<RenderLayer> (Raw Page Surfaces)"]
    end

    subgraph EmbedPDFCore ["@embedpdf Runtime & Plugins"]
        Engine["PDFium WASM Worker Engine"]
        Plugins["DocManager + Scroll + Render + Zoom + Viewport Plugins"]
    end

    Toolbar -->|User Actions| HostCtrl
    HostState -.->|Binds UI| Toolbar
    HostState -.->|Binds UI| Overlays
    HostCtrl -->|Mount / Manage| SvelteIsland
    SvelteIsland -->|Emit Snapshots| HostCtrl
    HostCtrl -->|sync(nextState)| HostState
    ThemeSync -->|Theme change| HostCtrl

    SvelteIsland -->|Uses| Adapter
    Adapter -->|Configures| EmbedPDFComp
    EmbedPDFComp --> ScrollerComp
    ScrollerComp --> RenderComp
    Adapter --> Engine
    Adapter --> Plugins
    Plugins --> RenderComp
```

### Risks & Mitigations
- **Risk:** Svelte 5 build incompatibility with Vite 8 / Laravel Vite plugin.
  - *Mitigation:* Verified in Gate 2 with isolated smoke test before implementing viewer code; `@sveltejs/vite-plugin-svelte` supports modern Vite.
- **Risk:** Memory leaks from retained PDFium worker or active render jobs on navigation / retry.
  - *Mitigation:* Strict sequential cleanup in `host-controller.js` and `PdfViewerIsland.svelte` destroying render tasks, observers, Svelte instances, and PDFium worker.
- **Risk:** Duplicate page 0 mounting during initial layout calculation.
  - *Mitigation:* Virtualized `<Scroller>` from `@embedpdf/plugin-scroll` manages page lifecycle deterministically without ad-hoc manual page insertions.

# Testing

### Validation Approach
Verification will follow the runbook's stop/go gates with automated test execution, production bundle verification, and systematic checks across document types and viewer features.

### Key Scenarios
1. **Single-Page PDF Rendering:**
   - Document loads, spinner transitions to visible page, and `lifecycleState` becomes `ready`.
   - DOM check verifies exactly 1 page wrapper (`document.querySelectorAll('.pdf-page[data-page-index="0"]').length === 1`).
2. **Multi-Page & Long Document Virtualization:**
   - 20+ page and 100+ page test PDFs scroll smoothly without jank.
   - Mounted page count stays bounded (visible pages + 1 viewport overscan).
3. **Zoom & Gestures:**
   - Preset buttons and dropdown (Fit Page, Fit Width, 50%–400%) adjust visual scale and render crisp text.
   - Ctrl/Cmd + wheel zooms with pointer anchoring and commits high-res render after debounce.
   - Normal wheel scrolls natively without triggering zoom.
4. **Theme Toggling:**
   - Switching between Light, Dark, and Device correctly applies `.pdf-doc-dark` and `#invert-luminance` to canvas surfaces without darkening toolbars.
5. **Error & Retry Handling:**
   - Invalid or 404 file URLs show the error UI with user-friendly Serbian message ("Pokušajte ponovo").
   - Clicking Retry tears down the previous state and re-executes clean initialization.
6. **Teardown & Navigation:**
   - Unmounting the component cleanly terminates the PDFium worker without orphaned background tasks.

### Edge Cases
- Rapid zoom cycling (repeated wheel input during pending debounce) — verifies job cancellation / generation invalidation.
- Container resize during custom vs fit zoom modes — verifies `ResizeObserver` re-anchors fit modes while preserving custom numeric zoom.
- Fast component unmount while first page is still loading — verifies unmount during `loading-document` does not throw unhandled promise rejections.

### Test Changes
- Run PHP feature tests: `php artisan test --filter=TestViewerTest` to ensure Laravel file serving and permissions remain intact.
- Run JavaScript test suite: `bun run test` (Vitest).
- Production build verification: `bun run build` must complete with zero errors.

# Delivery Steps

### ✓ Step 1: Setup Svelte build tooling and verify island readiness
The Svelte build pipeline is ready and verified with Vite, and the `@embedpdf` API capabilities are documented.

- Install `svelte` (v5) and `@sveltejs/vite-plugin-svelte` via Bun (`bun add -d svelte @sveltejs/vite-plugin-svelte`).
- Configure `vite.config.js` to include the `svelte()` plugin alongside existing Laravel and Tailwind plugins.
- Create `docs/embedpdf-audit.md` recording confirmed `@embedpdf` 2.15.0 packages, Svelte headless component exports, worker/WASM paths, and Path A selection.
- Create and mount a temporary Svelte smoke-test island to verify that Svelte mounts, renders, and unmounts cleanly without breaking Alpine.
- Verify `bun run build` compiles Svelte without warnings or asset resolution failures, then delete the temporary smoke-test component.

### ✓ Step 2: Implement host boundary and Alpine state management
The Alpine host and host controller boundary are cleanly separated with explicit state synchronization.

- Create `resources/js/pdf-viewer/host-state.js` defining `createInitialPdfHostState()` with explicit fields (`lifecycleState`, `isLoading`, `isReady`, `errorType`, `errorMessage`, `canRetry`, `pageCount`, `currentPage`, `zoomLevel`, `zoomMode`, `pdfTheme`, `docTitle`).
- Create `resources/js/pdf-viewer/host-controller.js` managing Svelte island mounting/unmounting, lifecycle transitions (`idle` to `ready`/`error`), public method dispatching, and state emission to Alpine.
- Create `resources/js/pdf-viewer/host-theme.js` for handling PDF theme modes (`light`, `dark`, `device`) and subscribing to Alpine `app-theme-changed` events.
- Rewrite `resources/js/pdf-viewer/index.js` to strictly expose the `initPdfViewer()` factory function that initializes the host controller without leaking low-level PDF internals.
- Create `resources/js/pdf-viewer/debug.js` to provide structured lifecycle logging.
- Update `resources/views/viewer.blade.php` to bind cleanly to the new host state contract and mount container.

### ✓ Step 3: Implement EmbedPDF Svelte island and adapter
The Svelte island embeds EmbedPDF's headless engine, provider, scroller, and render layers.

- Create `resources/js/pdf-viewer/svelte/viewer-types.js` defining canonical lifecycle states, error types, and state snapshot contracts.
- Create `resources/js/pdf-viewer/svelte/viewer-events.js` to format and emit standardized state snapshots to the host controller.
- Create `resources/js/pdf-viewer/svelte/embedpdf-adapter.js` wrapping `@embedpdf` Svelte headless imports, worker engine configuration (`DEFAULT_PDFIUM_WASM_URL`), plugin registrations (`DocumentManagerPluginPackage`, `ScrollPluginPackage`, `RenderPluginPackage`, `ZoomPluginPackage`, `ViewportPluginPackage`), and public viewer operations.
- Create `resources/js/pdf-viewer/svelte/PdfViewerIsland.svelte` composing `<PdfEngineProvider>`, `<EmbedPDF>`, `<Scroller>`, `<RenderLayer>`, and managing document loading and first-page readiness detection.
- Implement strict first-page readiness logic so `isReady: true` fires only after the first visible page base render completes.

### ✓ Step 4: Wire zoom gestures, theme filter, error recovery, and cleanup
All interactive viewer controls, gestures, visual themes, and error boundaries work reliably.

- Wire toolbar controls in `host-controller.js` and `embedpdf-adapter.js` for zoom presets (`fit-page`, `fit-width`, 50%–400%), min/max boundaries, and continuous zoom.
- Implement Ctrl/Cmd-wheel zoom in the viewer viewport with cursor anchor calculation, `requestAnimationFrame` coalescing, and debounced commit (180–220ms).
- Implement document theme rendering utilizing `components/pdf-dark-filter.blade.php` (`#invert-luminance` SVG filter) scoped strictly to `.pdf-doc-dark [data-pdf-render-surface]` without affecting toolbars or overlays.
- Implement comprehensive error handling for public error types (`engine_boot_failed`, `document_load_failed`, `unauthorized`, `unsupported_document`, `first_page_render_failed`) and safe retry mechanisms that reset state and controller before remounting.
- Implement full teardown in `host-controller.js` and `PdfViewerIsland.svelte` ensuring observer disconnection, active render cancellation, Svelte component unmounting, and worker engine disposal.

### ✓ Step 5: Clean up legacy code and execute validation matrix
The codebase is free of deprecated render logic, passes production bundling, and fulfills all runbook gates.

- Remove obsolete files (`resources/js/pdf-viewer/dom/layout.js`, `resources/js/pdf-viewer/dom/toolbar.js`, `resources/js/pdf-viewer/zoom.js`, `resources/js/pdf-viewer/engine.js`, `resources/js/pdf-viewer/registry.js`, `resources/js/pdf-viewer/viewer-controller.js`).
- Verify `resources/js/viewer/embedpdf.js` remains a lightweight wrapper that delegates solely to the inner viewer component.
- Run prohibited pattern scan (`rg -n "renderAllPages|flushRenderQueue|new Image\(|createObjectURL|drawImage|baseFitScale"`).
- Execute `bun run build` to confirm zero build/type errors and correct WASM/worker asset handling.
- Run backend test suite (`php artisan test --filter=TestViewerTest`) and frontend tests (`bun run test`) to verify end-to-end integrity.
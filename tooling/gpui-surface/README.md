# gpui surface measurement

Answers: which parts of the vendored `gpui` crate does the headless agent
graph actually use in production (cfg(test) excluded)?

## Usage

    cargo tree -p zedhl --target x86_64-unknown-linux-gnu --prefix none \
      | grep -oE '/crates/[a-z0-9_]+' | sed 's#.*/##' | sort -u \
      > /tmp/zedhl-reachable.txt
    python3 tooling/gpui-surface/scan.py < /tmp/zedhl-reachable.txt \
      > tooling/gpui-surface/manifest.txt
    python3 tooling/gpui-surface/contacts.py < /tmp/zedhl-reachable.txt \
      > tooling/gpui-surface/contacts.txt

Both outputs are committed; regenerate them after every dependency change.

## Measured result (2026-09)

101 sourced crates, 85 distinct gpui items. Production usage concentrates
on the runtime layer and value types:

- runtime primitives: App, AppContext, AsyncApp, Context, Entity,
  WeakEntity, Task, BackgroundExecutor, Global, Subscription,
  EventEmitter, SubscriberSet, SharedString, px/point helpers
- value types (Stream 2 data-model leakage): Hsla, Rgba, HighlightStyle,
  ObjectFit, Font/FontId/FontFeatures/FontFallbacks/FontStyle/FontWeight,
  Pixels, Point, Rems, rgb/red/green/... helpers

The render stack, the element/view layer, the interaction cluster, and the
gpui platform window backends are gone from the crate: `window.rs`,
`scene.rs`, `element.rs`, `elements/`, `view.rs`, `styled.rs`, `taffy.rs`,
`interactive.rs`, `key_dispatch.rs`, `tab_stop.rs`, `gestures.rs`,
`svg_renderer.rs`, `spring.rs`, `inspector.rs`, `image_cache.rs`, and the
image half of `assets.rs` were deleted, and the `ui` feature with its
`resvg`/`usvg`/`image`/`fontdb`/`taffy` dependencies was dropped. The
remaining contacts in `contacts.txt` are value-type reads only.

## Wave 3 contact surface (measured 2026-09)

`contacts.txt` records the consumer side of the Wave 3 contact surface: for
each reachable crate file, the gpui items it references and the gpui module
that defines them. After the ui-cluster deletion the surface is 19 files,
all reading value types:

- `HighlightStyle` (`style.rs`): language (buffer, outline), syntax_theme,
  theme (fallback_themes), theme_settings, project signature_help
- `Font`, `FontFeatures`, `FontFallbacks`, `FontStyle`, `FontWeight`
  (`text_system*`): settings, settings_content, syntax_theme, theme,
  theme_settings, terminal_settings, project signature_help
- `ObjectFit`, `size`, `AssetSource` (`style.rs`, `assets.rs`): language_model
  request, prompt_store, theme (registry, theme)
- `KeyBinding*` (`keymap/`): settings keymap_file

`terminal/src/terminal.rs` no longer appears: its UI-interaction layer
(mouse, hover, hyperlink, selection, vi, window sync) was deleted outright,
and `terminal/src/mappings/mouse.rs` and the crate's `ui` feature with it.
`terminal/src/terminal_settings.rs` stays as a value-type reader for the
font settings it serializes.

The scanner strips cfg(test) and cfg(any(test, ...)) blocks, so rows are
source-level truth for compiled production code.

## Cut waves

Wave membership is confirmed at execution time by compile errors plus the
item manifest; each wave lands as one PR verified by the LLM-free gate.

1. Wave 1 (done): deleted the interaction cluster with zero production
   sites (input, gestures, key_dispatch, tab_stop, path_builder, spring,
   arena, bounds_tree, debug_overlay, inspector, queue, shared_uri,
   asset_cache) after an internal-reference grep inside gpui.
2. Wave 2 (done): removed the action/keymap/actions macro surface, after
   relocating or cfg(test)-gating the test-only users in settings and
   zed_actions.
3. Wave 3 (done): removed the rendering stack (svg_renderer, img, scene,
   elements, styled, element, view, taffy, window, text_system raster
   path) and the gpui `ui` feature with its Cargo deps (resvg/usvg,
   image codecs, fontdb, taffy, font-kit, fontconfig). Execution was
   contact-driven: consumer contacts came out first, then the modules
   were gated behind a transitional `ui` feature and finally deleted
   outright once the headless build was green. The terminal
   ui-interaction layer, its mouse mapping, and its `ui` feature were
   deleted the same way.
4. Wave 4 (open): value-type extraction (Hsla/Rgba/HighlightStyle/font/
   geometry) to a zedhl-owned crate, gpui re-exports during transition.
5. Wave 5 (open): rename the remaining crate (runtime primitives only)
   from `gpui` to a zedhl-owned name via a dependency alias.

## UI cluster cut design (Wave 3)

Status: implemented. The plan below was executed with a transitional `ui`
feature; once the headless build was green the feature and the gated
modules were deleted outright, so gpui compiles a single headless platform.

Boundary facts (measured 2026-09):

- `gpui` itself does not depend on the platform crates. The windowing
  backends enter the graph through `gpui_platform`, which compiles
  `gpui_macos` on mac (unconditional) and `gpui_linux` on linux.
  `current_platform(headless=true)` still compiles the full windowed
  backend crate, so window/scene/elements/text/svg stay reachable in every
  zedhl build.
- Existing headless paths do not cover a runtime: `current_headless_renderer`
  is a Metal-based text-shaping test helper on mac, not a runtime platform.

Design: gate the UI cluster behind a gpui `ui` feature (default off) and
stop compiling the windowed platform crates for zedhl.

1. gpui: add `ui` feature; cfg-gate `window`, `scene`, `elements/`,
   `styled`, `view`, `spring` (+`elements/animation`), `text_system`
   (render side), `svg_renderer`, `style` layout half; gate their Cargo
   deps (`resvg`/`usvg`, `image` codecs, `fontdb`, `taffy`).
2. Platform gate: `gpui_platform` gains `ui` = ["gpui/ui",
   "gpui_macos", "gpui_linux"]; the platform crate deps become optional.
3. Headless runtime for zedhl: implement a minimal `Platform` (executor
   only) in gpui_platform or gpui core, driven by gpui_tokio; window/menu
   methods panic or no-op. Reference skeleton:
   `crates/gpui/src/platform/test/platform.rs`. The `Platform` trait has
   163 required fns; most can no-op, the load-bearing ones are
   `background_executor`, `foreground_executor`, `run`, `quit`,
   `now`/timers.
4. zedhl switches from `current_platform(true)` to the headless platform.
5. Verify ui=off: `cargo tree -p zedhl` shows no resvg/usvg/image/fontdb/
   taffy; gate image drops `libfontconfig-dev`.

Open question for the spike: how the foreground executor is driven without
an OS event loop (`Platform::run` + `threaded_dispatcher` vs gpui_tokio
driving). Resolve before step 1.

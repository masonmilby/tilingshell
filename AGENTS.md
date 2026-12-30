# AGENTS.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this fork adds

This is a personal fork of `domferr/tilingshell` (GNOME Shell tiling extension). The single fork-specific feature lives on branch `focus-under` and adds one keybinding:

- **`focus-window-under`** — cycles focus among windows that share the same `assignedTile` as the currently focused window (i.e. windows stacked on top of each other inside the same tile). Implemented as `FocusSwitchDirection.UNDER` in `src/keybindings.ts`, handled in `src/extension.ts` `_onKeyboardFocusWin`, and exposed in `src/prefs.ts` / the gschema. It follows the upstream 7-step "add a new keybinding" recipe documented in `README.md` (schema → `Settings.SETTING_*` → `KeyBindings` signal → `addKeybinding` → removal in `_removeKeybindings` → handler in `extension.ts` → entry in `prefs.ts` keybindings array). When making changes to keybindings, follow that same 7-step recipe.

Tile equality for this feature is positional, not identity-based — see `_tilesAreEqual` in `src/extension.ts`. `ExtendedWindow.assignedTile` (`src/components/tilingsystem/extendedWindow.ts`) is the augmentation on `Meta.Window` that makes this possible.

Remotes: `origin` = this fork, `upstream` = `domferr/tilingshell`. Merge upstream into `focus-under` to pull new releases.

## Commands

```bash
npm i                       # install build deps (esbuild, eslint, prettier, babel, @girs/gnome-shell)
npm run build               # esbuild → dist/ and dist_legacy/, then compile gschema
npm run install:extension   # copy dist/ (or dist_legacy/ on GNOME <= 44) to ~/.local/share/gnome-shell/extensions/tilingshell@ferrarodomenico.com
npm run build:package       # produce tilingshell@ferrarodomenico.com.zip and GNOME.42-44.tilingshell@... .zip
npm run dev:wayland         # build + install + start a nested Wayland gnome-shell session for live testing
npm run wayland-session     # same nested session without rebuilding

npm run lint                # eslint src
npm run lint:fix            # eslint src --fix
npm run lint:build          # eslint dist dist_legacy --fix (post-build cleanup, also run automatically by esbuild.mjs)
npm run prettier:check      # check formatting
npm run prettier:fix        # apply formatting

# Translations (run after building, because xgettext reads dist/)
npm run update-translations # create → merge → build (regenerates .pot, merges into .po files, compiles to .mo)
```

There is no test suite. Verification is manual via a nested Wayland session (`dev:wayland`) or a Vagrant VM (`dev:vm:gnome46`, `dev:vm:gnome47`, `dev:vm:gnome49`). Read logs in a running session with `journalctl --follow /usr/bin/gnome-shell` (extension) or `journalctl -f -o cat /usr/bin/gjs` (preferences).

## Build pipeline (esbuild.mjs)

The build is non-trivial and worth understanding before touching it:

1. **esbuild pass** — `src/**/*.ts` and `src/styles/stylesheet.scss` are compiled to ESM in `dist/`. `bundle: false`, `treeShaking: false` — every TS file becomes a sibling JS file so GNOME's `imports.*` system can resolve them.
2. **preprocess** — generated `.js` files are post-processed: `// @esbuild-drop-next-line` comments delete the following statement, every relative import gets a `.js` suffix (GJS requires this), and `eslint --fix` is run on each file. Lint errors at severity 2 print to stderr but don't fail the build.
3. **import verification** — `verifyImports` warns if `prefs.js` imports `Clutter/Meta/Mtk/St/Shell` or if extension JS imports `Gdk/Gtk/Adw`. The hard rule: preferences code (running in `gjs`) and shell code (running in `gnome-shell`) must not cross-contaminate GObject namespaces. This is the reason for the `src/gi/` split — see "Code architecture" below.
4. **legacy generation** — `dist/` is copied to `dist_legacy/`, then `convertImports` rewrites every file with a Babel AST transform: `import X from "gi://Foo"` → `const X = imports.gi.Foo`, relative imports → `Me.imports.path.X`, top-level `const`/`let` → `var`, top-level `class` → `var Cls = class …`, `export` statements removed, plus a banner that sets up `Me` and a polyfilled `Extension` class. This is what lets the same TypeScript source run on GNOME 42–44 (legacy `imports.misc.extensionUtils`) and 45+ (ESM `resource:///`).
5. **metadata split** — `dist/metadata.json` gets `shell-version` filtered to `> 44`, `dist_legacy/metadata.json` gets `<= 44`. Same source, two zip artifacts.

If a build seems wrong, suspect the AST transform first — adding a new top-level construct (e.g. a top-level `await`, an unusual export shape) may not survive the rewrite.

## Code architecture

**Entry points.** `src/extension.ts` is the GNOME Shell extension (runs inside `gnome-shell`). `src/prefs.ts` is the preferences dialog (runs inside `gjs` with Gtk/Adw). They share `src/settings/` and any modules under `src/utils/` that don't pull in shell-only GIs.

**The `src/gi/` split.** `gi/ext.ts` re-exports shell-side GObject namespaces (Clutter, Meta, Mtk, St, Shell, etc.). `gi/prefs.ts` re-exports Gtk/Adw/Gdk. `gi/shared.ts` re-exports the truly shared ones (Gio, GLib, GObject). Always import from these wrappers, never directly from `gi://`. The post-build verifier enforces this — adding a `gi://Clutter` import to anything reachable from `prefs.ts` will print a warning at build time.

**Settings.** `src/settings/settings.ts` exposes a single `Settings` class with static getter/setter properties that wrap a singleton `Gio.Settings`. Adding a setting is: define the key in `resources/schemas/org.gnome.shell.extensions.tilingshell.gschema.xml`, add a `SETTING_*` constant + a typed accessor pair in `Settings`, then surface it in `prefs.ts`. `Settings.initialize(this.getSettings())` is called once from `extension.enable()`.

**Per-monitor managers.** `extension.ts` constructs one `TilingManager` per connected monitor (`_createTilingManagers`) and re-creates them on `workareas-changed`. Each `TilingManager` owns its own `TilingLayout`, `EdgeTilingManager`, `SnapAssist`, and `TilingLayoutWithSuggestions`. Anything monitor-specific belongs here; anything global (resize across monitors, keybinding handling, window borders, dbus, indicator) lives in `extension.ts` or the `*Manager` singletons it instantiates.

**ExtendedWindow.** Tiled windows are tagged at runtime with two extra properties (`originalSize`, `assignedTile`) declared in `src/components/tilingsystem/extendedWindow.ts`. Many features — including the fork's `focus-under` — depend on `assignedTile` being kept in sync by `TilingManager` whenever a window is tiled or untiled. If a feature appears to "forget" a window, suspect that path.

**Keybindings.** `src/keybindings.ts` is the single `GObject` subclass that registers every shortcut via `Main.wm.addKeybinding` and emits a typed signal. `extension.ts` connects to those signals in `_setupSignals`. The `KeyBindingsDirection` (UP/DOWN/LEFT/RIGHT/NODIRECTION) and `FocusSwitchDirection` (NEXT/PREV/UNDER) enums are shared via signal payloads.

**GNOME version compatibility.** Use `src/utils/gnomesupport.ts` for behavior that diverges across shell versions (e.g. `maximizeWindow`, `unmaximizeWindow`). `Config.PACKAGE_VERSION` from `resource:///org/gnome/shell/misc/config.js` is the runtime version check. The build's legacy/non-legacy split handles import shape — version-specific *behavior* is the runtime code's job.

**`_validateSettings` / `_onInstall`.** Run on every `enable()` and inspect `Settings.LAST_VERSION_NAME_INSTALLED` to apply one-off migrations for users upgrading from older releases. Add a new branch here when introducing a breaking settings change.

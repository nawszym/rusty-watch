# Rusty Watch — original build plan

Version: 2026-11-23

> **Historical document.** It describes the state and intentions as of 2026-11-23. The
> current source of truth is [`AGENTS.md`](AGENTS.md) and the user-facing description is
> [`README.md`](README.md). The former Tauri/React prototype in `ui/` was removed; WinUI 3 is
> the only frontend. Version `1.0.0` is the first public release.

## 1. Context and initial decisions

### 1.1 Goal

Rusty Watch is a desktop **watchface editor for the Amazfit Active 2 (Round)**, written in
Rust with a WinUI 3 shell. It supports:

- creating new watchface projects and opening projects made by this editor,
- visual WYSIWYG editing in a true 466 × 466 preview,
- preview with simulated data (time, steps, heart rate, battery, etc.),
- saving its own project format and exporting an installable ZeppOS `.zip`,
- validation and clear error messages.

### 1.2 Target device

| Property | Value |
|---|---|
| Model | Amazfit Active 2 (Round) — not the square variant |
| Display | 466 × 466 px, AMOLED, 1.32" |
| ZeppOS | 4.x |
| `deviceSource` values | 8913152, 8913153, 8913155, 8913159, 10092800, 10092801, 10092803, 10092807 |
| Shape | round |

The device profile is fixed to Active 2 Round; a wrong profile distorts colours and layout,
so the profile is decided before a project is opened.

### 1.3 Formats in scope

1. **ZeppOS watchface package** — `app.json`, `app.js`, `watchface/index.js`, and `assets/*`.
   Generated JS uses the classic `hmUI` / `hmSensor` / `timer` API, not `@zos/*` modules.
2. **Designer project format** — a declarative JSON description of widgets (time, date,
   steps, battery, heart rate, weather, arcs, image sets) from which JS is generated. This is
   the project model Rusty Watch operates on.
3. **Encrypted watchfaces** (`index.bin`, watchfaces downloaded from Zepp) — read-only and
   explicitly rejected by the validator.

No source code or graphical assets from another editor are copied into this project.

### 1.4 Confirmed decisions

| Decision | Choice |
|---|---|
| UI | WinUI 3 (Windows App SDK 2.7) + Rust FFI; C#/XAML shell in `native/RustyWatch`, logic in Rust via `crates/rusty-ffi` |
| Scope | Create new watchfaces and export; round-trip only projects produced by this editor |
| Export | `.zip` only — never `.zpk` |
| Licence | GPL-3.0-or-later + Generation Exception: generated watchfaces are not subject to GPL |
| Devices | Amazfit Active 2 (Round) only; other models later |
| Start | Foundations first: model, project format, code generator, CLI and UI shell |

The editor technology does not affect exported watchface performance. A watchface is static
JS plus PNGs run by ZeppOS; speed is decided by the generator (widget count, one solid black
`FILL_RECT`, correct AOD), not by the editor.

## 2. Architecture

```
rusty-watch/
├── Cargo.toml                 # workspace
├── crates/
│   ├── rusty-core/            # model, validation, codegen, ZIP writer, preview renderer
│   ├── rusty-cli/             # new | validate | export | inspect
│   └── rusty-ffi/             # C ABI (cdylib) for WinUI 3
├── native/RustyWatch/         # WinUI 3 shell (C#/XAML)
├── docs/FORMAT.md             # project format and ZeppOS mapping
├── LICENSE                    # GPL-3.0-or-later + Generation Exception
└── README.md
```

- **rusty-core** has no UI dependencies; all logic is pure and testable.
- **rusty-cli** is a thin wrapper used for round-trip tests and CI.
- **rusty-ffi** is the only bridge: `rw_*` functions returning JSON UTF-8 strings, freed with
  `rw_free_string`.
- **native/RustyWatch** contains no business logic; it parses JSON and updates the UI.

Data flow:

```
New project (template) ─┐
Open own project ───────┼→ Document model → GUI editing → Validate → Preview → Save
                        └→ Export .zip (app.json, app.js, watchface/index.js, assets/*)
                           → install with QR / Zepp Developer Mode
```

## 3. Preview strategy

Two options were considered:

1. A Rust renderer with deterministic frame data (chosen). It draws the same layers as the
   generated JS and produces `preview.png` and `preview.gif`.
2. A JS engine with a mocked `hmUI` API (rejected as too much work for limited extra fidelity).

The editor also has a live preview panel that substitutes only time and date fields with the
real system clock; sensor and weather values remain predefined. All generated preview files
stay deterministic.

## 4. Work phases (original estimate)

### Phase 0 — Foundations
Workspace, WinUI 3 shell, data model, project format, code generator, CLI (`new`, `validate`,
`export`), first valid ZIP.

### Phase 1 — Round-trip
Open/save own projects, validator, visual editing of geometry and bindings.

### Phase 2 — First watchface on hardware
Install through Zepp Developer Mode / QR, validate the manifest and JS in the official
simulator and then on a real Active 2 Round. The simulator is downloaded by the user from
the official source; it is never bundled.

### Phase 3 — Widget library
All sensor-backed widgets, image sets, hands, arcs, shortcut zones, AOD and edit mode, plus
golden-image preview tests.

### Phase 4 — Codegen and advanced features
Custom code blocks, startup shortcuts, image packs, font handling and export hardening.

### Phase 5 — Hardening and release
UX polish, snapping and guides, error dialogs, documentation, clean packaging, beta testing,
version 1.0.0.

Original estimate: roughly 12–16 weeks of part-time work.

## 5. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Wrong profile / colour distortion | Fixed Active 2 Round profile |
| Fonts differ on the watch | Preview uses the exact TTF; no font warm-up widgets; warnings retained |
| Generated JS drifts from ZeppOS behaviour | Unit tests, simulator install, real-device check |
| Battery drain / listener leaks | One shared tick, lazy sensor getters, all listeners removed in `onDestroy` |
| GPL leaking into generated watchfaces | Generation Exception in `LICENSE` |
| UI complexity | Native WinUI 3 controls; only the watchface canvas is custom |

## 6. MVP acceptance criteria

1. Create a new project from a template.
2. Change a widget's geometry or image and save the project.
3. Export a `.zip` and install it on an Active 2 Round via Developer Mode / QR.
4. The watchface renders correctly in normal and AOD modes.
5. The validator detects a missing image.
6. Round-trip `new → export → open → export` preserves all assets and properties.

## 7. Backlog after 1.0

- Profiles for other round models.
- Batch image resizing, palettes, optical digit kerning tools.
- Import/export of design JSON from the official Watchface Maker.
- User plugins, project templates, community gallery.
- Optional browser preview (WASM build of `rusty-core`).

## 8. Confirmed decisions (2026-11-23)

1. **UI stack:** WinUI 3 (Windows App SDK 2.7) + Rust FFI; the old Tauri prototype is gone.
2. **Scope:** create and export; edit only own exported projects.
3. **Export:** `.zip` only.
4. **Licence:** GPL-3.0-or-later + Generation Exception for generated watchfaces.
5. **Device:** Active 2 Round only; others later.
6. **Pace:** foundations first, then iterative features.

## 9. Official sources

- Zepp OS — device list and `deviceSource`: https://docs.zepp.com/
- Zepp OS — watchface `app.json` configuration: https://docs.zepp.com/docs/watchface/app-json
- Zepp OS — `hmUI.createWidget` API: https://docs.zepp.com/docs/watchface/api/hmUI/createWidget/
- Zepp Watchface Maker: https://watchface.zepp.com/create

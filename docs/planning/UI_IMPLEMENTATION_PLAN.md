# UI Implementation Plan — from approved spec to a shippable 0.x

**Source of truth:** `UI_FLOW_SPEC_DRAFT.md` (overall flow, approved) and
`UI_TAB_SPECS_DRAFT.md` (per-tab controls, approved). This file is the *ordered
build plan* only.

**Hard constraints discovered this session:**
- This sandbox has `g++`/`node` but **no `cmake` and no Qt SDK**, so Qt/C++
  changes are **written here and proven by CI** (linux + windows + offscreen
  harness + unit + parity), not run locally. Each slice is therefore committed
  and pushed so CI is the compiler; slices stay small and reviewable.
- Two **owner** ship-gates are not code: (a) licensing is `UNLICENSED`
  (`legal/README.md`) — a 0.x cannot be *published* until settled; (b) `W-18`
  (clean-Windows smoke) and `W-19` (desktop probes) need the owner's real
  Windows machine. Building the GUI does not unblock these.

**Design rule that keeps risk low:** the internal `gs::Mode` enum and
`GifsicleCommand.h` argv emission (`-b`/`-m`/`-e`) are **preserved**. Only the
user-facing control changes. `MainWindow.cpp` reads `SettingsPanel::mode()`,
which will return the *derived* Mode, so its ~40 Mode references keep working
unchanged.

---

## Slice 0 — control-layer "What to make" contract  (this session)
- Add `enum class WhatToMake { OptimizeEach, Combine, Split, Decide }` and
  `inline Mode deriveMode(WhatToMake)` to `src/core/GifsicleSettings.h`.
  Mapping: OptimizeEach→Batch, Combine→Merge, Split→Explode, Decide→Batch.
- Pure, header-only, no behaviour change to existing argv. Syntax-checked with
  `g++` here; full build verified by CI.
- **Outcome:** the vocabulary the GUI will use exists and is testable.

## Slice 1 — replace the Mode combo in the GUI
- In `src/qtui/SettingsPanel.cpp`: remove `modeCombo_` (the gifsicle-ism); add
  `whatToMakeCombo_` with plain-language items ("Optimize / transform each
  file", "Combine into one animation", "Split into separate frames", "Let
  Gifscythe decide"). Its activated signal sets `settings.mode =
  deriveMode(...)`.
- `SettingsPanel::mode()` still returns the derived `gs::Mode` → `MainWindow`
  unchanged.
- Update the offscreen harness object-name expectations (`modeCombo_` →
  `whatToMakeCombo_`) and any slice-D references.
- **Verification:** offscreen harness (T-series) + CLI parity stay green.

## Slice 2 — free action-card reorder
- Add drag-reorder to the `Actions` card stack (XnConvert-style handle).
- Add the honesty note: the command pane already shows the exact argv that will
  run, so drag order is reflected honestly (gifsicle applies its own fixed
  pipeline; we do not fake reordering).
- Update harness for the new drag affordance.

## Slice 3 — Output tab alignment
- Confirm destination (`Source folder`/`Folder`), filename template
  (`{Filename}_result` + tokens), Format (GIF now; others when sidecar lands),
  existing-file policy (`Ask`/`Rename`/`Overwrite`/`Skip`), keep-folder-structure
  (on), same-format size guard (off) match the approved spec. Mostly already
  present (N-61/N-63/N-64); align wording/labels to the "What to make" model.

## Slice 4 — Status tab alignment
- Confirm per-operation rows (`File · Before · After · Change · State · Detail`),
  `n of m`, `Stop`, and totals match spec. W-32 already delivered (N-56); align
  any wording only.

## Slice 5 — cut the 0.x
- Close remaining open/partial rows; owner runs `W-18`/`W-19` on real Windows;
  resolve licensing; cut `snapshot-YYYY-MM-DD` or `0.1.0` per
  `docs/release/RELEASE_PROCEDURE.md`.
- Keep the C#/WPF lane as the 2.0 forward direction (per the owner's path C).

---

## Verification per slice
Commit → push `arena/685021aa-gifscythe` → CI green (linux job: engine, CLI,
unit, offscreen GUI harness, portable package + manifest; windows job: MinGW
engine, CLI, GUI, package). Doc gate (`check_docs.sh`) stays green. No slice is
"done" without a named CI run id.

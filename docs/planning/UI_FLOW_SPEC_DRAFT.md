# Gifscythe UI — Overall Input→Process→Output→Status Flow (DRAFT v1, for owner confirmation)

**Status:** DRAFT. Not yet approved. Nothing in `src/qtui/` may change until the
owner confirms this. Per the standing rule (`research → draft → owner confirms →
code`), this file is the "draft" step.

**Decisions locked from the owner (this session):**
- **No gifsicle "Mode" combo** (Batch / Merge / Explode / Auto). The operation is
  expressed in plain language, driven by the action stack + the output Format.
- **Action cards are freely reorderable** (drag up/down), XnConvert-style.

**Authorities:** layout/grammar from the owner's four XnConvert screenshots
(`docs/planning/reference/*.png|*.jpg`) and `XN_CONVERT_TABS_RESEARCH.md`;
encoder capability list from the ScreenToGif fork
(`freeforall1932-design/ScreenToGif-fork`, MS-PL). "Almost 1:1 to XnConvert,
adapted to this project" per the owner's standing instruction.

---

## Surface map

Four working tabs plus two chrome tabs, exactly the reference's grammar:

```
Input · Actions · Output · Status · Settings · About
```

Tab titles carry live counts: `Input: 10 file(s)`, `Actions [5/7]`. `Settings`
and `About` are kept out of the main flow (the reference's "Guide" became
`About`).

---

## 1. Input — procure

- **Toolbar:** `+ Add files…`, `Add folder…`, `Remove`, `Remove all`; drag-and-drop.
- **Thumbnail grid** (~5 cells across). Each cell: the image, the file name
  (ellipsized), and a caption `Frames · Duration · fps · Loop` read directly
  from the GIF bytes (Qt-free header walk, `src/core/GifFacts.h` — no engine
  needed).
- **Quick filter** text box; column sort by `Queue order · Name · Size ·
  Modified · Frames · Duration`. Sorting **reorders the real queue** (queue
  order decides how "Combine" assembles the animation, so a sort that the engine
  ignored would silently reorder the output).
- **Tab title** carries the count: `Input: N file(s)`.

*Deliberate divergence from XnConvert:* no `Hot folders…` watcher and no
configurable columns menu (a watcher is a background feature with its own
failure modes, not a view; there is no column model to configure). Animation
columns replace the still-image column set.

---

## 2. Actions — process

- **Left pane:** a scrollable **card stack**. One card per operation group, in
  this order by default:
  `Optimize` (optimization level, lossy, colors, dither) ·
  `Resize / Scale` ·
  `Crop` ·
  `Rotate / Flip` ·
  `Animation` (delay, loop count, disposal, threads) ·
  `Colors / Transparency` (gamma, background, transparent colour) ·
  `Metadata` (comments, frame names).
- **Each card:** drag handle (reorder), `−` remove, `↺` reset, `Enabled`
  checkbox. A disabled or removed card contributes **nothing** to the command
  (its fields fall back to defaults — honest "disabled" meaning).
- **Header:** `Add action >` (re-adds a removed card; greys out ones already
  present) and `Clear all`; tab title `Actions [on/total]`.
- **Right pane: Before/After preview, lives here only.** Re-renders on
  "Apply setting preview"; clicking opens the animation full-size at full
  quality. Playing/resizing do not re-encode.
- **Honesty note (because of free reorder):** gifsicle applies its operation set
  in a *fixed internal pipeline order*. Dragging a card changes the **UI order**
  but may not change the engine's actual pipeline. The command pane (below)
  shows the exact argv that will run, so what you see is what executes. We do
  **not** fake reordering.

*Scope bound:* the card set is gifsicle's operations only. ScreenToGif's editor
features (timeline, per-frame delays, text/watermark overlays, recorder) are
out of scope. ScreenToGif's *encoder catalogue* (APNG/WebP/MP4/WebM via FFmpeg)
lands later as the FFmpeg sidecar, behind `OD-20`.

---

## 3. Output — what & where

- **What to make** — the plain-language replacement for the removed Mode combo:
  - `Optimize / transform each file` **(default)** → gifsicle batch (`-b`)
  - `Combine all inputs into one animation` → gifsicle merge (`-m`)
  - `Split each input into separate frames` → gifsicle explode (`-e`)
  - `Let Gifscythe decide` → batch unless a split is explicitly requested
- **Destination:** `Source folder` / `Folder` + browse.
- **Filename:** template `{Filename}_result` + token menu
  (`{Name}`, `{Index}`, `{Width}`, `{Height}`, `{Duration}`, …); the **Format
  owns the extension** (typed extension is stripped with a note).
- **Format:** `GIF` now; APNG / animated WebP / MP4 / WebM enabled when the
  FFmpeg sidecar lands.
- **If output file already exists:** `Ask` (default) / `Rename` / `Overwrite` /
  `Skip` — one compact collision button.
- **Keep folder structure** (on by default).
- **Discard result if larger than original (same format only)** (off by default).

---

## 4. Status — report

- Header: `Processing list: n of m files`; `Started at:`; live `Stop` button
  (the footer's `Convert` becomes `Stop` while a run is in flight; the cancel
  latch means "stop this file", never claims the whole run is cancelled).
- **Per-operation rows:** `File · Before · After · Change · State · Detail`.
  Failed / skipped / cancelled rows show **no byte figures** (honesty rule from
  `W32_RESULT_CONTRACT.md`).
- **Totals:** succeeded / failed / skipped; total size saved.

---

## Footer (all tabs)

`Presets:` combo + save/delete · `Convert` (becomes `Stop` while running).

---

## Honesty / safety invariants (carried from the current, audited code)

- gifsicle is always a **subprocess** — argv array, never a shell.
- A **command pane** shows the exact argv (one-way, read-only): the "show me
  what runs" control. This is how the free-reorder honesty note is made true.
- Output collision is refused or asked **before any write**; cancel never
  truncates a previously good output (U-59 closed).
- Disabled cards and empty settings emit nothing.

---

## Open questions for the owner

1. **"What to make" selector** — is a plain-language selector (above) the right
   replacement for the Mode combo, or do you want *pure action-inference* (e.g.
   a `Combine` / `Split` action card that implies merge/explode)? The selector
   is recommended because pure inference cannot cleanly express merge vs explode
   from transformation cards alone.
2. **Free-reorder honesty** — acceptable that drag-reorder changes UI order but
   not necessarily engine order (command pane keeps it honest)? Or do you want
   reorder to actually change engine order (would require engine-side work)?
3. **Card list / Output fields** — anything above that contradicts your picture
   of XnConvert / ScreenToGif?

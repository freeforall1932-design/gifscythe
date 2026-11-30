# Gifscythe UI — Per-Tab Control Specs (DRAFT v1, for owner confirmation)

**Status:** DRAFT. Builds nothing yet. Follows `UI_FLOW_SPEC_DRAFT.md` (approved
this session): **no Mode combo**, **free card reorder** with an honesty rule.

**Conventions**
- Each control lists: label · control type · range / default · the gifsicle argv
  it emits (or "UI only — no argv"). `none` = emits nothing when at default.
- ScreenToGif influence: the Output `Format` + `Settings…` pair mirrors
  ScreenToGif's "file type and preset"; the action set stays gifsicle-bounded
  (ScreenToGif's editor/timeline/recorder features are explicitly out of scope).

---

## Tab 1 — Input (procure)

| Control | Type | Range / default | argv |
|---|---|---|---|
| `+ Add files…` | button → file picker (multi) | — | adds to queue |
| `Add folder…` | button → folder picker | walks one level, same admission rule as a drop | adds to queue |
| `Remove` | button | removes selected cells | — |
| `Remove all` | button | empties queue | — |
| drag-and-drop | drop target | accepts GIF (others refused with reason) | — |
| thumbnail grid | `QListView::IconMode`, ~5 cols | cell = image + name + caption `Frames · Duration · fps · Loop` | — |
| `Quick filter` | text box | hides non-matching; never removes; shows `N hidden by filter` | — |
| sort | header click | `Queue order · Name · Size · Modified · Frames · Duration` | — (reorders queue; matters for Combine) |
| selection strip | read-only facts | selected file's Frames/Duration/fps/Loop/size | — |
| tab title | auto | `Input: N file(s)` | — |

**Honest divergence from XnConvert:** no `Hot folders…` watcher, no configurable
columns menu (a watcher is a background feature; no column model to configure).
Animation columns replace XnConvert's still-image column set.

---

## Tab 2 — Actions (process)

Left = card stack (free reorder). Right = Before/After preview. Header:
`Add action >` (re-adds removed; greys present) · `Clear all` · title
`Actions [on/total]`.

Each card: header `[▾] Title  −  ↺  Enabled▾`; body below.

### Card: Optimize
| Control | Type | Range / default | argv |
|---|---|---|---|
| Optimization level | slider+spin+reset | 0–3, default 1 | `--optimize=N` (0 = off) |
| Lossy | slider+spin+reset | 0–200, default 20 | `--lossy=N` |
| Colors | slider+spin+reset | 2–256, default 256 | `--colors=N` |
| Dither | dropdown | none / floyd-steinberg / ro64 / ordered | `--dither=…` (none = omit) |

### Card: Resize / Scale
| Control | Type | Range / default | argv |
|---|---|---|---|
| Method | dropdown | No resize (def) / Fit / Touch / Exact W×H / Width / Height / Scale % | `--resize-fit` / `--resize-touch` / `--resize WxH` / `--resize-width` / `--resize-height` / `--scale XxY` |
| Width / Height | spin | px | folded into the method argv |
| Scale X% / Y% | spin | 1–10000, default 100 | `--scale XxY` |

### Card: Crop
| Control | Type | Range / default | argv |
|---|---|---|---|
| X, Y, W, H | spin | px (plus-form) | `--crop X,Y+WxH` |
| Keep transparency | checkbox | off | `--crop-transparency` |

### Card: Rotate / Flip
| Control | Type | Range / default | argv |
|---|---|---|---|
| Rotate | dropdown | none / 90 / 180 / 270 | `--rotate-90/-180/-270` |
| Flip horizontal | checkbox | off | `--flip-horizontal` |
| Flip vertical | checkbox | off | `--flip-vertical` |
| Interlace | checkbox | off | `--interlace` |

### Card: Animation
| Control | Type | Range / default | argv |
|---|---|---|---|
| Delay (1/100 s) | spin | 0–10000, default 10 | `-d N` (per-frame; not ms) |
| Loop count | dropdown/spin | forever(0) / N times / play once / unset | `--loopcount=0` / `N` / `--no-loopcount` / omit |
| Disposal | dropdown | 0–7 | `--disposal=N` |
| Threads | tri-state | unset / auto(0) / N | omit (engine default) / bare `-j` / `-jN` |

### Card: Colors / Transparency
| Control | Type | Range / default | argv |
|---|---|---|---|
| Gamma | dropdown/text | srgb / oklab / NUM, sentinel −1 = unchanged | `--gamma=…` |
| Background color | color picker | none | `--background=#RRGGBB` |
| Transparent color | color picker | none | `--transparent=#RRGGBB` (or `--no-transparent`) |

### Card: Metadata
| Control | Type | Range / default | argv |
|---|---|---|---|
| Comments | text + add | list | `--comment="…"` (empty skipped) |
| Frame names | text | none | `--name=…` |

**Right pane — preview:** `Before` / `After` toggles, zoom (fit/−/+), page-flip
arrows, `1/2 [41%]` readout; re-renders on "Apply setting preview"; click opens
full-size full-quality. Playing/resizing do not re-encode.

**Reorder honesty:** cards are drag-reorderable (XnConvert-style), but gifsicle
applies its operation set in a fixed internal pipeline. The command pane shows
the exact argv that will run, so drag order is reflected honestly (UI order may
not equal engine pipeline order — we do not fake it).

---

## Tab 3 — Output (what & where)

| Control | Type | Range / default | argv |
|---|---|---|---|
| **What to make** | dropdown (plain language) | Optimize each file (def) / Combine into one animation / Split into frames / Let Gifscythe decide | batch `-b` / merge `-m` / explode `-e` / batch |
| Destination | radio `Source folder` / `Folder` + browse | Source folder (def) | output path |
| Filename | template box + token menu `{…}` | `{Filename}_result` | output name |
| Case | dropdown | No change (def) | UI only |
| Format | dropdown | GIF (def); APNG / WebP / MP4 / WebM enabled when sidecar lands | output extension |
| `Settings…` | button (per format) | disabled for GIF; opens format panel when sidecar lands | format-specific ffmpeg args |
| If output exists | compact button `Ask/Rename/Overwrite/Skip` (default Ask) | Ask (def) | collision policy (refuse/ask before write) |
| Keep folder structure | checkbox | ON | recreates nesting under destination |
| Discard if larger (same format) | checkbox | OFF | post-verify discard |

**Plain-language phrasing replaces the old gifsicle Mode combo.** "Combine"
implies merge; "Split" implies explode; "Optimize each" is batch. "Let
Gifscythe decide" = batch unless a split is explicitly requested.

**ScreenToGif echo:** `Format` + `Settings…` is the "file type and preset" idea;
GIF's quality is shown as two percent sliders (Color detail % → `--colors`, Extra
compression % → `--lossy`), each printing its engine argument underneath.

---

## Tab 4 — Status (report)

- Header: `Processing list: n of m files` · `Started at:` · live `Stop`.
- **Per-operation rows:** `File · Before · After · Change · State · Detail`.
  States: `pending / running / succeeded / failed / cancelled / skipped /
  refusedBeforeRun`. Failed/skipped/cancelled rows show **no byte figures**
  (honesty rule). A plan refusal is `refusedBeforeRun`, never `failed`.
- Stop-on-first-failure leaves later rows `skipped`; completed rows stay visible.
- Totals line: succeeded / failed / skipped; total size saved.
- Footer button is `Stop` while running (the cancel latch = "stop this file").

---

## Footer (all tabs)

`Presets:` combo + save/delete · `Convert` (becomes `Stop` while running).

---

## Confirm / correct

Owner to confirm per tab, or point at the specific control that's wrong. The
gifsicle argv column is the contract — if a control's argv looks wrong, that is
the thing to flag.

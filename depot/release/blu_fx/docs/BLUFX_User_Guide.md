# BLU-fx User Guide

![BLU-fx Cinematic Color Grading](images/blufx_hero_banner.jpg =80% center lightbox nocaption)

**BLU-fx** is a lightweight, real-time post-processing color grading plugin for X-Plane 12 and X-Plane 11 across macOS, Windows, and Linux. It lets you dial in cockpit shadow recovery, cloud highlights, color temperature, vibrance, adaptive sharpening, and atmospheric styling in a single fast shader pass with virtually zero framerate impact.

_Works on <u>all</u> X-Plane configurations from X-Plane 11 through X-Plane 12.4.4 and beyond -- whether using OpenGL or Vulkan/Metal!_

---

## 1. Quick Start

<img src="images/ui_overview.png" align="right" width="280" lightbox="true" alt="BLU-fx Settings window -- click to enlarge & zoom" caption="BLU-fx v2.1 Settings window with live Split Preview (click to inspect in Lightbox)."/>

Getting started with BLU-fx takes less than a minute:

1. Open the simulator menu and select `Plugins > BLU-fx > Settings window` (or press your assigned hotkey).
2. Make sure the **Enable Post-Processing** toggle at the top left is **ON**.
3. Try clicking any built-in style in the **Presets** grid at the bottom (such as **Shiny California**, **High Dynamic Range**, or **Cold Winter**), or tweak the **Tone & Color** sliders directly.
4. By default, BLU-fx opens in **Split** preview mode, showing raw X-Plane scenery on one side (`RAW`) and your active grade on the other (`BLU-fx`). Slide the **Wipe** control back and forth to compare before and after in real time!

---

## 2. What's New & Upgrading from Previous Versions

<img src="images/ui_overview_inflight.jpg" align="right" width="285" lightbox="true" alt="BLU-fx v2.1 live in flight -- click to enlarge in Lightbox" caption="Tuning BLU-fx v2.1 live in flight at 5,870 ft over sunset farmland (click to enlarge)."/>

Whether you are upgrading from v2.0, the older 64-bit v1.x release, or returning to BLU-fx from earlier X-Plane versions, modern BLU-fx brings a responsive ImGui interface, richer single-pass grading controls, and non-destructive profile management:

- **Expanded Single-Pass Grading & Effects (v2.1):** Alongside classic Brightness, Contrast, Saturation, RGB Channels, and Vignette, v2.1 adds **Shadows**, **Highlights**, **Gamma**, **Temperature**, **Tint**, **Vibrance**, **Adaptive Sharpening (CAS)**, **Film Grain**, **Filmic Highlight Roll-off**, and a **Night-Room Filter** -- all running in one fast fragment shader.
- **Flexible Collapsible Sections & Group Bypass:** Adjustments are organized into three independently collapsible groups (**Tone & Color**, **RGB Channels**, **Optics & Effects**), plus a collapsible **Presets** section -- view one group at a time or expand all three slider groups together while tucking Presets away. Collapsed headers show a compact summary of active values, your open/closed layout is saved across sessions, and every adjustment group has its own **Bypass Eye** button to momentarily toggle just that group on/off for A/B comparison.
- **Modern ImGui & ImGee Interface:** Crisp, high-DPI scaling with smooth mouse-wheel stepping, direct numeric typing, per-slider Reset/Undo arrows, delayed hover tooltips, and an integrated illustrated User Guide window with click-to-enlarge Lightbox previews.
- **Explicit Profile Management:** Modern BLU-fx never silently overwrites your saved files when X-Plane quits. Tweak freely in flight and save named profiles inside `Resources/plugins/blu_fx/profiles/`.
- **Dedicated UI Preferences** (`Output/preferences/blu_fx.prf`): Color grading stays clean inside your `.ini` profiles, while UI preferences (startup profile, split preview layout, window position, and X-Plane 11 legacy options) are stored separately.
- **4-Way Live Split Preview:** Slide the curtain wipe from 5% to 95%, cycle between vertical and horizontal splits, flip which side shows `RAW` vs. `BLU-fx`, and toggle the divider hairline and viewport badges on or off.
- **21 Curated Presets:** Compact 3x7 grid spotlighting 3 new v2.1 styles (**Golden Pop**, **XP12 Cockpit Lift**, and **Crisp Daylight**) above the 18 classic presets, with active checkmarks and edit indicators.
- **Universal Architecture & Multi-Channel Updates:** Signed and Apple-notarized Universal macOS binary (Apple Silicon + Intel), alongside 64-bit Windows and Linux, distributed via SkunkCrafts Updater v4 (`Release`, `Beta`, `Daily`, and `Classic`).

### Seamless Upgrade & Rollback Paths

#### Upgrading from v1.x or v2.0
Your upgrade is automatic. On first launch, modern BLU-fx detects any legacy `blu_fx.ini` in the plugin root, copies it into `profiles/blu_fx.ini` (keeping backups if needed), sets it as your active startup profile, and initializes `Output/preferences/blu_fx.prf`.

Older v1.x and v2.0 `.ini` profiles remain 100% compatible with v2.1 (all new v2.1 controls default to neutral when absent), and v2.0/v1.x safely ignore newer v2.1 keys if you ever switch back.

#### Rolling Back to Classic v1.2.3
Prefer the original XPWidgets plugin? In **SkunkCrafts Updater v4**, simply switch BLU-fx to the **`Classic`** channel to roll back cleanly to legacy `v1.2.3` at any time.

> [!TIP]
> **Flying Both X-Plane 11 and X-Plane 12?** Keep separate profiles for each simulator. Because X-Plane 12 uses a physical photometric lighting engine, a profile tuned for X-Plane 11 will usually benefit from different Shadows, Highlights, and Contrast settings in X-Plane 12.

### Differences Between X-Plane 11 and X-Plane 12

- **Raleigh Scale:** Available under X-Plane 11 (`sim/private/controls/atmo/atmo_scale_raleigh`). Automatically hidden in X-Plane 12, which uses a new photometric atmospheric engine.
- **Cinema Verite & FPS Limiter:** Available under X-Plane 11 (stored exclusively in `Output/preferences/blu_fx.prf`, defaulting to OFF). Automatically hidden under X-Plane 12.

---

## 3. Live Preview Controls

<img src="images/split_preview_demo.png" align="right" width="290" lightbox="true" alt="Live exterior split preview -- click to enlarge in Lightbox" caption="Live Split Preview: unmodified X-Plane 12 scenery (RAW, left) vs. BLU-fx v2.1 color grade (right)."/>

When tuning a look, BLU-fx lets you compare your changes directly against native X-Plane output in real time:

### Preview Modes: [ Full | Split ]
- **Split Mode:** Divides your screen between raw X-Plane rendering (`RAW`) and your active BLU-fx grade (`BLU-fx`).
- **Full Mode:** Applies your adjustments across 100% of the screen while the Settings window is open.

### Curtain Wipe, Orientation & Flip
- **Wipe Slider:** Moves the split boundary smoothly from **5%** to **95%** (drag or spin your mouse wheel; click the reset arrow to snap back to **50%**). The slider readout itself shows the active layout (`Raw | 50% | FX`, `FX | 50% | Raw`, `Raw / 50% / FX`, or `FX / 50% / Raw`).
- **Orientation / Side-Flip Button (`↔` / `↕`):** Click to toggle Vertical (left/right) vs. Horizontal (top/bottom), right-click to flip which side shows `RAW` vs. `BLU-fx`, or scroll your mouse wheel while hovering to step through all four layouts.
- **Divider & Badges Eye Toggle:** Toggles the split boundary hairline and the on-screen `RAW` / `BLU-fx` viewport badges on or off for clean edge-to-edge pixel comparison.

### Momentary Full View
In Split mode, press and hold **Hold for Full View** in the upper right to see 100% graded output; release to snap right back to your split comparison.

> [!TIP]
> **Pilot ProTip:** Bind `blu_fx/post_processing/momentary` to a yoke or throttle button to check full-screen grading at any moment without reaching for the mouse.

---

## 4. Color Grading Adjustments & Effects

<img src="images/split_preview_cockpit.jpg" align="right" width="290" lightbox="true" alt="Cockpit split preview -- click to enlarge in Lightbox" caption="Cockpit Split Preview: Shadows, Highlights, Vibrance, and Sharpen lifting dark panels while keeping sunset clouds rich."/>

Adjustments are grouped into three collapsible panels in the left column. All three groups stay active in the shader at the same time -- click any header to expand its controls, or click its **eye icon** to momentarily bypass just that group:

### Panel 1: Tone & Color
- **Brightness (`-0.50` to `+0.50`):** Uniform linear exposure offset across the entire frame.
- **Contrast (`0.05` to `2.00`, default `1.00`):** Expands or softens dynamic range separation.
- **Shadows (`-1.00` to `+1.00`):** Targets the darkest tones (`(1 - luma)^2`). Positive values lift dark X-Plane 12 cockpit panels and shadows without blowing out bright skies; negative values deepen blacks.
- **Highlights (`-1.00` to `+1.00`):** Targets the brightest tones (`luma^2`). Negative values recover detail in bright clouds and sunlit glare; positive values add bright specular pop.
- **Gamma (`0.50` to `2.00`, default `1.00`):** Smooth midtone curve that opens up or deepens midtones while keeping pure black anchored at black and white at white.
- **Temperature (`-1.00` to `+1.00`):** Single-slider white balance from cool winter blue (`-`) to warm golden sunlight (`+`), while preserving overall luminance.
- **Tint (`-1.00` to `+1.00`):** Fine green (`-`) vs. magenta (`+`) balance to cancel overcast color casts or enrich twilight skies.
- **Saturation (`0.00` to `2.50`, default `1.00`):** Uniform color intensity (`0.00` = monochrome).
- **Vibrance (`-1.00` to `+1.00`):** Smart saturation that boosts muted terrain, foliage, and overcast ground textures while protecting already-vivid skies and cockpit annunciators from clipping.

### Panel 2: RGB Channels
- **Red, Green, Blue Scale (`-0.75` to `+0.75`):** Non-linear midtone curve boost/cut per channel (used by many classic presets and fine color styling).
- **Red, Green, Blue Offset (`-0.50` to `+0.50`):** Linear additive shift per channel for stylized shadow tinting and film-style black levels.

### Panel 3: Optics & Effects
- **Sharpen (`0.00` to `1.00`):** Contrast-adaptive 5-tap sharpening (CAS-style) that crisps up cockpit instrument text, gauges, and distant runways while suppressing white edge halos.
- **Vignette (`0.00` to `1.00`):** Soft peripheral edge darkening that focuses attention toward the windshield and instruments.
- **Film Grain (`0.00` to `1.00`):** Subtle animated procedural grain weighted toward midtones (zero in pure blacks/whites).
- **Filmic Highlight Roll-off (Toggle):** Applies a smooth shoulder curve above 72% luminance so cranking Contrast or Brightness compresses bright clouds gently instead of hard-clipping them into flat white.
- **Night-Room Filter (Toggle + Strength):** Cuts harsh blue light and softens glare warmly for flying at night in a dark room -- toggle it on or off anytime without disturbing your daytime tone sliders.

### Precision Stepping & Reset Controls
- **Mouse Wheel & Typing:** Hover over any slider and roll your mouse wheel for fine stepping, or Ctrl-click / double-click to type an exact value.
- **Per-Slider Reset (`↺`):** Clicking the reset arrow next to any slider resets it to default; clicking again restores your prior custom value.
- **Reset All / Restore:** **Reset All** resets every adjustment across all three panels to neutral (and clears any active group bypasses). **Restore** returns to your initial session startup state (and offers one-click recovery of your last discarded edits when available).

---

## 5. Presets, Profiles, and Startup Defaults

<img src="images/scenic_airport_autumn.jpg" align="right" width="285" lightbox="true" alt="Golden-hour airport & autumn scenery -- click to enlarge in Lightbox" caption="Golden-hour ramp and autumn treeline graded with BLU-fx v2.1 (click to enlarge)."/>

### 21 Curated Factory Presets
The compact 3x7 **Presets** grid at the bottom opens with 3 new v2.1 showcase styles (**Golden Pop**, **XP12 Cockpit Lift**, and **Crisp Daylight**) followed by the 18 classic presets (*Shiny California*, *High Dynamic Range*, *Editor's Choice*, *Slightly Enhanced*, *Cold Winter*, *Vintage Film*, *Monochrome*, and more). Clicking an active preset a second time toggles it off and restores your previous settings.

### Saving Custom User Profiles
- **Save:** Updates the currently selected `.ini` file in `Resources/plugins/blu_fx/profiles/`.
- **Save As...:** Saves your current grade as a new named profile (for example `Golden_Pop.ini` or `XP12_Night.ini`).

### Setting Your Startup Default
BLU-fx separates *saving a profile* from *choosing what loads when X-Plane boots*:
- Click **Set as Startup** to make your current profile or preset load automatically on every sim start.
- Click **Reload Startup** to discard session tweaks and jump back to your boot default (right-click to browse and open any `.ini` file).

### Downgrade Safety & Legacy Mirroring
Whenever you save a profile or set a startup default, BLU-fx mirrors the classic v1.x color values into `Resources/plugins/blu_fx/blu_fx.ini` so rolling back to `Classic` (`v1.2.3`) keeps your look intact. If you never plan to return to v1.x, check **"I will never return to v1; remove backwards-compatibility hacks."** in the Settings footer to disable mirroring and remove the root `blu_fx.ini`.

---

## 6. Keyboard & Joystick Commands

BLU-fx registers four X-Plane commands you can bind under `Settings > Keyboard` or `Settings > Joystick` (search for `blu_fx`):

| Command String | Description | Recommended Mapping |
| :--- | :--- | :--- |
| `blu_fx/toggle_settings` | Opens or closes the BLU-fx Settings window | Keyboard shortcut (e.g. <key>Ctrl + Shift + B</key>) |
| `blu_fx/user_guide/toggle` | Opens or closes the in-sim User Guide window | Optional keyboard shortcut |
| `blu_fx/post_processing/toggle` | Toggles color grading ON or OFF instantly | Cockpit switch or key |
| `blu_fx/post_processing/momentary` | Shows full-screen color grading while held down | Yoke trigger or paddle |
<!-- table-preset: width=540 cols="245 155 140" -->

---

## 7. Compatibility & Performance Notes

<img src="images/scenic_city_skyline.jpg" align="right" width="285" lightbox="true" alt="Sunset city skyline graded with BLU-fx -- click to enlarge in Lightbox" caption="Warm sunset skyline silhouette rendered in a single zero-overhead shader pass (click to enlarge)."/>

### Minimal Framerate Impact
All tone, color, sharpening, grain, and roll-off adjustments run inside a single full-screen fragment shader pass -- taking a fraction of a millisecond on modern GPUs, with unused stages skipped automatically when left at default.

### Multi-Platform & Smart Preferences (`Output/preferences/blu_fx.prf`)
- Works natively on X-Plane 12 and X-Plane 11 across macOS (Universal Apple Silicon + Intel, Developer ID signed and Apple notarized), 64-bit Windows, and 64-bit Linux.
- Remembers your startup profile, preview mode, split orientation/side, divider visibility, and User Guide dimensions, zoom, theme, and opacity across sessions.
- Both windows support X-Plane's VR floating window layer (grab with VR controllers to place in 3D cockpit space without corrupting 2D screen coordinates).

---

*BLU-fx maintained by Steve Goldberg* (<mono>@slgoldberg</mono>). *Original plugin by Matteo Hausner. Built with ImgWindow v2 and ImGee UX.*

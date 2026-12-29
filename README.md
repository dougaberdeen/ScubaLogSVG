# ScubaLogSVG

**Open-source, 100% pure-vector, double-sided scuba diving log sheets on A4 Landscape (front dive log + back faintly ruled notes) in three 6-hole binder sizes — Original (`118×178mm`, 2-up), A5 (`148.5×210mm`, 2-up), and Personal / Bible (`95×171mm`, 3-up) — each in Metric and US customary units, ready for home printing and Inkscape customization.**

Current version: **V2.4 2026** by **Doug Aberdeen** · License: **CC BY-NC 4.0**

<p align="center">
  <a href="ScubaLog_118x178.png">
    <img src="ScubaLog_118x178.png" alt="ScubaLogSVG 118×178mm front dive log sheet preview" width="460" />
  </a>
</p>

> [!NOTE]
> **`ScubaLog_118x178.svg` is the single authoritative reference** for this repository. All design, content, icon, and version changes start there; exported PDFs and any alternate-format `.svg`/`.pdf` variants are derived from it.
>
> This `README.md` is intentionally written to serve two audiences:
> 1. **Divers & creators** looking to download, print, remix, or contribute new widgets.
> 2. **AI agents & contributors** — treat the **Agent SKILL & SVG Architecture Guide** below as the authoritative specification for editing, remixing, extending, and validating `ScubaLog_118x178.svg`.

---

## Notes for Humans

Some of us still like to hand-write our dive logs. It's a tactile way to record the memory right after the event, and paper logs will hopefully survive proprietary dive log systems and custom spreadsheets. I have consciously provided the .svg source and this README.md which will also act as a SKILL.md for agents to help you customize your own sheets.

The .SVG here could also be the basis for a hybrid digital/paper system by automatically filling in the boxes and printing pre-filled as much as possible.

Printing is designed for double-sided, flipping on the long-edge. Print at 100% scale, not "Print to fit". The cut lines at the left and top might not be printed, but it saves you cutting on that side anyway. I use a 6-hole punch with classic 19-19-51-19-19 Filofax style spacing.

I have created these for recreational divers, assuming we're all using computers these days, but again, it should be easy to customize, particularly with AI. Creating this dive log was a joint effort between me and Antigravity, using Inkscape as well.

### Definitions

Most of the boxes are hopefully self-explanatory, but here are some of the ones I made up:

  * Center: this is meant to be the dive shop / club / resort / boat you did your diving with.
  * SI: Surface interval
  * A°C: Air temperature (also S°C for Surface and B°C for bottom).
  * SS: Confirm that safety-stop was done.
  * N<sub>2</sub>%: Some measure of overall nitrogen loading / saturation. Different computers give different readings. 
  * CNS-O<sub>2</sub>%: A more common measure of O<sub>2</sub> loading used for Nitrox dives.
  * RMV: Respiratory Minute Volume = delta_bar * tank_volume_L / dive_minutes / (avg_m / 10 + 1). A rough RMV that gives an average depth-adjusted air consumption rate. I like this to correlate how comfortable I was on the dive.
  * Heart: I use a heart rate monitor. You could change this to anything you want to track.
  * Other (exposure suit): I use this mostly to capture under-garments or heat packs, or if I only wear a rashie.


## Direct Downloads

**`ScubaLog_118x178.svg`** is the authoritative master source from which all PDFs and alternate format versions are derived. **Any new format or variant added to this repository must have direct links for both its `.svg` and `.pdf` added to the table below.**

Every `.svg` and `.pdf` currently in this repository:

| File | Description | Live (GitHub Pages) | Direct Raw Download | View on GitHub |
| :--- | :--- | :--- | :--- | :--- |
| **`ScubaLog_118x178.svg`** | Editable 2-page, 2-up A4 Landscape vector master — front dive log + back ruled notes, metric (Inkscape-friendly, pure vector) | [Open SVG](https://dougaberdeen.net/ScubaLogSVG/ScubaLog_118x178.svg) | [Download SVG](https://raw.githubusercontent.com/dougaberdeen/ScubaLogSVG/main/ScubaLog_118x178.svg) | [View SVG](https://github.com/dougaberdeen/ScubaLogSVG/blob/main/ScubaLog_118x178.svg) |
| **`ScubaLog_118x178.pdf`** | Ready-to-print 2-page A4 Landscape duplex PDF, metric (exported from Inkscape 1.4.4) | [Open PDF](https://dougaberdeen.net/ScubaLogSVG/ScubaLog_118x178.pdf) | [Download PDF](https://raw.githubusercontent.com/dougaberdeen/ScubaLogSVG/main/ScubaLog_118x178.pdf) | [View PDF](https://github.com/dougaberdeen/ScubaLogSVG/blob/main/ScubaLog_118x178.pdf) |
| **`ScubaLog_118x178_US.svg`** | Editable 2-page, 2-up A4 Landscape US customary units variant (`ft`/`PSI`/`°F`/`ft³`/`LB`, wetsuit thickness in `mm`) | [Open SVG](https://dougaberdeen.net/ScubaLogSVG/ScubaLog_118x178_US.svg) | [Download SVG](https://raw.githubusercontent.com/dougaberdeen/ScubaLogSVG/main/ScubaLog_118x178_US.svg) | [View SVG](https://github.com/dougaberdeen/ScubaLogSVG/blob/main/ScubaLog_118x178_US.svg) |
| **`ScubaLog_118x178_US.pdf`** | Ready-to-print 2-page A4 Landscape duplex PDF, US customary units (exported from Inkscape 1.4.4) | [Open PDF](https://dougaberdeen.net/ScubaLogSVG/ScubaLog_118x178_US.pdf) | [Download PDF](https://raw.githubusercontent.com/dougaberdeen/ScubaLogSVG/main/ScubaLog_118x178_US.pdf) | [View PDF](https://github.com/dougaberdeen/ScubaLogSVG/blob/main/ScubaLog_118x178_US.pdf) |
| **`ScubaLog_A5.svg`** | Editable 2-page, 2-up A5 (`148.5×210mm`) on A4 Landscape — two-column sidebar layout, metric, Filofax A5 6-hole (`19-19-70-19-19mm`) | [Open SVG](https://dougaberdeen.net/ScubaLogSVG/ScubaLog_A5.svg) | [Download SVG](https://raw.githubusercontent.com/dougaberdeen/ScubaLogSVG/main/ScubaLog_A5.svg) | [View SVG](https://github.com/dougaberdeen/ScubaLogSVG/blob/main/ScubaLog_A5.svg) |
| **`ScubaLog_A5.pdf`** | Ready-to-print 2-page A4 Landscape duplex PDF, A5 2-up metric (exported from Inkscape 1.4.4) | [Open PDF](https://dougaberdeen.net/ScubaLogSVG/ScubaLog_A5.pdf) | [Download PDF](https://raw.githubusercontent.com/dougaberdeen/ScubaLogSVG/main/ScubaLog_A5.pdf) | [View PDF](https://github.com/dougaberdeen/ScubaLogSVG/blob/main/ScubaLog_A5.pdf) |
| **`ScubaLog_A5_US.svg`** | Editable 2-page, 2-up A5 (`148.5×210mm`) on A4 Landscape — US customary units (`ft`/`PSI`/`°F`/`ft³`/`LB`, wetsuit thickness in `mm`) | [Open SVG](https://dougaberdeen.net/ScubaLogSVG/ScubaLog_A5_US.svg) | [Download SVG](https://raw.githubusercontent.com/dougaberdeen/ScubaLogSVG/main/ScubaLog_A5_US.svg) | [View SVG](https://github.com/dougaberdeen/ScubaLogSVG/blob/main/ScubaLog_A5_US.svg) |
| **`ScubaLog_A5_US.pdf`** | Ready-to-print 2-page A4 Landscape duplex PDF, A5 2-up US customary units (exported from Inkscape 1.4.4) | [Open PDF](https://dougaberdeen.net/ScubaLogSVG/ScubaLog_A5_US.pdf) | [Download PDF](https://raw.githubusercontent.com/dougaberdeen/ScubaLogSVG/main/ScubaLog_A5_US.pdf) | [View PDF](https://github.com/dougaberdeen/ScubaLogSVG/blob/main/ScubaLog_A5_US.pdf) |
| **`ScubaLog_Personal.svg`** | Editable 2-page, 3-up Personal / Bible (`95×171mm`) on A4 Landscape — panoramic profile + hardware row layout, metric, Filofax Personal 6-hole (`19-19-51-19-19mm`) | [Open SVG](https://dougaberdeen.net/ScubaLogSVG/ScubaLog_Personal.svg) | [Download SVG](https://raw.githubusercontent.com/dougaberdeen/ScubaLogSVG/main/ScubaLog_Personal.svg) | [View SVG](https://github.com/dougaberdeen/ScubaLogSVG/blob/main/ScubaLog_Personal.svg) |
| **`ScubaLog_Personal.pdf`** | Ready-to-print 2-page A4 Landscape duplex PDF, Personal / Bible 3-up metric (exported from Inkscape 1.4.4) | [Open PDF](https://dougaberdeen.net/ScubaLogSVG/ScubaLog_Personal.pdf) | [Download PDF](https://raw.githubusercontent.com/dougaberdeen/ScubaLogSVG/main/ScubaLog_Personal.pdf) | [View PDF](https://github.com/dougaberdeen/ScubaLogSVG/blob/main/ScubaLog_Personal.pdf) |
| **`ScubaLog_Personal_US.svg`** | Editable 2-page, 3-up Personal / Bible (`95×171mm`) on A4 Landscape — US customary units (`ft`/`PSI`/`°F`/`ft³`/`LB`, wetsuit thickness in `mm`) | [Open SVG](https://dougaberdeen.net/ScubaLogSVG/ScubaLog_Personal_US.svg) | [Download SVG](https://raw.githubusercontent.com/dougaberdeen/ScubaLogSVG/main/ScubaLog_Personal_US.svg) | [View SVG](https://github.com/dougaberdeen/ScubaLogSVG/blob/main/ScubaLog_Personal_US.svg) |
| **`ScubaLog_Personal_US.pdf`** | Ready-to-print 2-page A4 Landscape duplex PDF, Personal / Bible 3-up US customary units (exported from Inkscape 1.4.4) | [Open PDF](https://dougaberdeen.net/ScubaLogSVG/ScubaLog_Personal_US.pdf) | [Download PDF](https://raw.githubusercontent.com/dougaberdeen/ScubaLogSVG/main/ScubaLog_Personal_US.pdf) | [View PDF](https://github.com/dougaberdeen/ScubaLogSVG/blob/main/ScubaLog_Personal_US.pdf) |

---

## Printing, Cutting & Hole-Punching

1. Print the `.pdf` for your binder size and unit system on **A4 Landscape (`297mm × 210mm`)** at **100% scale** (*Actual Size* / *No Scaling* — do not fit to page).
2. **Double-sided (duplex) printing:** Enable **Two-Sided / Duplex** with **Flip on Long Edge** (the default on most printers).
   - **Page 1 (Front — Dive Log):** sheets sit flush to the **top-left** of the A4 page.
   - **Page 2 (Back — Extended Notes):** ruled notes sheets sit flush to the **bottom-left**, rotated **`180°`** (`x_back = x_front`, `y_back = 210 - y_front`). When flipped on the long edge, each back page lines up behind its matching front sheet — and when you turn a cut sheet inside a 6-ring binder, **`"Notes:"` sits right-side-up at the top-left** with the hole-punch margin on the **right edge**.
   - *(Want single-sided dive logs only? Print **Page 1 only**.)*
3. **Cut from Page 1 only.** Page 2 intentionally omits cut outlines and hole circles so small duplex printer drift (`±1–2mm`) never leaves stray marks along the edges.
4. **Punch from Page 1 only.** Align the 6-hole punch to the gray dotted circles along the left edge of each front sheet. On the back Notes page, the matching hole-punch margin automatically lands on the **right edge** when reading, staying well clear of all ruled lines.

| Format | Files | Layout on A4 Landscape | Straight Cuts (Page 1) | 6-Hole Spacing & Centers (`cy`) | Hole Center / Ø | Back Page Notes (Page 2) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Original (`118×178mm`)** | `ScubaLog_118x178*.pdf` | **2-up** (`0..236 × 0..178mm`) | **3 cuts**: `x = 118, 236mm`; `y = 178mm` | `19-19-51-19-19mm` (`30.0, 49.0, 68.0, 119.0, 138.0, 157.0mm`) | `cx = 6.5mm` · `Ø 5.9mm` | `23` lines (`7.0mm` pitch, `5.35mm` hole clearance) |
| **A5 (`148.5×210mm`)** | `ScubaLog_A5*.pdf` | **2-up** (`0..297 × 0..210mm`) | **1 cut**: `x = 148.5mm` | `19-19-70-19-19mm` (`32.0, 51.0, 70.0, 140.0, 159.0, 178.0mm`) | `cx = 10.0mm` · `Ø 5.9mm` | `26` lines (`7.0mm` pitch, `4.55mm` hole clearance) |
| **Personal / Bible (`95×171mm`)** | `ScubaLog_Personal*.pdf` | **3-up** (`0..285 × 0..171mm`) | **4 cuts**: `x = 95, 190, 285mm`; `y = 171mm` | `19-19-51-19-19mm` (`22.0, 41.0, 60.0, 111.0, 130.0, 149.0mm`) | `cx = 6.5mm` · `Ø 5.5mm` | `22` lines (`6.8mm` pitch, `3.75mm` hole clearance) |

---

## License, Remixing & Contributing New Widgets

This work is licensed under **Creative Commons Attribution-NonCommercial 4.0 (CC BY-NC 4.0)** — matching the `CC BY-NC` badge printed in the left margin of every front sheet (centered between the two middle binder holes, beside `Doug Aberdeen` and `V2.4 2026`).

**You are warmly encouraged to remix, adapt, translate, and mash up these sheets!** Want another page size (Half-Letter, Pocket, B6), localized labels, extra checklist entries, or a custom dive-shop header? Fork the SVG, tweak it in Inkscape (or with an agent using the SKILL spec below), keep attribution to **Doug Aberdeen**, and keep derivatives non-commercial.

### Submit Your Own Widgets!

If you design a **whole new reusable SVG widget** that fits this visual language — for example:
- **Gas / Rig widgets**: CCR / rebreather loops, twinset or sidemount dual-tank blocks, stage bottles, deco-gas checklists
- **Navigation & Planning widgets**: underwater compass bearing rose, decompression stop table, bailout / gas-turn tracker
- **Environment & Nature widgets**: tide/moon phase indicator, water-entry wave scale, marine-life / wildlife sightings box, camera/strobe settings card
- **Binder & Personalization widgets**: alternate dive-computer silhouettes, instructor/student training sign-off blocks, Half-Letter / Pocket / B6 adaptations

**Please submit your design to this repository via a Pull Request or GitHub Issue!** Include a crisp vector SVG (standalone `<g id="..." inkscape:label="...">` with meaningful English labels and editable `<text>`), a rendered preview image or PDF, and a brief description of how it fits the sheet.

---

## Agent SKILL & SVG Architecture Guide

> **Instructions for future AI agents editing this repository:** Read this entire section before modifying `ScubaLog_118x178.svg`. Treat every invariant below as a hard requirement unless the user explicitly overrides it. **`ScubaLog_118x178.svg` is the single authoritative reference** — always make design, content, icon, layout, and version changes in `ScubaLog_118x178.svg` first, then regenerate any alternate-format `.svg` variants and `.pdf` exports from it rather than editing derived formats in isolation.

### 1. Canvas, Units & Multi-Page 2-Up Clone Architecture

- **Document dimensions**: A4 Landscape — `width="297mm" height="210mm" viewBox="0 0 297 210"`, `inkscape:document-units="mm"`, `version="1.1"`, `sodipodi:docname="ScubaLog_118x178.svg"`. Keeping the root `viewBox` on Page 1 ensures browsers preview the front dive log cleanly.
- **Coordinate system**: `1 SVG user unit = 1 mm`.
- **Multi-page Inkscape layout (`<inkscape:page>` inside `<sodipodi:namedview>`)**:
  - **Page 1 (`#page-front`)**: `x="0" y="0" width="297" height="210"` — Front (Dive Log), sheets flush top-left (`x = 0..236 mm`, `y = 0..178 mm`).
  - **Page 2 (`#page-back`)**: `x="0" y="220" width="297" height="210"` — Back (Notes), sheets flush **bottom-left** (`page-local x = 0..236 mm`, `y = 32..210 mm`), rotated **`180°`** for **Long-Edge Flip** duplexing (`x_back = x_front`, `y_back = 210 - y_front`).
- **Required XML namespaces**:
  - `xmlns="http://www.w3.org/2000/svg"`
  - `xmlns:xlink="http://www.w3.org/1999/xlink"`
  - `xmlns:inkscape="http://www.inkscape.org/namespaces/inkscape"`
  - `xmlns:sodipodi="http://sodipodi.sourceforge.net/DTD/sodipodi-0.dtd"`
- **Master / Clone 2-up pattern (both pages)**:
  - **Page 1 left sheet (master)**: `<g id="dive-sheet-master" inkscape:label="Dive Sheet (Master)" transform="translate(0, 0)">` — sheet-local coordinates in `[0..118] × [0..178]`.
  - **Page 1 right sheet (live Inkscape clone)**: `<use id="dive-sheet-clone" inkscape:label="Dive Sheet (Right Copy Clone)" xlink:href="#dive-sheet-master" x="118" y="0" />`.
  - **Page 2 left sheet (master, backs Front Left)**: `<g id="notes-sheet-master" inkscape:label="Notes Sheet Back (Master, Long-Edge Duplex 180°)" transform="translate(118, 430) rotate(180)">` — sheet-local coordinates in `[0..118] × [0..178]`.
  - **Page 2 right sheet (live Inkscape clone, backs Front Right)**: `<use id="notes-sheet-clone" inkscape:label="Notes Sheet Back (Right Copy Clone)" xlink:href="#notes-sheet-master" x="118" y="0" />`.
  - **Never duplicate sheet geometry manually** — edits to either master automatically propagate to both copies on that page.
- **Content margins inside each `118 × 178 mm` sheet**:
  - **Front sheet left hole-punch margin**: `x = 0..13.6 mm` (6 Filofax holes centered at **`x = 6.5 mm`**, `r = 2.95 mm`, **`y = 30.0, 49.0, 68.0, 119.0, 138.0, 157.0 mm`**). Rotated credits (`Doug Aberdeen`, `V2.4 2026`) and the `1.2×` `CC BY-NC` badge sit centered between holes #3 and #4 (`baseline y = 102.6 mm`); `#repo-qr-code` sits at the bottom-left below hole #6 (`x = 3.40..13.40 mm`, `y = 164.80..174.80 mm`).
  - **Front sheet active content column**: **`x = 14.8..114.8 mm` (`width = 100.0 mm`)**, **`y = 4.6..175.0 mm`**.
  - **Back Notes sheet margins (in unrotated sheet-local coords)**: left outer margin `4.8 mm`, active ruled width `local x = 4.8..103.2 mm` (`98.4 mm`), blank **right** hole-punch margin `local x = 104.4..118.0 mm` (punched holes at `local cx = 111.5 mm`, `r = 2.95 mm`, leaving **`5.35 mm`** clearance from line ends).

### 2. Design Principles & Hard Invariants

1. **100% pure vector**: Zero embedded `<image>` rasters.
2. **Editable text only**: Every readable label is a live `<text>` element (never converted to paths).
3. **Single consistent font stack**: **`Arial Rounded MT Bold, Google Sans, sans-serif`** on every `<text>` element (`font-weight="400"` — visual hierarchy comes from font size and color, since `Arial Rounded MT Bold` is a single-weight face).
   - Format subscripts (`N₂%`, `O₂%`, `CNS-O₂%`) using matched-weight `<tspan>` elements:
     `O<tspan font-size="72%" dy="0.42">2</tspan><tspan dy="-0.42">%</tspan>`
   - Unicode symbols `∇` (U+2207, gas consumed) and `✓` (U+2713, comfort/weight rating) render natively in Inkscape.
4. **Rich, Inkscape-friendly hierarchy**:
   - Every `<g>` element **must** have a unique kebab-case `id` and a clear English `inkscape:label`.
   - Every `<text>` element **must** have a unique kebab-case `id` and `inkscape:label`.
   - **Bind every label with its fill-in box/line/checkbox** inside a parent `<g>` (e.g., `#field-region` holds `#label-region` and `#line-region`; `#opt-deep` holds `#cb-deep` and `#label-deep`).
5. **Phase-aligned shared cut seam**:
   - `#sheet-cut-outline` MUST be a `<path>` (NOT a `<rect>`) with vertical edges drawn **top-to-bottom** and a dash period dividing `118` and `178` evenly:
     ```xml
     <path id="sheet-cut-outline" inkscape:label="Cut Outline (118x178mm)"
           d="M 0,0 H 118 M 0,178 H 118 M 0,0 V 178 M 118,0 V 178"
           fill="none" stroke="#c4c7ca" stroke-width="0.25"
           stroke-dasharray="1 1" />
     ```
   - Why? On a clockwise `<rect>`, the master's right edge runs down while the `<use>` clone's left edge runs up, putting `stroke-dasharray="1 1"` 180° out of phase and turning the shared center seam (`x = 118 mm`) into a solid line!
6. **Native Inkscape `<linearGradient>` rules (critical for Inkscape GUI)**:
   - Gradients written with `gradientUnits="objectBoundingBox"`, percentage offsets (`0%`), or bare `stop-color` attributes often work in PDF exports yet **fail to render in Inkscape's interactive GUI**.
   - Always keep `#grad-visibility`, `#grad-current`, and `#grad-swell` in `<defs>` using Inkscape's native format:
     - `gradientUnits="userSpaceOnUse"`
     - `inkscape:collect="always"`
     - Explicit sheet-local bar coordinates (`x1`, `y1`, `x2`, `y2`) matching the exact geometry of `#bar-vis`, `#bar-cur`, and `#bar-swell`
     - Strict decimal stop offsets (`0`, `0.28`, ..., `1`)
     - Unique `<stop id="...">` elements with inline CSS `style="stop-color:#...;stop-opacity:1;"`
     - Inline `style="fill:url(#grad-...);fill-opacity:1;stroke:#1e2024;stroke-width:0.28;"` on each bar `<rect>`
   - **Whenever you move or resize `#bar-vis`, `#bar-cur`, or `#bar-swell`, you MUST update the matching `<linearGradient>`'s `x1`, `y1`, `x2`, `y2`!**
7. **Component-specific visual standards (V2.4)**:
   - **Alphabetical checklists**: Keep items strictly alphabetical within each of the 3 horizontal cards (`Style`, `Features`, `Gear`). Current items:
     - `Style` (8): `Altitude`, `Boat`, `Deep`, `Fresh`, `Night`, `Salt`, `Shore`, `Training`
     - `Features` (8): `Cave`, `Muck`, `Pinnacle`, `Reef`, `Rock`, `Sand`, `Wall`, `Wreck`
     - `Gear` (7): `Camera`, `Hook`, `Knife`, `Light`, `Scooter`, `Slate`, `SMB`
   - **Header (`#header-section`)**: Outer border spans `y = 4.6..36.2 mm` (`height = 31.6 mm`, giving reliable top print margin). Top row sits inline at `center y = 10.80 mm`: `Dive#` (`10.9 × 6.12 mm`), `Date` (`22.35 × 6.12 mm`), inline `Rep` (`7.4 × 6.12 mm`), and squeezed 5-star pill (`19.8 × 4.2 mm`, star pitch `3.68 mm`). Bottom-row boxes (`Time-in`, `Out`, `Duration`) are `6.12 mm` tall.
   - **Dive Profile (`#dive-profile`)**: Blue contour line (`#2265ad`) + `SS` checkbox + 6 uniform **3-digit entry boxes (`9.0 × 5.4 mm`)** (`SI`, `A°C`, `S°C`, `B°C`, `Avg.m`, `Max m`) + centered **`Buddy` box (`20.5 × 5.4 mm`)** aligned horizontally between `SI` and `A°C` above the dashed surface guide. No `B-time` field (`B°C` sits in the bottom trough). **`Max m` sits visibly lower than `Avg.m`** (`3.2 mm` lower, aligned flush with the bottom depth line `y = 70.6 mm`).
   - **Dive Watch (`#dive-watch`)**: Minimalist abstract round bezel (`r = 13.0 mm` outer, `r = 11.35 mm` white dial, smooth tapered black strap stubs each with **2 horizontal white rounded-pill vent cutouts** to reduce ink, 4 cardinal pips, single 3 o'clock crown nub, thin `#a4cae0` crosshairs). Quadrant order: **TL `N₂%`**, **TR `CNS-O₂%`**, **BL `Heart`**, **BR `RMV`**.
   - **Weather Icons (`#weather-icons`)**: All 4 cloud-based icons (`Cloudy`, `Partly Cloudy`, `Rain`, `Windy Rain`) **must share the exact same canonical `3.6 × 2.2 mm` cloud path `d` string**, scaled uniformly (`1.10×`) alongside `Sunny` and arranged on an upright regular pentagram.
   - **Condition Bars (`#conditions-bars`)**: `Vis: 0m / 10m / 20m`, `Cur: none / mod / high`, `Swell: 0m / 1.5m / 3m`.
   - **Exposure Suits & Bootie (`#exposure-suits`)**: Slimmed, pocket-free Drysuit (smaller boots, exact same `18.40 mm` height `y = 96.25..114.65 mm` as Full Wetsuit), Full Wetsuit, and Shorty share aligned neck/shoulder baselines and identical `2.64 × 2.68 mm` chest checkboxes; `#suit-bootie` uses a streamlined silhouette (smooth heel, gentle arch sole, rounded low-profile toe, no chunky heel/toe plates).
   - **Rating Strips Twin Parity**: `#suit-thermal` (`H | ✓ | C`) sits horizontally directly below `#suit-thickness` (`mm`) at the **exact same size (`7.2 × 2.5 mm`, three `2.4 × 2.5 mm` cells) and horizontal baseline (`y = 107.88..110.38`)** as `#weight-rating-strip` (`L | ✓ | H`) inside the Dive Weight icon.
   - **Scuba Tank (`#gas-tank`)**: Valve/knob, `#tank-cells` (`10.00 × 21.80 mm`) positioned at `y = 46.40..68.20` with compact `St` / `Al` cells paired with a wider/shorter `L` cell, equal rows for `O₂%`, `In`, `Out`, and **inverted triangle `∇`** (do not change to `Δ`), black boot with white `Bar`.
   - **Footer (`#footer-section`)**: Light-gray (`#8d9399`) **`Notes / Stamp / Stickers`** label + 5 writing lines (Lines 1–3 full width `x = 14.8..114.8 mm`; Lines 4–5 `x = 14.8..54.2 mm` wrapping cleanly left of the sign box) paired with a compact bottom-right **`Sign / Verify`** box (`58.0 × 12.5 mm`, `y = 162.5..175.0 mm`, `0.36 mm` `#8d9399` border, `Buddy`, `DM`, `Instructor#`).
   - **Left-Margin Credits, Badge & QR Code**: Keep `Doug Aberdeen`, version string (currently `V2.4 2026`, no separate `"Creative Commons"` text line), and the `1.2×` rotated vector `CC BY-NC` badge (`baseline y = 102.6 mm`) centered between holes #3 (`y = 68.0 mm`) and #4 (`y = 119.0 mm`). Keep `#repo-qr-code` (vector V2-L QR encoding `HTTPS://GITHUB.COM/DOUGABERDEEN/SCUBALOGSVG`, `transform="translate(1.00, 80.80)"`, modules at `x = 3.40..13.40 mm`, `y = 164.80..174.80 mm`) below hole #6 (`y = 157.0 mm`).
   - **Back Notes Page (`#notes-sheet-master` / `#notes-sheet-clone`)**: Positioned flush **bottom-left** on Page 2 (`x = 0..236 mm`, `y = 32..210 mm`), rotated **`180°`** (`translate(118, 430) rotate(180)`) for **Long-Edge Flip** duplexing. Clean & open layout with gray `"Notes:"` header (`#8d9399`, `3.2 mm`) + **23 faint gray horizontal lines** (`#cfd3d7`, `0.24 mm`) at **`7.0 mm` pitch** (`local y = 17.8..171.8 mm`, `local x = 4.8..103.2 mm`), staying `5.35 mm` clear of punched holes. No cut outlines or hole circles on Page 2.

### 3. Color Palette Tokens

| Role | Hex | Usage |
| :--- | :--- | :--- |
| Primary text | `#15151a` | All labels, titles, ticks, credits |
| Solid silhouettes | `#0a0a0c` | Dive watch, scuba tank, weight, exposure suits |
| Weather cloud stroke | `#1a1a1f` | Weather icon outlines (`~0.28 mm` rendered) |
| Heavy card borders | `#969da2` / `#8d9399` | Header outer border (`#969da2`), `Sign / Verify` thin `0.36 mm` border, tank/weight internal dividers, `"Notes / Stamp / Stickers"` label, and back-page `"Notes:"` title (`#8d9399`) |
| Input boxes & inner rules | `#b8bcbf` | Fill-in rectangles, writing lines, band frames, section dividers |
| Back-page ruled lines | `#cfd3d7` | 23 faint horizontal `7.0 mm`-pitch lines on Page 2 (`0.24 mm` stroke) |
| Light-blue accents | `#a4cae0` | Checklist card borders & titles, watch dial crosshairs |
| Star pill & surface guide | `#b4d4e8` | 5-star pill outline, dashed profile surface guide |
| Star gold | `#e6ab2e` | 5-star rating outlines |
| Dive profile curve | `#2265ad` | Blue depth contour line (`0.95 mm`) |
| Sun gold | `#e2b238` | `Sunny` and `Partly Cloudy` sun discs & rays |
| Rain blue | `#3167a3` | Rain drops & driving rain streaks |
| Muted internal labels | `#a8adb3` | `St`, `Al`, `L`, `H`, `✓`, `C`, `L`, `✓`, `H` |
| Cut outline / binder holes | `#c4c7ca` / `#aeb2b7` | Dotted `118 × 178 mm` perimeter (`#c4c7ca`), 6 Filofax holes (`#aeb2b7`) |

**Gradient stops (`userSpaceOnUse`, `x1="25.4" x2="81.4"`)**:
- `grad-visibility` (`y="79.775"`): `0:#16488a → 0.28:#3165a6 → 0.58:#7ba0c4 → 0.84:#c9d7e4 → 1:#f1f5f9` (white `0m` label on dark left)
- `grad-current` (`y="84.675"`): `0:#f2f4f5 → 0.24:#c8c9cc → 0.54:#a46676 → 0.8:#b9465e → 1:#c74361`
- `grad-swell` (`y="89.575"`): `0:#f2f4f2 → 0.24:#c5d3c7 → 0.52:#829d76 → 0.78:#5e7f48 → 1:#53743b`

### 4. Internal SVG Element Hierarchy

```text
svg#svg-scuba-dive-log (297mm × 210mm, viewBox="0 0 297 210")
├── sodipodi:namedview#namedview-dive-sheet (document-units="mm")
│   ├── inkscape:page#page-front         "Front (Dive Log)" [x=0, y=0, 297×210]
│   └── inkscape:page#page-back          "Back (Notes)" [x=0, y=220, 297×210]
├── defs#dive-sheet-defs
│   ├── linearGradient#grad-visibility   "Visibility Gradient (0m to 20m)"
│   ├── linearGradient#grad-current      "Current Gradient (none to high)"
│   └── linearGradient#grad-swell        "Swell Gradient (0m to 3m)"
├── g#dive-sheet-master                  "Dive Sheet (Master)" [translate(0, 0)]
│   ├── g#page-guides                    "Page Cut Outline & Binder Holes"
│   │   ├── path#sheet-cut-outline       (118×178mm phase-aligned dotted path)
│   │   └── g#filofax-binder-holes       (#filofax-hole-1..6, cx=6.5mm, y=30.0..157.0mm)
│   ├── g#header-section                 "Header Box" [y=4.6..36.2]
│   │   ├── g#header-star-rating         (5-star pill, 19.8mm wide, inline)
│   │   ├── g#field-dive-number          (Dive# + 10.9×6.12mm box)
│   │   ├── g#field-date                 (Date + 22.35×6.12mm box)
│   │   ├── g#field-rep                  (Rep + 7.4×6.12mm inline box)
│   │   ├── g#field-region               (Region + line)
│   │   ├── g#field-center               (Center + line)
│   │   ├── g#field-site                 (Site + line)
│   │   ├── g#field-time-in              (Time-in + 6.12mm-tall box)
│   │   ├── g#field-out                  (Out + 6.12mm-tall box)
│   │   └── g#field-duration             (Duration + 6.12mm-tall box)
│   ├── g#instrument-row                 "Instrument Dashboard Row" [y=38.6..74.8]
│   │   ├── g#dive-profile               (SI, Buddy, A°C, S°C, B°C, SS, Avg.m, Max m)
│   │   ├── g#dive-watch                 (Abstract watch, vented straps: N2%, CNS-O2%, Heart, RMV)
│   │   └── g#gas-tank                   (Valve, St/Al/L, O2%, In, Out, ∇, Bar boot)
│   ├── g#environment-band               "Environment Band" [y=76.6..92.4]
│   │   ├── g#conditions-bars            (Vis 0/10/20m, Cur, Swell)
│   │   └── g#weather-icons              (5 icons, canonical cloud, 1.10× pentagram)
│   ├── g#exposure-and-weight-band       "Exposure Suits & Weight" [y=94.2..117.4]
│   │   ├── g#exposure-suits             (Slim Drysuit/Wetsuit/Shorty, Hood, Glove,
│   │   │                                 streamlined Bootie, mm box, H|✓|C strip, Other box)
│   │   └── g#dive-weight-wrap           (Weight silhouette, value box, L|✓|H, KG)
│   ├── g#checklists-band                "Horizontal 3-Card Checklists" [y=119.4..135.4]
│   │   ├── g#panel-style                (8 alphabetical options)
│   │   ├── g#panel-features             (8 alphabetical options)
│   │   └── g#panel-gear                 (7 alphabetical options)
│   ├── g#footer-section                 "Notes / Stamp / Stickers & Sign / Verify"
│   │   ├── g#field-notes-stamp-stickers (#8d9399 label + 3 full & 2 wrapped lines)
│   │   └── g#sign-verify-section        (58×12.5mm, 0.36mm border, Buddy, DM, Instructor#)
│   ├── g#credits-text                   ("Doug Aberdeen", "V2.4 2026")
│   ├── g#cc-by-nc-badge                 "CC BY-NC Badge" (rotated -90°, 1.2×)
│   └── g#repo-qr-code                   "Repository QR Code (GitHub)" [x=3.4..13.4, y=164.8..174.8]
├── use#dive-sheet-clone                 xlink:href="#dive-sheet-master" x="118" y="0"
├── g#notes-sheet-master                 "Notes Sheet Back (Master, Long-Edge Duplex 180°)" [translate(118, 430) rotate(180)]
│   ├── text#notes-page-title            "Title: Notes:" (#8d9399)
│   └── g#notes-ruled-lines              (#notes-line-01..23, 7.0mm pitch, y=17.8..171.8)
└── use#notes-sheet-clone                xlink:href="#notes-sheet-master" x="118" y="0"
```

### 5. Agent Editing, Export & Verification Workflow

When modifying `ScubaLog_118x178.svg` (always the starting point before regenerating any alternate-format variants or PDFs), always perform these steps before committing:

1. **Preserve XML & hygiene**: Ensure valid XML, 0 duplicate `id`s, 0 `<image>` rasters, 0 missing `<g>` `inkscape:label`s or `<text>` `id`s, and 100% consistent `Arial Rounded MT Bold, Google Sans, sans-serif` font stack.
2. **Verify checklist sorting & cloud parity**: Confirm all 3 checklist cards remain strictly alphabetical and all 4 cloud-based weather icons share the exact same canonical path `d` string.
3. **Sync gradients & multi-page PDF**:
   - Confirm `#grad-visibility`, `#grad-current`, and `#grad-swell` `x1/y1/x2/y2` match `#bar-vis`, `#bar-cur`, and `#bar-swell`.
   - Re-export the matching **2-page** PDF with Inkscape CLI (macOS example — Inkscape automatically exports both `<inkscape:page>` elements):
     ```bash
     /Applications/Inkscape.app/Contents/MacOS/inkscape \
       ScubaLog_118x178.svg \
       --export-type=pdf \
       --export-filename=ScubaLog_118x178.pdf
     ```
   - Verify the PDF has **2 A4 Landscape pages** and that Page 2 remains aligned for **Long-Edge Flip** duplexing (`x_back = x_front`, `y_back = 210 - y_front`) whenever margins or binder holes change — front holes at `cx = 6.5, 124.5 mm` (`r = 2.95 mm`) must clear Page 2 ruled lines at `x = 14.8..113.2` and `132.8..231.2 mm` (`5.35 mm` clearance).
4. **Visually inspect zoomed crops**: Render any modified region at 400 DPI before accepting the edit:
   ```bash
   /Applications/Inkscape.app/Contents/MacOS/inkscape \
     ScubaLog_118x178.svg \
     --export-id=dive-profile --export-id-only --export-margin=2 --export-dpi=400 \
     --export-type=png --export-filename=check_region.png
   ```
   Verify zero text/border collisions, clean clearance on both the left master and right `<use>` clone, and phase-aligned dotted seam at `x = 118 mm`.
5. **Version bump**: On milestone releases, update `#credit-version` (both `inkscape:label` and `<text>` content) before regenerating the PDF and pushing both files together.
6. **Derived formats & README links**: Whenever you edit `ScubaLog_118x178.svg`, propagate matching updates to all 5 derived variants (`ScubaLog_118x178_US.svg`, `ScubaLog_A5.svg`, `ScubaLog_A5_US.svg`, `ScubaLog_Personal.svg`, `ScubaLog_Personal_US.svg`) and re-export all 6 PDFs. Whenever you add a **new format or variant** (`.svg` + `.pdf`), add direct download links for both files to the **Direct Downloads** table in `README.md`.

### 6. Derived Formats & US Customary Unit Mapping

All alternate sizes and unit variants keep the exact V2.4 iconography, font stack, native `userSpaceOnUse` gradient rules, canonical cloud path, alphabetical checklists, pure-vector guarantee, and Long-Edge Flip duplex Page 2 architecture:

- **A5 (`ScubaLog_A5.svg`, `ScubaLog_A5_US.svg`) — 2-up `148.5 × 210 mm` on A4 Landscape:**
  - Single center cut (`#sheet-cut-outline`: `M 0,0 V 210 M 148.5,0 V 210`); clone at `x="148.5"`.
  - **Two-column asymmetric sidebar layout**: full-width Header, left column (`Dive Profile`, `Environment`, `Exposure Suits`), subtle `#f6f9fc` right instrument sidebar (`Dive Watch` over side-by-side `Tank` + `Weight`), full-width 3-card `Checklists`, enlarged `Notes / Stamp / Stickers` (`66.5 mm`, 9 lines wrapping around `Sign / Verify`).
  - Filofax A5 6-ring holes: `cx="10.0"`, `r="2.95"`, `cy="32.0, 51.0, 70.0, 140.0, 159.0, 178.0"` (`19-19-70-19-19 mm`); `#repo-qr-code` at `translate(2.60, 105.20)`.
  - Page 2 duplex back notes: `translate(148.5, 430) rotate(180)`, `26` lines at `7.0 mm` pitch (`u = 7.0..131.0`, `v = 22.0..197.0`, `4.55 mm` hole clearance).
- **Personal / Bible (`ScubaLog_Personal.svg`, `ScubaLog_Personal_US.svg`) — 3-up `95 × 171 mm` on A4 Landscape:**
  - Flush top-left `285 × 171 mm` (`#dive-sheet-master` + clones at `x="95"` and `x="190"`); phase-aligned `#sheet-cut-outline`: `M 0,0 H 95 M 0,171 H 95 M 0,0 V 171 M 95,0 V 171`.
  - **Panoramic Profile + Hardware Row layout**: full-width Header, panoramic `Dive Profile` (`25.3 mm`), `#f6f9fc` `Hardware Row` (`32.0 mm` — expanded `Dive Watch` `r=12.1 mm`, slim proportional `11.4 mm`-wide `Tank`, `Dive Weight`), `Environment` (`13.4 mm`), `Exposure Suits` (`17.4 mm`), 3-card `Checklists` (`14.3 mm`), and a unified rounded `Notes / Stamp / Stickers` + `#f8f9fb` `Sign / Verify` card (`29.0 mm`, `#f3f5f7` header bar, `3` full-width ruled lines, dashed signature line, `Buddy`/`DM`/`Instructor#`).
  - Filofax Personal 6-ring holes: `cx="6.5"`, `r="2.75"`, `cy="22.0, 41.0, 60.0, 111.0, 130.0, 149.0"` (`19-19-51-19-19 mm`); `#repo-qr-code` uniformly scaled `0.85×` (`translate(0.48, 86.12) scale(0.85)`).
  - Page 2 duplex back notes: `translate(95, 430) rotate(180)` + clones at `x="95"` and `x="190"`, `22` lines at `6.8 mm` pitch (`u = 4.5..82.0`, `v = 18.5..161.3`, `3.75 mm` hole clearance).
- **Canonical US Customary Unit Mapping** (identical across `ScubaLog_118x178_US.svg`, `ScubaLog_A5_US.svg`, and `ScubaLog_Personal_US.svg`):

  | Field | Metric | US Customary |
  | :--- | :--- | :--- |
  | Air / Surface / Bottom Temp | `A°C`, `S°C`, `B°C` | `A°F`, `S°F`, `B°F` |
  | Max / Avg Depth | `Max m`, `Avg.m` | `Max ft`, `Avg ft` |
  | Tank Volume / Pressure | `L`, `Bar` | `ft³` (`<tspan>` superscript `3`), `PSI` |
  | Visibility Bar | `0m`, `10m`, `20m` | `0ft`, `30ft`, `60ft` |
  | Swell Bar | `0m`, `1.5m`, `3m` | `0ft`, `5ft`, `10ft` |
  | Weight | `KG` | `LB` (`L \| ✓ \| H` rating strip unchanged) |
  | Exposure Suit Thickness | `mm` | `mm` (kept in millimeters internationally) |

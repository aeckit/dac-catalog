# Drawing Style Guidelines for The DaC Catalog

This document defines the architectural drawing conventions, lineweights, scales, and styling standards for all details and constructs authored in `dac-catalog`.

---

## 1. Lineweight Hierarchy (`strokeWidth`)

In DaC, `strokeWidth` represents **annotative points** (1/72 inch on paper). The renderer automatically normalizes line thicknesses by drawing scale (`((strokeWidth / 72) / scaleMultiplier)`), ensuring lineweights remain visually constant across all viewports and sheet outputs.

All details and constructs should adhere to this 5-tier integer hierarchy:

| Level | `strokeWidth` | Drafting Purpose | Examples in DaC Details |
|---|---|---|---|
| **Fine / Thin** | `1.0` | Hatches, material textures, annotations, membranes, light fasteners, background/beyond lines, break lines | `TimberCross` hatch diagonals, soil/gravel/insulation hatches, dimension & leader lines, centerlines, hidden/dashed lines, 16d/8d nails, sill gasket, vapor barrier, building wrap, flashing, drip edge, framing edges beyond, break lines (`breakline`) |
| **Medium (Default)** | `2.0` | Cut wood/light-gauge framing, sheet goods, finishes, structural hardware | Studs, top/bottom/sill plates (`wood-section`), floor/rim joists, rafters, blocking, subfloor/wall sheathing, drywall, siding, stucco, trim, anchor bolts, joist hangers, hold-downs |
| **Heavy / Cut** | `3.0` | Primary masonry/concrete section cuts and site grade lines | Foundation stem walls, spread footings, turned-down slab edges, slab-on-grade cuts, CMU/masonry cuts, finish grade / ground line, primary envelope cut |
| **Bold / Reinforcement** | `4.0` | Embedded reinforcing steel and heavy structural steel profiles | Longitudinal rebar & hooks (`rebar-longitudinal`), stirrups, column ties, welded wire fabric, steel beams/angles/weld plates |
| **Extra Heavy** | `5.0` | Sheet-level borders & major callouts | — |

> [!NOTE]
> - **Fill-only shapes**: Solid filled elements without outlines (such as `rebar-section` dots or masking polygons) use `strokeWidth: 0`.
> - **Constructs**: Constructs (`scale: "1:1"`) inherit the parent detail's scale when embedded, so author construct `strokeWidth` values directly in these paper-point tiers.

---

## 2. Standard Scales for Details & Constructs

DaC models geometry in real-world units of **inches** (`1.0 = 1 inch`). Every document defines its drawing scale via the `scale` property, which maps model inches to paper inches:

| Scale String | Architectural Label | Paper Ratio | Standard Application |
|---|---|---|---|
| `"1:1"` | Full Scale | `1.0` | **Constructs** (reusable parametric parts: nominal lumber sections, clips, brackets, custom joinery) |
| `"3\" = 1'-0\""` | `3" = 1'-0"` | `1:4` (`0.25`) | **Close-Up Connection Details** (sill plate to foundation, joist hangers, flashing, weep holes) |
| `"1-1/2\" = 1'-0\""` | `1-1/2" = 1'-0"` | `1:8` (`0.125`) | **Framing Assembly Details** (floor-to-wall assemblies, roof eave/soffit, window head/sill/jamb) |
| `"1\" = 1'-0\""` | `1" = 1'-0"` | `1:12` (`0.0833`) | **Partial Wall Sections & Stair Conditions** (multi-story wall envelopes, stair stringers/treads, millwork runs) |
| `"3/4\" = 1'-0\""` | `3/4" = 1'-0"` | `1:16` (`0.0625`) | **Large Building Sections** (floor-to-floor overview sections) |

### Scale Selection Defaults:
- **Constructs**: Always use `"1:1"`.
- **Standard Details**: Default to `"1-1/2\" = 1'-0\""` for multi-member assemblies and `"3\" = 1'-0\""` for close-up connection conditions.

---

## 3. Color & Fill Policy

- **No colors by default**:
  - Do not hardcode custom hex colors for geometry outlines or strokes.
  - Omit `color` or set `"color": "auto"`. This allows the theme engine (`BlueprintTheme` vs. `PaperTheme`) to automatically manage stroke contrast (`var(--cad-stroke)`).
  - Omit `fill` or set `"fill": "none"`.
- **Material Differentiation**:
  - Differentiate materials through standard architectural **hatching patterns** rather than colored fills:
    - `hatch: "TimberCross"`: Cross-cut nominal lumber.
    - `hatch: "Concrete"`: Cast-in-place concrete footings, stem walls, and slabs.

---

## 4. Coordinate System & Reference Datums

- **Cartesian Coordinates**: DaC uses standard CAD Cartesian coordinates where **`+X` is to the right** and **`+Y` is up**. The renderer automatically handles Cartesian-to-SVG inverted Y translation.
- **Reference Origin `(0, 0)` Strategy**:
  - Position `(0, 0)` at a meaningful, repeatable architectural datum:
    - **Foundation Details**: Top of foundation concrete / underside of sill plate.
    - **Floor & Wall Details**: Top of subfloor or top of double top plate.
    - **Constructs**: Primary insertion or bearing point (typically the bottom-left corner `(0, 0)`).

---

## 5. Annotations & Dimensions

- **Dimensions**:
  - `offset`: Default `20` to `24` paper points from the measured geometry; stack tiers inside-out (sub-dimensions closest, overall dimensions farthest, incrementing by ~`16`–`20` pt per tier).
  - `fontSize`: Standard `11` pt.
  - `format`: Set `"format": "architectural"` for standard feet-and-inches notation (e.g., `3'-6"`), or `"decimal"` where fractional decimals are preferred.
- **Leaders & Text**:
  - Leader line `strokeWidth`: `1.0` pt.
  - `fontSize`: Standard `11` pt.
  - Use parametric expressions for centered labels (e.g., `"{parameters.lumberSize.width} / 2"`).
- **Positioning & Layout**:
  - **Exterior columns**: Place callouts outside the geometry/hatches in aligned left/right vertical columns (left-align text on the right, right-align on the left), grouped by the nearest side of the assembly.
  - **Order & spacing**: Stack callouts top-to-bottom in the same vertical order as their targets with uniform vertical spacing so text never collides.
  - **Clean leaders**: Never cross leaders; route straight horizontally or at ~`30°`–`60°` into a short horizontal landing tail. Use arrowheads for edges/lines and dots for material areas.
  - **Non-collision**: Keep dimensions, leaders, and text clear of geometry, breakline jogs/masks, and each other.

---

## 6. Annotation Scope & Building Code Discipline

Follow **Single Source of Truth**: state every requirement once at the highest level where it applies so catalog details remain reusable across jurisdictions and code editions.

| Content Type | Where It Belongs | Examples |
|---|---|---|
| **Local geometry, clearances, & layer order** | **Detail Canvas** *(when annotating)* | Short noun-phrase labels (`4" CONC. SLAB`, `PT SILL PLATE`), local clearances (`6" MIN. TO GRADE`, `1/2" ISOLATION JOINT`), trade handoffs (`LAP WRB OVER FLASHING`), local code exceptions (`5/8" TYPE X GYP. BD.`) |
| **Location-varying sizes, spacing, & elevations** | **Plan / Schedule** *(reference from detail)* | `REINF. PER PLAN`, `ANCHOR BOLT SPACING PER PLAN`, `DEPTH TO FROST LINE PER GEN. NOTES` |
| **Project-wide specs, standards, & universal rules** | **General Notes** *(omit from detail canvas)* | Concrete `f'c` (`3,000 psi`), ASTM/ACI/IRC/IBC citations, rebar grade/cover/lap splices, soil bearing (`psf`), compaction (`95% Proctor`), frost depth |
| **Design intent, datum, & code assumptions** | **`metadata.notes`** | Origin `(0, 0)` definition, assembly overview, assumed code or General Notes context |

- **Keep detail callouts brief**: Use concise noun phrases, not specification paragraphs.
- **Avoid hardcoding site/code variables**: Parameterize dimensions or point outward (`PER PLAN` / `PER GEN. NOTES`).
- **Use `metadata.notes` for context**: Record datum conventions and assumed code requirements in `metadata.notes` instead of cluttering the drawing canvas.

---

## 7. Sheet Cell Boundaries (`sheet_cell_bounds`)

Every `CAD::Detail` (not `CAD::Construct`) should include a dashed boundary rectangle representing the usable viewport of a single detail cell on a standard **12-up ARCH D (`24" × 36"`, `4 × 3` grid)** sheet: **`7.0" W × 6.25" H` on paper** (after sheet margins, title block, cell gutters, and bottom detail title).

### Usable Cell Dimensions in Model Inches (`paper / scaleRatio`)

| Scale | Paper Ratio | Boundary (`width × height`) | Target Geometry Core (`~4.5" × 5.25"` paper) |
|---|---|---|---|
| `"3\" = 1'-0\""` | `1:4` (`0.25`) | **`28" × 25"`** | `~18" × 21"` |
| `"1-1/2\" = 1'-0\""` | `1:8` (`0.125`) | **`56" × 50"`** | `~36" × 42"` |
| `"1\" = 1'-0\""` | `1:12` (`0.0833`) | **`84" × 75"`** | `~54" × 63"` |
| `"3/4\" = 1'-0\""` | `1:16` (`0.0625`) | **`112" × 100"`** | `~72" × 84"` |

### How to Draw It
- Add a `CAD::Shape::Rectangle` as the first entry in `geometry` using the fixed `componentId`: `"sheet_cell_bounds"` with `"visible": false` by default (temporarily set `"visible": true` while verifying fit/layout, then return it to `"visible": false` before finalizing):
  ```json
  {
    "componentId": "sheet_cell_bounds",
    "type": "CAD::Shape::Rectangle",
    "x": -20,
    "y": -28,
    "width": 56,
    "height": 50,
    "color": "auto",
    "fill": "none",
    "strokeWidth": 1.0,
    "strokeDasharray": "6,4",
    "visible": false
  }
  ```
- **Frame the assembly**: Choose `(x, y)` so the cut geometry sits cleanly within the rectangle while reserving `~2.0"–2.5"` paper width (`16"–20"` at `1-1/2"`, `24"–30"` at `1"`) for exterior callout columns and `~0.5"–0.75"` for dimension tiers.
- **Stay inside the box**: Keep all geometry, breaklines, dimensions, leaders, and callouts strictly within `"sheet_cell_bounds"`. Use breaklines to crop long runs—or step down one scale—rather than overflowing the boundary.

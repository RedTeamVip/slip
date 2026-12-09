# SLIP Changelog
**Site & Location Intelligence Platform**

---

## v1.0 — 2026-12-09

### Fixes
- **Import works again** — the Import button's hidden file input was missing from the page, so `.json` and encrypted `.slip` backups couldn't be restored. Both formats now import, including the passphrase prompt for `.slip`.
- **Full checklist on every engagement** — the setup screen no longer has objective/team pickers, so ~20 objective-gated items (RFID readers, lock-bypass attempts, cover story, device drops…) never appeared. An engagement with no objectives is now treated as full scope, and team-only items appear once 2+ operators are on the roster. *Completion % on existing engagements will drop slightly because these items now count.*
- **Sun times corrected** — the equation of time evaluated to −12 h, so sunrise/sunset/civil twilight in the location sheet were ~12 hours off. Now computed from the sun's right ascension (within a couple of minutes of NOAA).
- **PDF severity badges** — the report read `qcSev` while findings are saved as `severity`, so no badge printed. Findings now show INFO / LOW / MEDIUM / HIGH / CRITICAL.
- **KML export** — colors are now written as KML `aabbggrr` (red objectives were rendering blue), pins use a standard Google Earth icon tinted per type instead of emoji URLs that failed to load, and every type on a multi-type marker is listed.
- **Map footer** — a long per-type marker count no longer pushes Tools / List / Clear off-screen; it truncates with an ellipsis.

### Improvements
- **CSV export** lists every type on a marker (e.g. `Entry Point + RFID Reader + Camera`) and neutralises spreadsheet formula injection (cells starting with `=`, `+`, `-`, `@`).
- Export format version is now `1.0` (was still `0.3`).
- Service-worker cache renamed to `slip-v1-0` so installed PWAs pick up the new version; What's New shows once for v1.0.

### Docs
- New phone-first user manual with annotated screenshots and sample exports: `docs/MANUAL.md`.

---

## v0.8 — 2026-08-08

### Multi-Type Markers
- One pin can now represent multiple location features simultaneously (e.g. Entry + RFID + Camera at the same door)
- Long-press type picker is now a multi-select grid — toggle types on/off before placing
- "Place N types →" button confirms placement; single-type selections show the type label
- Map icon badge shows `+N` count when a marker carries extra types
- Popup chips display all secondary types with their color and icon
- Marker list and PDF report show all types joined with ` + `
- Activity log records all types on placement

### Open Source
- License gate removed — SLIP v0.8 is free and open source (MIT)
- All license-check logic, UI, and CSS removed from the codebase

### Bug Fixes
- Fixed marker photos not appearing in PDF export (`Object.values()` was stripping marker IDs; fixed with `Object.entries()`)
- Fixed POI scan failing silently — added fallback Overpass endpoint (`overpass.kumi.systems`) with retry logic and descriptive error toast
- Fixed mobile header client/date text sitting against the screen edge — corrected padding in ID-scoped mobile CSS rule
- Fixed stale `closeBtn` references after Proceed button replacement causing JS errors in chip-select flow

---

## v0.7 — 2026-06-18

### UX
- Bottom sheets (pin info, type picker, tools) can now be dismissed by swiping down
- Phase checklist items no longer steal keyboard focus on expand

### PWA
- Home screen install name changed to "SLIP"
- Manifest switched to `standalone` display
- Header respects `env(safe-area-inset-top)` for iOS notch clearance

### Bug Fixes
- Fixed `slip.html` truncation caused by an edit operation — rebuilt from complete v0.6 base
- Restored missing `showWhatsNew` / `closeWhatsNew` / `checkWhatsNew` functions

---

## v0.6 — 2026-06-17

### Mobile Map UX — Bottom Sheet Redesign
- Replaced floating vertical toolbar with a clean map surface
- Long-press opens a type picker bottom sheet for placing a specific marker type
- All map panels (type picker, tools, pin info) slide up as bottom sheets
- Armed type pill floats above the footer when a type is selected
- Draw mode pill appears at the top of the map when Zone or Route drawing is active

### Map Footer
- Removed live coordinate display
- TOOLS and LIST buttons expand to fill freed space

### Overpass POI Scan — OpSec Hardening
- Confirmation popup required before scan fires
- Bounding box jitter — query centre randomised ±~150m before transmission

### Bug Fixes
- Fixed STREET/Dark tile toggle rendering as solid red
- Fixed marker list panel staying open when tools sheet opened
- Fixed map footer bleeding through below pin info sheet
- Fixed `showMapToast` appearing below the footer

---

## v0.5 — 2026-06-16

### Mobile UX Overhaul
- Header shrunk to 40px on mobile
- Client/engagement name centered in header with cyan glow
- Export button hidden on mobile header
- Search bar collapses to tap-to-expand on mobile

---

## v0.4 — 2026-04-16

### PDF Export
- Full report generation with map screenshot, marker table, activity log, and checklist state
- Marker photos embedded in report

### Gear / Loadout Tracker
- Add, check off, and remove gear items before/during engagement

---

## v0.3 — 2026-04-12

### Phase Checklist
- Pre-built engagement phase tracking (recon, approach, entry, exfil)
- Notes per checklist item

### Activity Log
- Unified `QC_ENTRIES` log for all map and checklist events

---

## v0.2 — 2026-04-10

### Map Core
- Leaflet map with OpenStreetMap + satellite tile toggle
- Marker placement with type selector
- Popup info cards per marker
- Zone and route drawing (polygon + polyline)

---

## v0.1 — 2026-04-08

Initial concept — single HTML file, map canvas, basic marker drop.

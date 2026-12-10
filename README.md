# SLIP: Site & Location Intelligence Platform

A single-file PWA built for physical security red team engagements. Drop it on any device, open it in a browser: no install, no server, no internet required after the first load.

![Version](https://img.shields.io/badge/version-1.0-green) ![License](https://img.shields.io/badge/license-MIT-blue) ![PWA](https://img.shields.io/badge/PWA-offline--ready-orange)

[![User Manual](https://img.shields.io/badge/📖_Read_the_User_Manual-2ea44f?style=for-the-badge)](docs/MANUAL.md)

---

## What it does

SLIP gives a red team operator a live map workspace for the duration of a physical engagement:

- **Drop markers** for every relevant site feature: entries, exits, cameras, RFID readers, guard desks, badge printers, server rooms, parking, and more
- **Multi-type markers**: one pin can carry multiple types (e.g. Entry + RFID + Camera at the same door)
- **Photo capture** per marker: attach field photos that embed in the PDF report
- **POI scan**: Overpass API query for nearby points of interest (with OpSec jitter and fallback endpoint)
- **Zone and route drawing**: polygon and polyline overlays for perimeter and approach mapping
- **Structured notes** per marker with timestamp
- **Phase checklist**: pre-built engagement phase tracking (recon, approach, entry, exfil)
- **Gear / loadout tracker**
- **Operator identity**: set who you are before the engagement starts
- **PDF export**: full report with cover page, findings with severity, marker table with photos, gear, activity log, and checklist state
- **Offline-ready PWA**: install to home screen, works fully airgapped after first load

---

## Usage

Full walkthrough: **[User Manual](docs/MANUAL.md)** - a phone-by-phone guide with annotated screenshots, plus sample `.json`, `.kml`, `.csv` and PDF exports in [docs/samples](docs/samples).

1. Download `slip.html`
2. Open it in any modern browser (Chrome/Safari on mobile recommended)
3. Optionally: install to home screen for full PWA / offline mode
4. Set your operator name and engagement target in the header
5. Work the map

No account. No backend. No data leaves your device (POI scan is opt-in and shows an OpSec warning before firing).

---

## Files

| File | Description |
|------|-------------|
| `slip.html` | The entire application: all CSS, JS, and assets inline |
| `CHANGELOG.md` | Version history |
| `LICENSE` | MIT |

---

## Offline / airgapped use

Because everything is inlined, `slip.html` runs fully offline once downloaded. For airgapped environments: copy the file to a USB, open in browser. The only features that require a connection are the POI scan (Overpass API) and tile map loading. The base map will show a grey background offline, but all marker and annotation functionality works.

---

## Browser support

| Browser | Status |
|---------|--------|
| Chrome (desktop + Android) | ✅ Full support |
| Safari (iOS + macOS) | ✅ Full support |
| Firefox | ✅ Functional (PWA install limited) |
| Edge | ✅ Full support |

---

## Contributing

PRs welcome. Since this is a single-file app, all changes go into `slip.html`. Keep the file self-contained: no external dependencies at runtime.

---

## License

MIT. See [LICENSE](LICENSE).

---

## Disclaimer

This tool is intended for use by authorized security professionals conducting legitimate physical security assessments. Do not use it for unauthorized access or surveillance. The authors are not responsible for misuse.

# SLIP User Manual

**Site & Location Intelligence Platform: v1.0, phone edition**

This manual walks through SLIP the way you'll use it in the field: on a phone, one thumb, start to finish. Every screenshot is from a real run of SLIP on a phone-sized screen. The numbered arrows match the numbered list under each image.

> **About the screenshots.** Everything shown is **demo data**. "Acme Logistics (DEMO)" is a made-up client. The operators (Ghost, Wraith, Specter), findings and photos are invented, and the photos are generated placeholders. The map location was picked at random and has nothing to do with any real client or assessment. The street address in the location sheet has been blurred.

---

## Contents

- [1. Before you start](#1-before-you-start)
  - [Start screen](#start-screen)
- [2. Create an engagement](#2-create-an-engagement)
  - [Engagement info](#engagement-info)
  - [Who are you?](#who-are-you)
  - [Engagement list](#engagement-list)
- [3. Find your way around](#3-find-your-way-around)
  - [Header and phase strip](#header-and-phase-strip)
  - [Bottom navigation](#bottom-navigation)
- [4. Work the phase checklists](#4-work-the-phase-checklists)
  - [Filters](#filters)
  - [A checklist item](#a-checklist-item)
  - [Going Active: the preflight gate](#going-active-the-preflight-gate)
- [5. Quick Capture: observations, findings, follow-ups](#5-quick-capture-observations-findings-follow-ups)
- [6. The map](#6-the-map)
  - [Place a marker: long-press](#place-a-marker-long-press)
  - [Marker details](#marker-details)
  - [Tap a spot: location sheet](#tap-a-spot-location-sheet)
  - [Nearby POI scan: read the warning](#nearby-poi-scan-read-the-warning)
  - [Map tools](#map-tools)
  - [Draw a zone or route](#draw-a-zone-or-route)
  - [Marker list](#marker-list)
- [7. Gear](#7-gear)
- [8. Photos](#8-photos)
- [9. Notes, refs and the activity log](#9-notes-refs-and-the-activity-log)
  - [Entries](#entries)
  - [Log: the activity log](#log-the-activity-log)
  - [Refs](#refs)
- [10. Summary](#10-summary)
- [11. Export and backup](#11-export-and-backup)
  - [What the PDF report looks like](#what-the-pdf-report-looks-like)
- [12. Field tips and OpSec](#12-field-tips-and-opsec)
- [13. Sample output files](#13-sample-output-files)

---

## 1. Before you start

- **Open it:** go to `slip.html` (or your hosted copy) in Chrome on Android or Safari on iOS.
- **Install it (recommended):** use your browser's *Add to Home Screen* / *Install app*. SLIP then opens full-screen as **SLIP** and works offline after the first load.
- **Where your data lives:** in your phone's browser storage. Nothing goes to a server, and you don't need an account. Two features are exceptions because they talk to OpenStreetMap services: address lookups and the Nearby POI scan. Each one warns you first (see [OpSec](#12-field-tips-and-opsec)).
- **Map tiles need a signal.** Everything else works offline.

The first time you open a new version, a **What's New** card appears. Tap **Got it** to close it.

### Start screen

<img src="images/01-start-screen.png" width="560" alt="SLIP start screen with no engagements">

| # | Control | What it does |
|---|---------|--------------|
| 1 | **Import** | Loads an engagement from a `.json` backup or an encrypted `.slip` file. |
| 2 | **+ New** | Starts a new engagement. |
| 3 | **What's New** | Shows the release notes for this version and earlier ones. |

---

## 2. Create an engagement

### Engagement info

<img src="images/02-new-engagement.png" width="560" alt="New engagement form">

| # | Field | Notes |
|---|-------|-------|
| 1 | **Target / Client** | Required. Appears in the header, on the engagement card and on the report cover. |
| 2 | **Engagement #** | Optional, e.g. `ENG-2026-014`. Used in export file names. |
| 3 | **Start / End dates** | The header counts down the days remaining. |
| 4 | **Start Engagement** | Creates the engagement and opens it. |
| 5 | **Back** | Returns to the engagement list without saving. |

If you have past engagements, an **Or clone from a previous engagement** option appears under the button. It copies the engagement info so you don't retype it.

### Who are you?

Each time you open an engagement, SLIP asks who is holding the phone. Every check, note, photo and map pin you make is stamped with that name.

<img src="images/03-who-are-you.png" width="560" alt="Who are you modal">

| # | Control | What it does |
|---|---------|--------------|
| 1 | **Your name** | Type a name or callsign. |
| 2 | **→** | Adds the name to the team roster. |
| 3 | **Roster chip** | Tap your name to select it. Tap **×** on a chip to remove that operator. |
| 4 | **GPS Enable** | Turns location on, so coordinates get attached to findings and map markers. |
| 5 | **Proceed** | Enters the engagement as the selected operator. |

> To switch operators later, tap the green operator chip in the header.

### Engagement list

When you have engagements, the start screen lists them as cards.

<img src="images/04-engagement-list.png" width="560" alt="Engagement list with one engagement card">

| # | Control | What it shows or does |
|---|---------|-----------------------|
| 1 | **Engagement card** | Tap to open. Shows the client, engagement #, dates and days left. |
| 2 | **Progress** | How much of the checklist is complete. |
| 3 | **Current phase + flags** | The phase you're in (e.g. `P05`) and the number of flagged items. |
| 4 | **Edit** | Changes the client, engagement # or dates. |
| 5 | **Copy** | Duplicates the engagement. |
| 6 | **Delete** | Removes the engagement from this device. Export a backup first. |

---

## 3. Find your way around

### Header and phase strip

<img src="images/05-phases-screen.png" width="560" alt="Phases screen with header and phase strip">

| # | Element | What it shows or does |
|---|---------|-----------------------|
| 1 | **Engagement + countdown** | Client name, today's date and time, and days remaining. |
| 2 | **GPS status** | `GPS Off` / on. Location is controlled from the *Who are you?* screen. |
| 3 | **← Engagements** | Back to the engagement list. |
| 4 | **Operator** | Who you are right now. Tap to switch. |
| 5 | **Phase tab + progress** | The six phases: Pre-Eng, OSINT, Survey, Human, Active, Post-Eng. The bar under each tab fills as you complete it. |
| 6 | **Flag dot** | That phase has flagged items. |
| 7 | **Search** | Filters checklist items by keyword. |
| 8 | **Filters** | Filter by operator, status or flags (see below). |
| 9 | **Section** | Tap to expand or collapse. `8/8` = done / total. Green edge = section complete. |

### Bottom navigation

<img src="images/06-bottom-nav.png" width="520" alt="Bottom navigation bar">

| # | Tab | Purpose |
|---|-----|---------|
| 1 | **Phases** | The engagement checklists. |
| 2 | **Map** | Site map, markers, zones and routes. |
| 3 | **Gear** | Loadout and packing list. |
| 4 | **+** | **Quick Capture**: log an observation, finding or follow-up from anywhere. |
| 5 | **Photos** | Every photo in the engagement. The badge shows the count. |
| 6 | **Notes** | Entries, references and the activity log. |
| 7 | **Summary** | Flagged items, task assignments and **Export**. |

---

## 4. Work the phase checklists

### Filters

<img src="images/07-filters.png" width="560" alt="Checklist filters panel">

| # | Filter | Use it to… |
|---|--------|-----------|
| 1 | **Operator** | Show everything, only your items (**ME**), or one teammate's items. |
| 2 | **Unassigned** | Find items nobody owns yet. |
| 3 | **Status** | All / Pending / Done / N/A. |
| 4 | **Flagged** | Show only flagged items, i.e. what needs attention. |

### A checklist item

Tap the **row** to open its details. Tap the **checkbox** to check it off.

<img src="images/08-checklist-item.png" width="560" alt="Expanded checklist item">

| # | Control | What it does |
|---|---------|--------------|
| 1 | **Checkbox** | Checks the item off. SLIP records the time and assigns it to the current operator. **Swipe right** on a row to do the same. If you uncheck by mistake, tap **Undo** on the toast. |
| 2 | **Item number** | Section.item reference (e.g. `8.3`) for comms and debriefs. |
| 3 | **Photos, owners, note preview** | Photo count, who owns the item, and the first line of its note. |
| 4 | **N/A** | Marks the item not applicable. N/A items count as resolved. |
| 5 | **Flag** | Flags the item as critical. Flagged items show on the Summary tab and in the report. |
| 6 | **Assigned to** | Tap names to assign or unassign them. **+ add** adds someone new to the roster. |
| 7 | **Item photos** | Photos attached to this item. Tap one to view it; 📷 adds another. |
| 8 | **Notes** | Free text. Saves as you type. |
| 9 | **Photo** | Attaches a photo (camera or gallery) to this item. |
| 10 | **Done** | Saves the note to the log and collapses the item. |

### Going Active: the preflight gate

The first time you open **Phase 05 (Active)**, SLIP makes you confirm the basics first.

<img src="images/09-active-preflight.png" width="560" alt="Active phase preflight">

| # | Control | What it does |
|---|---------|--------------|
| 1 | **Three confirmations** | Authorization documented and accessible · emergency contacts confirmed and reachable · abort signal and exfil plan confirmed. Tap each one. |
| 2 | **Proceed to Active** | Unlocks the Active phase once all three are confirmed. |
| 3 | **Skip** | Bypasses the gate. Not recommended on a live job. |

---

## 5. Quick Capture: observations, findings, follow-ups

Tap the red **+** on any screen. This is the fastest way to get something down while it's happening.

<img src="images/10-quick-capture.png" width="560" alt="Quick Capture sheet with a finding">

| # | Control | What it does |
|---|---------|--------------|
| 1 | **Type** | **Observation** (field note), **Finding** (a security issue), or **Follow-up** (something to chase later). |
| 2 | **Severity** | Findings only: Info · Low · Med · High · Critical. |
| 3 | **Text** | What you saw or did. |
| 4 | **Attached photo** | Thumbnail of the photo you added. Tap **×** to remove it. |
| 5 | **Add photo** | Camera or gallery. You can attach more than one. |
| 6 | **Save** | Stamps the entry with the time and operator and files it under Notes. If GPS is on, SLIP also pins it on the map at your position. |
| 7 | **Cancel** | Discards the entry. |

---

## 6. The map

<img src="images/11-map.png" width="560" alt="Map with markers, a zone and a route">

| # | Element | What it does |
|---|---------|--------------|
| 1 | **Address search** | Jumps to an address or place. |
| 2 | **Zoom** | Or pinch. |
| 3 | **Marker + label** | Each pin's icon shows its type. The label is the marker's note, so keep notes short. |
| 4 | **Zone** | A drawn polygon (e.g. the target perimeter). Its area is added automatically. |
| 5 | **Route** | A drawn line (e.g. the approach path). |
| 6 | **Marker count** | Total markers with a per-type breakdown (shortened with “…” when long). |
| 7 | **Tools** | Zone, Route, Measure, and the Street/Satellite toggle. |
| 8 | **List** | Every marker, zone and route in one list. |
| 9 | **Clear map** | Removes every marker, zone and route, plus their photos. Tap it, then confirm on the “Tap again to clear all markers” prompt. |

### Place a marker: long-press

**Long-press** anywhere on the map to open the type picker. One pin can carry several types, for example a door that is an **Entry**, has an **RFID** reader and is covered by a **Camera**.

<img src="images/12-marker-type-picker.png" width="560" alt="Long-press marker type picker with three types selected">

| # | Control | What it does |
|---|---------|--------------|
| 1 | **Marker types** | Entry · Exit · Objective · Camera · Guard · RFID · Bypass · Note. Tap to toggle. |
| 2 | **Selected (✓)** | A check mark shows the type is selected. The first type you pick becomes the pin's main icon. |
| 3 | **Place N types →** | Drops the pin where you long-pressed. |

After you place a pin, a pill reading **"Tap map for another …"** stays on screen. While it's showing, each tap drops another pin of the same type. Tap **✕** on the pill to stop.

### Marker details

**Tap a pin** to open its card. When you first place a pin, the same card opens with the note box ready to type in.

<img src="images/13-marker-popup.png" width="560" alt="Marker card">

| # | Element | What it does |
|---|---------|--------------|
| 1 | **Primary type** | The pin's main type. The time it was placed is shown underneath. |
| 2 | **Extra types** | Chips for any additional types. |
| 3 | **Note** | The marker's note. It's also the label on the map. |
| 4 | **Photos** | Thumbnails plus a 📷 button to add more. |
| 5 | **Notes** | Edits the note. |
| 6 | **Done** | Closes the card. |
| 7 | **Delete** | Deletes the pin. Its photos are deleted too. |
| 8 | **+N badge** | Shows on the map icon when a pin has extra types. |

### Tap a spot: location sheet

**Tap** (don't hold) anywhere on the map to see the details of that spot.

The first time you do this, SLIP warns you that address lookups send coordinates to OpenStreetMap. Tap again to go ahead.

<img src="images/14-address-lookup-warning.png" width="560" alt="One-time address lookup warning">

<img src="images/15-location-sheet.png" width="560" alt="Location sheet with coordinates">

| # | Element | What it shows or does |
|---|---------|-----------------------|
| 1 | **Lat/Lng (WGS84)** | Decimal coordinates. |
| 2 | **UTM / MGRS** | Grid references for comms. |
| 3 | **Address lookup** | Reverse-geocoded street address. *Blurred in this demo.* |
| 4 | **Sun times** | Civil dawn, sunrise, sunset and civil dusk, in UTC. |
| 5 | **Nearby POI** | Scans the area for points of interest (see the warning below). |
| 6 | **Place Marker** | Drops a pin on this spot. |

### Nearby POI scan: read the warning

<img src="images/16-poi-scan-warning.png" width="560" alt="External query warning before POI scan">

| # | Element | What it means |
|---|---------|---------------|
| 1 | **What gets sent** | Your approximate location and the query type go to `overpass-api.de` (OpenStreetMap). SLIP jitters the coordinates by about 150 m first, but the general area is still visible to that server. |
| 2 | **Cancel** | Nothing is sent. |
| 3 | **Proceed** | Runs the scan. |

### Map tools

<img src="images/17-map-tools.png" width="560" alt="Map tools sheet">

| # | Tool | What it does |
|---|------|--------------|
| 1 | **Zone** | Draw a polygon: perimeter, restricted area, staging area. |
| 2 | **Route** | Draw a line: approach, egress, patrol path. |
| 3 | **Measure** | Tap points to measure a distance. |
| 4 | **Street / Satellite** | Switches the base map. |

All map sheets can be **swiped down** to close.

### Draw a zone or route

<img src="images/18-draw-shape.png" width="560" alt="Drawing a route">

| # | Control | What it does |
|---|---------|--------------|
| 1 | **Tap to add points** | Each tap adds a point. Zones need at least 3 points, routes at least 2. |
| 2 | **Undo** | Removes the last point. |
| 3 | **Done** | Finishes the shape and asks for an optional label. The area (zones) or length (routes) is added to the label. |
| 4 | **✕** | Cancels the drawing. |
| 5 | **Drawing Zone / Route** | Shows which kind of shape you're drawing. |

### Marker list

Tap **List** in the map footer.

<img src="images/19-marker-list.png" width="560" alt="Markers and POI list">

| # | Element | What it does |
|---|---------|--------------|
| 1 | **Marker row** | Type, note and time for each pin. |
| 2 | **Extra type icons** | Small icons for the additional types on a pin. |
| 3 | **Select** | Multi-select markers. |
| 4 | **Clear all** | Removes every marker. |
| 5 | **Zones & routes** | The same controls for drawn shapes. |
| 6 | **Close** | Back to the map. |

---

## 7. Gear

Your loadout as a checklist, grouped by category.

<img src="images/20-gear.png" width="560" alt="Gear list">

| # | Element | What it does |
|---|---------|--------------|
| 1 | **Search gear** | Finds an item by name. |
| 2 | **Filters** | Filter by category, status or operator. |
| 3 | **Category** | Tap to expand. `6/7` = packed / total. |
| 4 | **Packed** | Tap the box when the item is in the bag. |
| 5 | **Gear code** | `G-##` reference for comms and debriefs. |
| 6 | **N/A** | Not needed on this job. Excluded from the packed count. |
| 7 | **Who carries it** | Assign one or more operators. |
| 8 | **Specs / qty notes** | Firmware, quantity, condition, and so on. |
| 9 | **Not packed yet** | Empty box: still to pack. |

---

## 8. Photos

All photos in the engagement in one place, grouped by where they were taken.

<img src="images/21-photos.png" width="560" alt="Photos gallery">

| # | Element | What it shows or does |
|---|---------|-----------------------|
| 1 | **Source group** | **Map** (marker photos), **Phases** (checklist photos), **Other** (Quick Capture photos). |
| 2 | **Marker or item name** | What the photo belongs to. |
| 3 | **Thumbnail** | Tap to view it full-screen. |
| 4 | **Photo count** | Total photos in the engagement. |

<img src="images/22-photo-viewer.png" width="560" alt="Photo viewer">

| # | Control | What it does |
|---|---------|--------------|
| 1 | **Linked to** | The marker or item this photo belongs to. |
| 2 | **Delete** | Deletes the photo from the device. |
| 3 | **✕** | Closes the viewer. |

---

## 9. Notes, refs and the activity log

The **Notes** tab has three views: **Entries**, **Refs** and **Log**.

### Entries

<img src="images/23-notes-entries.png" width="560" alt="Notes entries">

| # | Element | What it does |
|---|---------|--------------|
| 1 | **Entries / Refs / Log** | Switches between the three views. |
| 2 | **Engagement header** | Operator, target, engagement # and date. |
| 3 | **Section** | Field Notes, Findings, Follow-up Items and Debrief Notes. Tap a section to collapse it. |
| 4 | **Time · operator · photo** | Who logged the entry and when. 📷 means it has a photo. |
| 5 | **✕** | Deletes the entry. |
| 6 | **Add entry** | Opens Quick Capture with the matching type preselected. |

<img src="images/24-notes-findings.png" width="560" alt="Findings section">

| # | Element | What it shows or does |
|---|---------|-----------------------|
| 1 | **Findings** | All findings, newest first. |
| 2 | **Severity badge** | INFO · LOW · MED · HIGH · CRITICAL. |
| 3 | **Severity + photo** | A critical finding with photo evidence attached. |
| 4 | **Add Finding** | Opens Quick Capture as a Finding. |
| 5 | **Follow-up items** | Things to chase with the client after the job. |

Further down, **Debrief Notes** is a free-text box for the hot-wash or debrief call. It saves as you type.

### Log: the activity log

Every action is timestamped and stamped with the operator: checks, N/A, flags, assignments, notes, photos, markers and shapes. Nothing goes unrecorded.

<img src="images/25-activity-log.png" width="560" alt="Activity log">

| # | Element | What it shows |
|---|---------|---------------|
| 1 | **Day divider** | Entries are grouped by day. |
| 2 | **Time · area · operator** | When, where in the app, and who. |
| 3 | **Assignment event** | Who assigned what to whom. |
| 4 | **Flag event** | 🚩 plus the item number and title. |
| 5 | **Note saved** | 📝 plus the item number and the note text. Checks, N/A, photos and map actions are logged the same way. |

### Refs

<img src="images/26-notes-refs.png" width="560" alt="Notes refs">

| # | Element | What it shows |
|---|---------|---------------|
| 1 | **All photos** | A grid of every photo, labeled by source (QC capture, Entry Point, Phase item…). |
| 2 | **Marker reference list** | Every map marker with type, note and time. |

---

## 10. Summary

<img src="images/27-summary.png" width="560" alt="Summary tab">

| # | Element | What it shows or does |
|---|---------|-----------------------|
| 1 | **Export Engagement** | Opens the export sheet (next section). |
| 2 | **Flagged items** | Every flagged checklist item, with time. |
| 3 | **Task assignments** | Items grouped by who owns them, with counts. |

---

## 11. Export and backup

Open the sheet from **Summary → Export Engagement**.

<img src="images/28-export-sheet.png" width="560" alt="Export sheet">

| # | Option | Output |
|---|--------|--------|
| 1 | **Save as JSON** | Full backup: checklist, notes, markers and photos in one plain file, with no password. Restore it with **Import**. |
| 2 | **Save as .slip** | The same backup **AES-256 encrypted**. You set a passphrase and confirm it. **Send the passphrase separately, never in the same message as the file.** Restore it with **Import** and the passphrase. |
| 3 | **Export KML** | Markers, zones and routes for Google Earth, Google Maps or GIS tools. |
| 4 | **Export CSV** | A marker table (type, label, note, lat/lng, area/length, timestamp) for Excel or Google Sheets. |
| 5 | **PDF sections** | Choose what goes in the report: cover, phase summary, flagged items, observations & findings, map markers, photos, gear, activity log, and optionally checked items and N/A items. |
| 6 | **Generate PDF Report →** | Opens the report in a new tab, then the print dialog. Choose **Save as PDF**. Your browser must allow pop-ups for SLIP. |
| 7 | **✕ Close** | Closes the sheet. |

### What the PDF report looks like

Pages from the demo engagement's report:

| Cover & phase summary | Field notes & findings |
|---|---|
| <img src="images/report-01-cover.png" width="400"> | <img src="images/report-02-findings.png" width="400"> |

| Activity log | Gear | Map markers |
|---|---|---|
| <img src="images/report-03-activity-log.png" width="260"> | <img src="images/report-04-gear.png" width="260"> | <img src="images/report-05-map-markers.png" width="260"> |

> **Back up every day.** SLIP keeps everything in this browser on this phone. If you clear browser data or lose the phone without a backup, the engagement is gone. Export an encrypted `.slip` at the end of each shift.

---

## 12. Field tips and OpSec

- **Data stays on the device.** The exceptions are the network calls below.
- **Network calls SLIP can make:**
  - **Map tiles**, from the satellite and street tile servers, whenever the map is visible.
  - **Address search and tap-to-inspect address lookup**, from OpenStreetMap (Nominatim). The first tap on the map shows a one-time warning about this.
  - **Nearby POI scan**, from `overpass-api.de` (fallback: `overpass.kumi.systems`). It always asks first and jitters your coordinates.
- **Keep marker notes short.** The note is printed on the map as the pin's label. Put the detail in a Quick Capture finding.
- **Flag as you go.** Flags feed the Summary tab and the report's *Flagged Items* section.
- **Use item and gear numbers on comms** (`8.3`, `G-48`) instead of reading out descriptions.
- **Switch operators when you hand the phone over** (header chip), so the log stays accurate.
- **Encrypted export for anything that leaves the phone.** Use the `.slip` format and send the passphrase out-of-band.

---

## 13. Sample output files

Real exports from the demo engagement, in [`samples/`](samples/):

| File | What it is |
|------|------------|
| [`sample-markers.csv`](samples/sample-markers.csv) | **Export CSV** output from v1.0, unedited. Every type on a marker is listed. |
| [`sample-map.kml`](samples/sample-map.kml) | **Export KML** output from v1.0, unedited. Opens in Google Earth with color-coded pins. |
| [`sample-backup-excerpt.json`](samples/sample-backup-excerpt.json) | An **excerpt** of the JSON backup showing its structure. Photo data and most log entries were trimmed; a real backup carries every photo as base64. |
| [`sample-report-pages.pdf`](samples/sample-report-pages.pdf) | Rendered pages of the PDF report (cover, findings, activity log, gear, map markers). |

---

*SLIP v1.0 · [redteam.vip](https://redteam.vip) · For authorized security assessments only.*

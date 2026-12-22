# CBRN Defence Field Calculator

Planning calculator for CBRN defence: CS gas hut charge and timeline, work/rest
and hydration, isolation radius and spread tracking, decon solutions and
decon timings, radiation dose and personnel dose register, IPE life, MCM,
detection readouts and survey. Built from CAF B-GJ-005-311 (FP-020, FP-021,
FP-030, FP-040) and the Transport Canada ERG 2024.

**Open the app:** https://topsheetz.github.io/cbrn-field-calculator/

Commander's and Trg O's judgement governs. This is a planning aid — confirm by
detection, survey and current direction.

## Use it on any device

Everything runs on the device. Nothing you enter is sent anywhere; sessions,
the dose register and settings are stored only in that device's browser.

| Device | How |
|---|---|
| **PC (Windows / Mac / Linux)** | Open the link in Edge or Chrome. To install: the **Install app** icon in the address bar (or menu → Apps → Install). Or download the repository (**Code → Download ZIP**), unzip, and double-click `index.html` — works fully offline. |
| **Android** | Open the link in Chrome → menu ⋮ → **Install app** / **Add to Home screen**. |
| **iPhone / iPad** | Open the link in **Safari** → Share → **Add to Home Screen**. Open it from the home-screen icon. |

After the first visit with a connection, the installed app works **offline**.
iPhone cannot run the downloaded `index.html` file directly (Files and Mail
previews turn scripts off) — use the link above. A native iOS wrapper for
fully offline, managed-device deployment is in [`ios-app/`](ios-app/).

## Moving data between devices

- **Save / Open** (top of the app): named sessions.
- **Save / Open → Transfer Between Devices**: one file (or text for email)
  with sessions, the dose register and settings; import it on the other device.
- **Dose Register → Export register (Excel)**.

Clearing the browser's site data deletes what the app stored — export the dose
register and a transfer file regularly. The dose register holds personal dose
records; keep exports on approved systems.

## Updating the app

Replace `index.html`, then bump all three version markers and push:

1. `APP_VER` near the top of the first script block in `index.html`
2. `VERSION` at the top of `sw.js` (e.g. `cbrn-calc-1.5`)
3. `version` in `version.json` (plus `built` and a short `notes` line)

Installed copies pick the new files up the next time they are opened with a
connection. On start-up the app also asks `version.json` whether a newer
version exists; if the server does not answer within 3 seconds it finishes
starting on the version already installed and says nothing. When a newer
version is found it shows a bar at the top with **Update now**, which clears
this app's offline cache and reloads. Saved sessions and the dose register are
untouched by an update.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app (includes the PDF reader used for publication import/search) |
| `manifest.webmanifest`, `icon-*.png` | Install as an app on phones and PCs |
| `sw.js` | Offline cache |
| `ios-app/` | Optional native iPhone/iPad wrapper source (Xcode) |
| `THIRD_PARTY_LICENSE-pdfjs.txt` | Licence for the embedded Mozilla pdf.js (Apache 2.0) |

## Sources and notices

- CAF B-GJ-005-311/FP-020, FP-021, FP-030, FP-040 (2013) and current direction
  as entered in the app's References tab.
- Emergency Response Guidebook 2024 — Transport Canada (CANUTEC) with U.S. DOT,
  SCT Mexico and CIQUIME.
- Embedded Mozilla pdf.js 6.2.108 — Apache License 2.0.

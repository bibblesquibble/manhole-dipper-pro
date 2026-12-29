# Manhole Dipper Pro

**Stop scribbling invert math on soggy paper with numb fingers.**

Manhole Dipper Pro is a **100% offline Android field-collection app** built for real survey crews standing over open storm boxes, sanitary manholes, catch basins, inlets, force mains, and water valve vaults. Type the rim and measure-downs, tap **Auto-Draw Pipes**, snap your photos, and kick out a crisp **4-up PDF sheet** straight from the tailgate—no cell signal, no logins, no ads, and no monthly subscription.

**Works literally anywhere on Earth.** Zero GIS servers, zero county limits, zero API keys.

---

## Install & Auto-Update (Android)

* **Direct APK:** Grab the latest signed release from [**Releases → Latest**](https://github.com/bibblesquibble/manhole-dipper-pro/releases/latest)
* **Automatic Updates (Recommended):** Tap [**Add to Obtainium**](https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/bibblesquibble/manhole-dipper-pro) — every new tag pops up as a 1-tap **Update** right over your existing install without wiping saved jobs.
* **Verify Downloads:** Every release includes `SHA256SUMS.txt` and is signed with the same persistent key.

---

## Built for Real Field Days (Not Demo Videos)

### Instant Math — Zero Silly Formatting
* Enter **Rim Elevation** and **Measure-Downs** for **WSE**, **SUMP**, and **6+ pipe rows** — elevations compute automatically ($\text{Elev} = \text{Rim} - \text{MD}$).
* Switch Structure Type to **Water Valve Vault** and the table flips straight to **`Top Pipe (MD ft)` / `Top Elev (ft)`**.
* **Forced 2-decimal output everywhere** — type `5`, `5.5`, or `12.2` and it prints cleanly as **`5.00`**, **`5.50`**, and **`12.20`** on PDFs, Supplemental Sheets, and CSVs.
* **`0"` Adjustment Rings automatically print as `/`** — just like crews actually write them.
* **US-friendly `MM/DD/YYYY` dates** on sheets, plus a checked-by-default **blank-structure skip** in the Pre-PDF Review modal so one accidental empty placeholder doesn't print a wasted Page 2.
* Live **Warning & Reminder badges** catch bad math (like an invert higher than the rim) before you pack up the hook and walk away.

### Sketches You Won't Accidentally Ruin With Your Thumb
* **Two-layer canvases** (`Structure Detail` & `Area Sketch — Not to Scale`): auto-drawn guides can never be erased by your ink layer.
* **Locked by default (`Scroll Safe`)** — swipe straight up or down past the canvases with **zero stray lines**. One tap unlocks drawing when you're ready, and switching structures automatically re-locks them.
* **Bottom navigation bar** (`← Prev`, `↑ Top`, `Next →`, `+ Add Structure`) sitting *below* the sketches and photos — jump to the next manhole and auto-scroll straight to the top of its ID box without ever touching a canvas.
* **Big, bold Auto-Draw Pipes:** Crisp `2×` (`720×720`) output with large white-haloed **`N/S/E/W`** and **`12" RCP` / `8" PVC`** labels so nothing clips or turns into unreadable ant-text.
* **Real `From / To` flow arrows:** Enter `W/E` and it *stays* `W/E` — drawing a bold downstream arrow pointing **East** right inside the barrel. *(Pressurized **Water Valve Vaults** automatically stay arrow-free.)*

### A 4-Up PDF Sheet Actually Worth Turning In
* Compact **`Notes:`** strip frees up room for **huge `136×136 pt` 1:1 square sketches** side-by-side (over **2× the drawing area** of cramped templates!).
* Long multi-line notes and extra pipe rows (7+) automatically spill onto **Supplemental Sheets** without clipping a single character.
* Bold, high-contrast vector checkmarks (`Closed Lid`, `Open Lid`, `Curb Lid`, `Bee Hive`, `Cone`, `Flat`, `Conc.`, `Brick`, `Flowline`) that stay unmistakably clear on screen and paper.
* 100% pure-JS offline PDF generation (`%PDF-1.4`) — works in deep basements, woods, and Airplane Mode.

### Photos That Never Turn Into a Junk Drawer
* Snap straight from the camera or pull from gallery with shot tags (`Cover / Lid`, `Interior / Invert`, `Area / Context`, `Condition / Issue`, `Other`) and captions.
* **Strictly organized Job-Number-First folders** — never a messy pile of loose structure numbers:

```text
ManholeDipperPro/Photos/
└── 26-1042/
    ├── photo_index.csv          (included in .zip export)
    ├── SMH-101/
    │   └── 26-1042_SMH-101_01_Cover_Lid.jpg
    └── CB-102/
        └── 26-1042_CB-102_01_Interior_Invert.jpg
```

* Keeps raw work shots out of your personal Gallery/DCIM (`saveToGallery: false`), auto-resyncs if you rename a Job #, Structure ID, or Tag, and bundles everything cleanly into **`Photos_<Job>.zip`**. *(Photos stay strictly out of the 4-up PDF.)*

---

## Privacy, Backups & Exports

* **Zero Cloud, Zero Tracking, Zero Accounts:** Your jobs, sketches, and photos live strictly on your device in IndexedDB.
* **CAD / Office Exports:** Clean **CSV export** (formula-safe), **JSON backup/restore** (note: JSON stores thumbnails only — run **Export Photos (.zip)** for full-resolution JPEGs!), and **4-up offline PDF**.
* **Fast Field Extras:** Copy Attributes (duplicate structure specs into a blank card in 1 tap), instant sidebar search + `⚠ Issues` filter, Undo/Redo on ink layers, Black & Red pens only, and a palm-rejection toggle.

---

## Quick FAQ

**Will updating the APK wipe my saved jobs?**
No. Every release is signed with the same persistent keystore so Android updates cleanly in place. *(Still hit **Save JSON** + **Export Photos** regularly on big jobs—phones drop into catch basins.)*

**Android warned "File might be harmful" when installing.**
Normal for any APK downloaded outside the Play Store. Only install releases straight from `github.com/bibblesquibble/manhole-dipper-pro`.

**Is it free?**
100% free, no ads, no feature locks.

---

## Support & Custom Firm Editions

If Manhole Dipper Pro saved your crew an afternoon with a wet clipboard, toss a **$5 Coke Zero** into the tip jar:

* **Tip Jar (Ko-fi):** [ko-fi.com/YOUR_KOFI_NAME](https://ko-fi.com/YOUR_KOFI_NAME)
* **Custom Firm Edition:** Want your company logo, firm header, and custom PDF fields baked into a private signed APK for your crews? Check the **Custom Firm Edition** commission slot on Ko-fi.

---

## Building From Source (Maintainers)

The entire app lives inside a single self-contained, zero-CDN HTML file: **`manhole-dipper-pro.html`**.

* **Package ID:** `com.manholedipperpro.field`
* **Wrapper:** Capacitor 7 + `@capacitor/camera`, `@capacitor/filesystem`, `@capacitor/share`, `@capacitor/app`
* **CI Pipeline:** `.github/workflows/build-apk.yml` validates syntax (`vm.Script`), configures the Gradle Google Maven Central mirror, builds a full-bleed dark-navy adaptive icon from `icon.png`, and signs release APKs using 4 repo secrets:
  * `ANDROID_KEYSTORE_BASE64`, `KEYSTORE_PASS`, `KEY_ALIAS`, `KEY_PASS`
* **Built-In Diagnostics:** Tap the **`MDP`** header badge **5 times** to run the isolated 9-test sandboxed Dev Diagnostic Suite (never touches real jobs!).
* **Tag to Release:** `git tag -a v1.0.x -m "Release notes" && git push origin v1.0.x`

> **Field Aid Notice:** Field collection and formatting tool only. Verify all measurements, elevations, pipe sizes, and flow directions independently before design, staking, or construction.
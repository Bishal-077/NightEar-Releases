# Changelog

All notable releases of **NightEar** for Android are documented here.

## [1.3.2] — 2026-12-30 (`versionCode: 6`)
### Added
- **Visible trash / delete icon** directly inside every **Night** report header, **Month** night list row, and **Settings → Past Nights** row — including the **Sample Night** preview.
- **Clear Sample** / **Delete Night** action stays visible on first launch, and clearing shows a clean empty state with a **Show Sample** restore button.

### Artifacts
- APK: `NightEar.apk` (`70,450 bytes`, Android 8.0–15)
- SHA-256: `7219a58c6783c57e4866320c314b5fa48a0b7a22d0b1d094c82676c2e0829ad4`

---

## [1.3.1] — 2026-12-30 (`versionCode: 5`)
### Fixed
- **In-app APK installer reliability:** launches on the Android UI thread, attaches `ClipData` and explicit `grantUriPermission` for resolved installer targets, validates ZIP/APK magic bytes, and falls back to `ACTION_INSTALL_PACKAGE`.
- Added `<queries>` package visibility for **Google Keep** (`com.google.android.keep`) and APK installer intents on Android 11–15 (`targetSdk 35`).
- Added an **Open in Browser** fallback button directly inside **Settings → App Updates** for phones whose OEM restricts in-app APK installs.

### Artifacts
- APK: `NightEar.apk` (`70,450 bytes`, Android 8.0–15)
- SHA-256: `272410a44e585db5db74f4f37d0489e13c35c76cac692836b57e9719618d341e`

---

## [1.3.0] — 2026-12-30 (`versionCode: 4`)
### Added
- **Night / Month / Year report views** right inside the **Report** tab with `<` / `>` period navigation, daily stacked bar chart (Month), 12-month drill-down chart (Year), and 400-night local retention.
- **Delete & Clear controls** directly in **Report** and **History**: delete a single night, **Clear This Month**, **Clear This Year**, or **Clear History** (with two-tap inline confirmation to prevent accidental wipes).
- **Native A4 PDF Export** (`android.graphics.pdf.PdfDocument`) for nightly, monthly, and yearly reports via the Android Save / Share / Print sheet.
- **One-tap Send to Google Keep** opens a new Google Keep note with your complete formatted analysis (falls back to Share Sheet if Keep isn't installed).

### Artifacts
- APK: `NightEar.apk` (`70,450 bytes`, Android 8.0–15)
- SHA-256: `c558137a65ccb1cb9c1514eea88a59a68179e6e87d311414969b13fd7334f401`

---

## [1.2.0] — 2026-12-30 (`versionCode: 3`)
### Added
- **Cough detection** with individual cough count, cluster grouping, and exact timestamps.
- **Wheeze / Heavy Breathing cues** via narrow-band tonal peak analysis (`500–2200 Hz`).
- **Moan / Fever cues** capturing sustained low-pitched vocalizations (`120–650 Hz`).
- **Loud speaking detection** distinguishing loud speech spikes from general room noise.
- **Ultra Low Power Mode** (default on): RMS pre-gating skips FFT in quiet stretches (~70–85% less overnight CPU), adaptive duty cycling in prolonged silence, zero WebView IPC when screen is off, and 60s disk heartbeat writes.
- Expanded **8-lane Overnight Timeline** and interactive live test buttons (**Rain, Snore, Cough, Wheeze, Moan, Loud Talk**).
- Health cue disclaimer clarifying acoustic tags are not medical diagnoses.

### Changed
- Switched default OTA manifest to `raw.githubusercontent.com/.../version.json` to eliminate GitHub API rate limits.

### Artifacts
- APK: `NightEar.apk` (`58,162 bytes`, Android 8.0–15)
- SHA-256: `0b14f17c6690b1bf0d36511daaca4da492107c88f57cebe34a9aa423b9c679e3`

---

## [1.1.0] — 2026-12-30 (`versionCode: 2`)
### Added
- Built-in **in-app OTA Updater** under **Settings → App Updates** with live download progress, green dot update indicator, auto-check on launch, and persistent keystore upgrades.
- Smooth midnight UI redesign (`#070B12`), sliding pill tab switcher, 60 fps interpolated spectrum visualizer, animated KPI count-ups, fade-in OLED dim mode, custom range sliders, and toast notifications.
- Hardware-accelerated WebView scrolling with zero launch flash.
- Private source / public APK-only repository separation (`NightEar` private, `NightEar-Releases` public).

---

## [1.0.0] — 2026-12-29 (`versionCode: 1`)
### Added
- Initial native Android APK (`com.nightear.app`).
- Screen-off `microphone` Foreground Service with `PARTIAL_WAKE_LOCK` and persistent ongoing notification with quick **I Woke Up** button.
- Pure-Java Radix-2 FFT acoustic classifier for **rain**, **snoring**, **thunder**, **sleep talking**, and **loud noise**.
- Native runtime `RECORD_AUDIO` and `POST_NOTIFICATIONS` permission flow with recovery banner.
- Morning Report summary, interactive timeline, saved history, Share Sheet export, and Live Demo Mode.

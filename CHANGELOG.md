# Changelog

All notable releases of **NightEar** for Android are documented here.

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

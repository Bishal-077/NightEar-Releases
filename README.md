<div align="center">
  <img src="./assets/banner.svg" alt="NightEar — On-Device Sleep Sound Monitor" width="100%" />

  <br />
  <br />

  <p>
    <a href="https://raw.githubusercontent.com/Bishal-077/NightEar-Releases/main/NightEar.apk">
      <img src="https://img.shields.io/badge/Download-NightEar_v1.3.2_APK-3B82F6?style=for-the-badge&logo=android&logoColor=white" alt="Download NightEar v1.3.2 APK" />
    </a>
    <a href="./CHANGELOG.md">
      <img src="https://img.shields.io/badge/Release_Date-Dec_30%2C_2026-11223A?style=for-the-badge&labelColor=0D1626" alt="Release Date Dec 30, 2026" />
    </a>
    <img src="https://img.shields.io/badge/Android-8.0%2B_(API_26–35)-38D9A9?style=for-the-badge&labelColor=0D1626&logoColor=white" alt="Android 8.0+" />
  </p>

  <p>
    <img src="https://img.shields.io/badge/APK_Size-68.8_KB-0D1626?style=flat-square&color=60A5FA" alt="APK Size" />
    <img src="https://img.shields.io/badge/Audio_Privacy-100%25_On--Device-0D1626?style=flat-square&color=38D9A9" alt="100% On-Device" />
    <img src="https://img.shields.io/badge/Battery-Ultra_Low_Power-0D1626?style=flat-square&color=F6B44A" alt="Ultra Low Power" />
    <img src="https://img.shields.io/badge/Updates-Automatic_OTA-0D1626?style=flat-square&color=A991FA" alt="Automatic OTA" />
    <img src="https://img.shields.io/badge/Source-Private-0D1626?style=flat-square&color=94A3B8" alt="Private Source" />
  </p>

  <p>
    <strong>Sleep with your screen completely off.</strong><br />
    Wake up to an exact overnight timeline of rain, snoring, coughing, breathing cues, sleep talking, and room noises — processed 100% locally on your Android phone.
  </p>

  <p>
    <a href="#-latest-release">Latest Release</a> ·
    <a href="#-features">Features</a> ·
    <a href="#-ultra-low-power-engine">Battery Optimization</a> ·
    <a href="#-automatic-in-app-updates">OTA Updates</a> ·
    <a href="#-installation-guide">Install Guide</a> ·
    <a href="./CHANGELOG.md">Changelog</a> ·
    <a href="./PRIVACY.md">Privacy</a>
  </p>
</div>

---

## 📦 Latest Release

> **Official distribution repository.** This public repository hosts **only compiled APK builds and release documentation**. NightEar's source code is kept private.

| Field | Value |
| :--- | :--- |
| **Version** | `v1.3.2` (`versionCode: 6`) |
| **Release Date** | December 30, 2026 |
| **Compatibility** | Android 8.0 Oreo through Android 15 (`minSdk 26`, `targetSdk 35`) |
| **Package Name** | `com.nightear.app` |
| **File Size** | `70,450 bytes` (~68.8 KB) |
| **Signing** | APK Signature Scheme v2 & v3 (persistent release key for seamless in-app upgrades) |
| **SHA-256** | `7219a58c6783c57e4866320c314b5fa48a0b7a22d0b1d094c82676c2e0829ad4` |
| **Direct Download** | [**NightEar.apk (v1.3.2)**](https://raw.githubusercontent.com/Bishal-077/NightEar-Releases/main/NightEar.apk) |
| **OTA Manifest** | [`version.json`](https://raw.githubusercontent.com/Bishal-077/NightEar-Releases/main/version.json) |

---

## ✨ Features

### 🌙 True Screen-Off Overnight Listening
NightEar runs a lightweight native Android **`microphone` Foreground Service** backed by a `PARTIAL_WAKE_LOCK`. Tap **Go to Sleep**, lock your phone, and turn the screen completely off — monitoring continues uninterrupted until you tap **I Woke Up** (either inside the app or directly from the notification shade).

### 🎧 8 On-Device Sound Categories
Every sound is classified locally in memory using a custom pure-Java **Radix-2 FFT** spectral analyzer — zero cloud calls, zero uploaded recordings, zero subscriptions.

| Category | What It Detects | What You See in the Morning |
| :--- | :--- | :--- |
| **Rain** | Sustained broadband mid-high rainfall energy | Exact start & stop timestamps and total duration |
| **Snoring** | Rhythmic low-frequency bursts (`100–340 Hz`) | Total snore count, minutes, episodes, and intensity |
| **Cough** | Sharp impulsive mid-band bursts (`350–3200 Hz`) | Total cough count, cluster grouping, and timestamps |
| **Wheeze / Breath** | Narrow-band tonal whistle / labored airflow cues (`500–2200 Hz`) | Timestamped episodes and intensity |
| **Moan / Fever Cue** | Sustained low-pitched non-rhythmic vocalizations (`120–650 Hz`) | Timestamped restless / discomfort vocal cues |
| **Talking / Loud Speech** | Modulated human voice and loud speaking spikes | Distinguishes quiet talking vs loud speech |
| **Thunder** | Deep sub-bass low-frequency rumbles (`40–100 Hz`) | Exact timestamps and peak intensity |
| **Loud Noise** | Sudden room spikes (doors, barking, alarms) | Transient event log with peak level |

> **Note:** Cough, wheeze/heavy breathing, and moan cues are acoustic sound patterns only and are **not a medical diagnosis**.

### 📊 Morning Report & Timeline
- **Plain-English morning summary** highlighting when rain started, how many times you snored, cough clusters, and quiet-rest percentage.
- **8-lane interactive Overnight Timeline** — tap any pill-shaped event bar to inspect exact start/stop time, duration, and intensity.
- **Filterable chronological Sound Log** and **saved night history** stored privately on-device.
- **One-tap Share** to export your morning summary via Android's share sheet.
- **Live Demo Mode** with instant test buttons (**Rain, Snore, Cough, Wheeze, Moan, Loud Talk**) so you can verify everything anytime without waiting overnight.

### 🎨 Smooth Bedside Experience
- Calm midnight interface (`#070B12`) with matching system bars for zero launch flash.
- **60 fps interpolated spectrum visualizer** and smooth sliding tab navigation.
- **OLED Dim Mode** fading cleanly into pure black with a faint clock when kept on a nightstand.
- Hardware-accelerated WebView scrolling with zero external CDN dependencies (works offline in Airplane Mode).

---

## ⚡ Ultra Low Power Engine

Designed specifically to run all night without draining your battery:

- **RMS Pre-Gating:** Performs a cheap amplitude check before running FFT. Whenever the room is quiet, the full FFT is **skipped completely** (~70–85% lower CPU usage overnight).
- **Adaptive Duty Cycling:** Automatically slows analysis down during prolonged quiet stretches and ramps back up immediately when sound arrives.
- **Zero Screen-Off UI Overhead:** Halts WebView JSON serialization and IPC broadcasts completely while the display is locked or backgrounded.
- **Low-Frequency Disk Flushes:** Persists state on meaningful events plus a 60-second heartbeat (instead of continuous writes).
- **User Toggle:** Switch between **Ultra Low Power** (default) and **Balanced** anytime under **Settings → Detection & Battery**.

---

## 🔄 Automatic In-App Updates

Starting with `v1.1.0`, NightEar checks this public release feed directly from **Settings → App Updates**:

```mermaid
flowchart LR
    A["NightEar on Phone"] -->|"Auto-check HTTPS"| B["version.json\n(NightEar-Releases)"]
    B -->|"versionCode > installed"| C["Green dot on\nSettings tab"]
    C -->|"Download & Install"| D["Streams NightEar.apk\nwith progress bar"]
    D -->|"Same signing key"| E["Seamless upgrade\n(history preserved)"]
```

- Uses **HTTPS-only** downloads and a hardened internal `ContentProvider`.
- Signed with the **same persistent keystore** so updates install right over your existing version without losing sleep history or settings.

---

## 📲 Installation Guide

1. **Download** [`NightEar.apk`](https://raw.githubusercontent.com/Bishal-077/NightEar-Releases/main/NightEar.apk) on your Android phone (Android 8.0 or newer).
2. Tap the downloaded APK and allow **Install unknown apps** for your browser or file manager if prompted.
3. Open **NightEar**, tap **Go to Sleep**, and grant **Microphone** and **Notifications**.
4. **Recommended bedside setup:**
   - Place the phone **1–2 feet** from your bed (plugged in to charge for full-night sessions).
   - On **Samsung, Xiaomi, OnePlus, Oppo, or Realme** devices, set NightEar's battery usage to **Unrestricted** so Android never kills background monitoring overnight.
   - To enable seamless future updates, allow **Install unknown apps** for NightEar once prompted when downloading an update.

---

## 🔐 Permissions Used

| Permission | Why It's Needed |
| :--- | :--- |
| `RECORD_AUDIO` | Captures microphone audio locally for real-time sound classification |
| `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_MICROPHONE` | Keeps monitoring alive when your screen is locked (Android 14/15 requirement) |
| `WAKE_LOCK` | Holds a partial CPU wake lock overnight while the display stays off |
| `POST_NOTIFICATIONS` | Displays the ongoing monitoring notification with a quick **I Woke Up** button |
| `INTERNET` | **Only** used to check/download OTA updates from this repo — never for audio |
| `REQUEST_INSTALL_PACKAGES` | Opens Android's installer after downloading a newer NightEar APK |

Read the full [Privacy Policy](./PRIVACY.md) and [Security Policy](./SECURITY.md).

---

## 🗓 Release History

| Version | Build | Date | Highlights |
| :--- | :---: | :--- | :--- |
| **`v1.3.2`** | `6` | Dec 30, 2026 | Visible trash/delete icon on every Night report (including Sample Night) and History row, plus clean empty state with Show Sample restore |
| **`v1.3.1`** | `5` | Dec 30, 2026 | Fixed in-app APK updater (UI-thread launch, ClipData URI grants, Android 11+ queries, fallback installer, Open in Browser button) |
| **`v1.3.0`** | `4` | Dec 30, 2026 | Night/Month/Year reports (400-night retention), Delete Night & Clear Month/Year/All controls, native A4 PDF export, one-tap Send to Google Keep |
| **`v1.2.0`** | `3` | Dec 30, 2026 | Cough, wheeze/breathing, moan/fever cues, loud speech detection, Ultra Low Power Mode, 8-lane timeline, raw OTA feed |
| **`v1.1.0`** | `2` | Dec 30, 2026 | Smooth midnight UI redesign, 60 fps visualizer, OLED fade, in-app OTA updater, private source split |
| **`v1.0.0`** | `1` | Dec 29, 2026 | Initial Android APK with screen-off foreground listening, FFT classifier, morning report, demo mode |

See full details in [`CHANGELOG.md`](./CHANGELOG.md).

---

<div align="center">
  <sub>Built by <a href="https://github.com/Bishal-077">Bishal Dey (@Bishal-077)</a> · NightEar is private-source software · All audio stays on your device.</sub>
</div>

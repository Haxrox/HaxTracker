# 🏸 🏓 HaxTracker

[![100% Vibecoded](https://img.shields.io/badge/100%25-Vibecoded-ff69b4?style=flat-square&logo=sparkles&logoColor=white)](https://github.com/Haxrox/HaxTracker)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.0%2B-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Android SDK](https://img.shields.io/badge/Min%20SDK-26%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](https://developer.android.com)
[![Wear OS](https://img.shields.io/badge/Wear%20OS-3.0%2B-4285F4?style=flat-square&logo=wearos&logoColor=white)](https://developer.android.com/wear)
[![Android CI](https://img.shields.io/github/actions/workflow/status/Haxrox/HaxTracker/ci.yml?style=flat-square&label=Android%20CI)](https://github.com/Haxrox/HaxTracker/actions/workflows/ci.yml)

![HaxTracker Logo](assets/HaxTracker.jpg)

> **HaxTracker** is a modular score-tracking application for **Badminton** and **Pickleball** built for Android Mobile and Wear OS smartwatches using Jetpack Compose.
>
> Built with AI pair programming across shared game logic, phone UI, and Wear OS surfaces.

![HaxTracker Feature Graphic](assets/HaxTracker-FeatureGraphic.png)

---

## 📸 Screenshots & Showcase

* **Mobile Match Screen:** ![Mobile Match Screen](assets/Screenshot1.jpg)
* **Mobile Court Visualizer:** ![Mobile Court Visualizer](assets/Screenshot2.jpg)
* **Wear OS Watch Interface:** ![Wear OS Watch Interface](assets/Watch-Screenshot1.png)

---

## 🚀 Key Features

### 🏸 Official Sports Engines & Rule-Sets
* **Badminton Scoring Engine (BWF Official):** Rally point scoring, dynamic serving court rotation (Right on even, Left on odd), win-by-two deuce extension, and hard cap sudden death at 30 points.
* **Pickleball Scoring Engine (USAPA Official):** Side-out scoring with three-part callouts (`0-0-2` / `Score-Receiver-Server`), first-server exception for doubles, and side-out transitions.
* **Singles & Doubles Formats:** Switching between 1v1 Singles and 2v2 Doubles with automatic player rotation, server handoff, and diagonal receiving assignments.
* **Best-of-N Games Progression:** Support for Best of 1, 3, or 5 games with automatic set victory detection, set score archives, and court side swap triggers.

### ⌚ Smartwatch & Wear OS Ecosystem
* **Standalone & Companion Modes:** Runs standalone on Wear OS or synchronized in real time with a paired Android phone.
* **On-Wrist 2D Mini Court:** Renders court geometry, active player positions, serving quadrants, and net lines on round watch displays.
* **Dual-Channel Live Sync:** Two-way state syncing powered by Google Play Services `DataClient` (persistent state) and `MessageClient` (low-latency direct messages).
* **Wear OS Tiles & Complications:**
  * **Tile Provider (`MainTileService`):** Glanceable tile for score previews and launching a match.
  * **Watch Face Complication (`MainComplicationService`):** Short-text complication displaying live scores on the watch face.
* **Always-On Screen Keep-Awake:** Uses `FLAG_KEEP_SCREEN_ON` to prevent display timeouts during rallies.

### 🎮 Effortless Controls & Rapid Mid-Game Input
* **Split-Screen Giant Tap Zones:** High-contrast touch targets with ripple feedback for quick score entry on court.
* **Directional Swipe Gestures (Mobile & Wear OS):**
  * **Swipe Up:** Award +1 point to Team A
  * **Swipe Down:** Award +1 point to Team B
  * **Swipe Right:** Undo last action
  * **Swipe Left:** Redo undone action
* **Physical Hardware Volume Control:** Log points mid-rally using device volume buttons (Volume Up = Serving Point, Volume Down = Receiving Point / Side-out).
* **Undo / Redo History:** Immutable state snapshots allowing instant correction of scoring mistakes.

### 🔊 Audio, Sensory & Spectator Experience
* **Text-to-Speech (TTS) Voice Announcements:** Vocal callouts of scorelines, server assignments, game points, match points, and final victories on both Phone and Watch.
* **Multi-Tiered Haptic Feedback:** Distinct vibration patterns for standard points, deuces, game points, and match victories.
* **High-Visibility Spectator Mode:** Full-screen dialog with large typography for referees, coaches, and spectators courtside.
* **Rally & Match Timer Tracking:** Tracks rally timestamps and match durations.

---

## 🏗️ Architecture & Multi-Module Stack

HaxTracker separates core game logic from phone and wearable UI layers with unidirectional data flow:

```text
HaxTracker/
├── core-game/       # Pure Kotlin state machine engine, rule-sets, models & serializers
├── mobile/          # Android Phone UI (Jetpack Compose, ViewModel, Material 3, TTS)
└── wear/            # Wear OS UI (Compose for Wear OS, Mini Court, Tiles, Complications)
```


### Tech Stack

* **Language:** Kotlin
* **UI Toolkit:** Jetpack Compose (Phone) and Compose for Wear OS (Smartwatches)
* **Design System:** Material Design 3 (`androidx.compose.material3` and Wear Material 3)
* **State Management:** Kotlin `StateFlow`, Coroutines, and Android `ViewModel`
* **Synchronization:** Google Play Services Wearable Data Layer (`DataClient` and `MessageClient`)
* **Audio & Sensory:** Android `TextToSpeech`, `Vibrator`, and `VibratorManager` APIs
* **Build System:** Gradle Kotlin DSL (`.gradle.kts`) and Version Catalogs (`gradle/libs.versions.toml`)
* **Testing:** JUnit 4 and Android test suites covering sports engines, court math, sync logic, and Play/Wear compliance checks

---

## 🛠️ GitHub Actions CI/CD Pipeline

Automated workflows in [`.github/workflows/ci.yml`](https://www.google.com/search?q=.github/workflows/ci.yml) and [`.github/workflows/release.yml`](https://www.google.com/search?q=.github/workflows/release.yml) test, build, and package the project:

* **Unit & Compliance Tests:** Runs automated tests across `:core-game`, `:mobile`, and `:wear` covering BWF badminton and USAPA pickleball rules, court position calculations, JSON serialization, phone/wear sync and undo/redo behavior, and Google Play / Wear OS compliance tests.
* **Android Lint Analysis:** Runs `./gradlew lintDebug` to check code quality, manifest integrity, and resources.
* **Multi-Artifact Build:** Compiles debug APKs for both Mobile (`mobile-debug.apk`) and Wear OS (`wear-debug.apk`).
* **Mobile Emulator Matrix:** Boots Android Virtual Devices (API 26, 30, 34) on `google_apis` `x86_64`, installs the mobile APK, launches `MainActivity`, verifies stability, and archives launch screenshots.
* **Wear OS Emulator Matrix:** Boots Wear OS AVDs (API 30, 34) using `android-wear` `x86_64` system images with the `wearos_small_round` profile, installs the wear APK, launches Wear OS `MainActivity`, verifies stability, and captures round watch screenshots.

### Publishing a Release

Releases are started manually from `main` via the **Android Release** workflow by selecting `patch`, `minor`, or `major` in **Version increment to apply** (for example, `1.2.3` becomes `1.2.4`, `1.3.0`, or `2.0.0`).

1. The workflow runs the full CI gate on the current `main` commit and opens a version-bump pull request.
2. Once the PR is reviewed and merged, the workflow builds signed mobile and Wear OS AAB/APK artifacts, tags the merged commit, and creates a GitHub release with generated notes linking merged pull requests.

Key release details:

* Version codes increment on every release regardless of whether `patch`, `minor`, or `major` is chosen.
* Mobile and Wear OS maintain separate monotonically increasing version codes while sharing the same version name, producing form-factor AABs for Google Play.
* The release PR updates the version name and fallback version codes in both Gradle module files without pushing directly to `main`.
* Configure these repository secrets before publishing: `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, and `ANDROID_KEY_PASSWORD`.

---

## 💻 Getting Started & Development

### Prerequisites

* Android Studio Ladybug (2024.2+) or newer
* JDK 17+
* Android SDK 36 (`compileSdk = 36`)

### Clone & Build

```bash
# Clone the repository
git clone [https://github.com/Haxrox/HaxTracker.git](https://github.com/Haxrox/HaxTracker.git)
cd HaxTracker

# Build all modules
./gradlew build

# Run unit tests across core-game, mobile, and wear
./gradlew test

# Run Android lint checks
./gradlew lintDebug

# Assemble Debug APKs for Phone and Smartwatch
./gradlew assembleDebug

```

---

## 📄 License

This project is open source and available under the [MIT License](https://www.google.com/search?q=LICENSE).
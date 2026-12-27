# SpoX

![Version](https://img.shields.io/badge/version-v4.2-2DD4BF?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Android%207.0%E2%80%9315%2B-10B981?style=flat-square)
![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?style=flat-square)
![E2EE](https://img.shields.io/badge/E2EE-ECDH%20P--256%20%2B%20AES--256--GCM-0D9488?style=flat-square)

**SpoX** is an end-to-end encrypted Android messenger built with **Kotlin** and **Jetpack Compose**, featuring a **Liquid Glass / True AMOLED** interface, sandboxed **Lua plugins**, 1-on-1 & group **voice/video calls**, **SpoX Calendar**, and adaptive performance for older devices.

---

## Download

Download the latest signed APK (`SpoX_v4.apk`) from the [**GitHub Releases**](../../releases/latest) page.

- **Current Version:** `v4.2` (`versionCode 10`)
- **Package ID:** `com.aistudio.cipherchat.xkqmvp`
- **Compatibility:** Android 7.0 – 15+ (`minSdk 24`, `targetSdk 36`)
- **ABIs:** `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`

Updates install cleanly over previous `v4.x` builds without package conflicts or data loss. See [CHANGELOG.md](CHANGELOG.md) for full release notes from `v4.0` to `v4.2`.

---

## Key Features

### Security & End-to-End Encryption (E2EE)
- **ECDH P-256 + HKDF-SHA256 + AES-256-GCM** encryption for direct messages, groups, voice notes, files, reactions, and pinned messages.
- **Hardware-backed Android Keystore migration:** Local private identity keys are silently wrapped in Android Keystore (`AES-256-GCM`) with full backward compatibility for legacy keys and older messages.
- **App Lock:** PIN code and biometric authentication (`BiometricPrompt`) with automatic lock on backgrounding.
- **Authentication:** Google Sign-In via Jetpack `Credential Manager` with multi-account switching.
- **Bilateral user blocking:** Enforced on both client and Firestore Security Rules (masks avatars/presence and blocks messages, calls, live activity, and notifications).

### Messaging, Media & Calls
- **Direct chats, group chats, and Saved Messages** (private encrypted notes).
- **Paginated history:** Loads the latest 50 messages with on-demand older history loading and a bounded LRU decryption cache (300 entries).
- **Telegram-style floating context menu** (long-press / right-click): quick reactions capsule, full emoji picker, E2EE reactions, pin, reply, forward, edit (*"edited"* marker), and multi-select bulk actions.
- **Liquid Glass Pill Composer:** Contextual input capsule with spacebar neon pulse, inline voice-recording morph state (waveform, timer, preview, cancel, send), and attachment draft strip.
- **Built-in media players** powered by **Media3 ExoPlayer** (audio mini-bar, hub tab, and video player).
- **Liquid Glass Calls (1-on-1 & Group):** True AMOLED call UI, dynamic neon visualizer, adaptive participant grid, incoming call banner, draggable edge-snapping PiP window, and foreground microphone service.
- **SpoX Calendar:** Clean empty-by-default calendar, day drawer, inline event picker in chats, and `.ics` import/export.
- **Live presence statuses:** *Online*, *Last seen*, *Typing…*, *Recording voice…*, *Sending file…*, and *Last seen a long time ago* (when blocked).
- **Push notifications:** Parallel FCM enrichment, notification grouping, 3 s burst coalescing, and exponential-backoff `WorkManager` sync.

### Sandboxed Lua Plugins (`SpoX Lua`)
- Pure-Kotlin AST interpreter compliant with Google Play Dynamic Code Loading rules (no external `.dex`/`.jar`/`.so` loading).
- Supports hooks for commands, message rendering, Liquid Glass styling, calendar, calls, and context menu actions.
- Hardened limits: `50 ms` command timeout, `25 ms` render timeout, `65,536` char string cap, and `2,048` table entry cap. Heavy calls are skipped gracefully and logged without blocking chat UI.
- Off-main-thread `on_render_message` execution with bounded LRU caching.

### Adaptive Performance (`DevicePerformanceProfile`)
Automatically classifies hardware into `LOW`, `BALANCED`, and `HIGH` tiers:
- Lightweight Liquid Glass rendering and throttled decorative animations on `LOW` / `BALANCED` devices.
- Adaptive `BitmapMemoryCache` LRU limits, `RGB_565` preference, resolution-capped wallpapers (`960` / `1280` / `1440 px`), and compact `192×192` avatars.
- Fast cold start with deferred `LiquidGlassBackdrop` rendering after Frame 1 and manual RAM cache clearing in Settings.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Language & UI** | Kotlin, Jetpack Compose, Material Design 3, Navigation Compose |
| **Architecture** | MVVM (`ViewModel`, `StateFlow`), Repository Layer, Kotlin Coroutines & Flow |
| **Backend & Sync** | Firebase Auth, Cloud Firestore (Zero-Trust Rules + Composite Indexes), FCM |
| **Security & Auth** | Android Keystore, Credential Manager (Google Sign-In), AndroidX Biometric, ECDH P-256 + AES-256-GCM |
| **Storage & Media** | Jetpack DataStore (Preferences), Media3 ExoPlayer, Coil |
| **Background Work** | WorkManager (exponential backoff), Foreground Service (`microphone`) |
| **Testing** | JUnit 4, Robolectric, Firestore Rules tests (`node --test`) |

---

## Project Structure

```text
app/src/main/java/com/example/
├── MainActivity.kt          # Root navigation, lifecycle, PiP, cold-start optimization
├── SpoXApplication.kt       # App init and memory pressure handling
├── crypto/                  # ECDH/AES-256-GCM E2EE engine & Keystore wrapper
├── data/
│   ├── model/               # Chat, profile, role, call, and appearance models
│   └── repository/          # Firestore, call, multi-account session & DataStore repositories
├── media/                   # Media3 players, voice recorder, call service, avatar/file helper
├── notifications/           # FCM service, grouped notifications & WorkManager sync
├── plugins/                 # Sandboxed pure-Kotlin Lua engine & plugin store
├── security/                # PIN lock & BiometricPrompt manager
├── updates/                 # APK upgrade compatibility validator
├── util/                    # DevicePerformanceProfile & formatters
└── ui/                      # Auth, chat list, chat room, calls, calendar, settings & Liquid Glass theme
```

---

## Requirements & Build

- **minSdk:** `24` (Android 7.0)
- **compileSdk / targetSdk:** `36`
- **Java:** `11`

### Setup
1. Connect your Firebase project and configure `app/google-services.json` and `firestore_database_id` in `app/src/main/res/values/firebase_applet_config.xml`.
2. Copy `.env.example` to `.env` if configuring optional keys.
3. Deploy Firestore rules (`firestore.rules`) and composite indexes (`firestore.indexes.json`) to your Firebase project.
   *(Note: Until composite indexes are deployed, paginated chat and audio frame queries automatically fall back to legacy queries.)*

### Build & Test Commands

```bash
# Build Debug APK
./gradlew :app:assembleDebug

# Run targeted JVM unit tests
./gradlew :app:testDebugUnitTest \
  --tests "com.example.LuaSandboxAndOptimizationTest" \
  --tests "com.example.UpdateCompatibilityValidatorTest" \
  --tests "com.example.DevicePerformanceProfileTest" \
  --tests "com.example.MessageContextMenuTest" \
  --tests "com.example.SpoXCallLogicTest"

# Test Firestore Security Rules (requires Firestore emulator)
node --test firestore.test.js
```

> **Note:** Never commit `*.jks`, `*.keystore`, or `.env` to a public repository. Attach signed APKs directly to **GitHub Releases**.

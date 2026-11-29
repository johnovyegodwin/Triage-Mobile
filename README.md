# Aegis Triage (Native Android)

**Aegis Triage** is an offline-first emergency field-care and mass-casualty incident-command Android application built in Kotlin and Jetpack Compose for **Operation Faultline (M6.9 Earthquake · Sector 4)**.

> **Clinical Verification Notice:** Aegis Triage is a drill and decision-support application for trained responders. Always confirm actual weight, allergies, contraindications, and certified local medical protocols before treatment or medication administration.

---

## Architecture & Operating Modes

1. **Offline Field Mode (Air-Gapped)**
   - Runs 100% deterministically on-device with zero network calls: START/JumpSTART-style triage, allergy/medication contraindications, APLS/Broselow-style pediatric dosing, casualty tracking, transport disposition updates, regional hospital allocation, priority transport queue, and 5-section local protocol SITREP.
   - Persists all field records to an account-scoped **Room (SQLite)** database (`patient_cache`) with a revision-aware offline outbox (`scope`, `patient_id`, `payload_json`, `revision`, `pending`, `updated_at`).
   - Bundles the 12 Operation Faultline drill casualties (`A-01` through `D-01`) separately from user edits so cold launch offline works immediately.
2. **Online Uplink Mode**
   - Authenticates responders exclusively with **Google Sign-In via Jetpack Credential Manager** (`GetSignInWithGoogleOption`). No anonymous account creation is used.
   - Synchronizes owner-scoped private casualty records to **Cloud Firestore** (`patient_records/{ownerId}_{patientId}`) when signed in, Online Uplink is active, and Android `ConnectivityManager` reports usable internet.
   - Guest records stay local and **never transfer automatically** on sign-in; responders must tap **Save N local records to my account** to migrate them.
   - Escalates bedside assessment and regional SITREP synthesis to **Cloud Gemini (`gemini-3.8-flash`)** via **Firebase AI Logic (`Firebase.ai`)** secured by **Firebase App Check** (no Gemini API key packaged in the APK). Any cloud or on-device unavailability falls back transparently to the **Local Protocol Engine**.

---

## Modules

- **00 · Command (`Incident Operations`)** — Overview, workflow pipeline, field status telemetry, and module launchpad.
- **01 · Capture (`Patient Intake`)** — Rapid point-of-injury registration with live START preview, voice dictation (`SpeechRecognizer` with runtime `RECORD_AUDIO` permission handling), and local-first transactional save.
- **02 · Assess (`Bedside AI Triage`)** — Shared patient selector (default `A-02`), 3-column vitals tiles, START rationale, deterministic critical/warning contraindication alerts, 4-way transport selector, and bedside AI with honest inference telemetry.
- **03 · Track (`Live Incident Board`)** — Multi-axis filtering by Triage, Transport, and Vitals stability (`sbp >= 90 && spo2 >= 94 && gcs >= 14 && hr <= 120 && rr > 0`), `shown/total` count, and tap-to-inspect navigation.
- **04 · Calculate (`Pediatric Dosage Calculator`)** — On-device weight estimation and 7 capped emergency medication dose cards with explicit on-device privacy notice.
- **05 · Coordinate (`Regional Command`)** — Offline uplink-unavailable guard, triage/team aggregates, 4-hospital capacity-bounded allocation, ordered AIR/GROUND transport queue, and Cloud/Local SITREP generation.

---

## Setup & Verification Commands

### Prerequisites
- Android Studio / Gradle (Kotlin DSL, `compileSdk = 36`, `minSdk = 24`)
- Provisioned `app/google-services.json` and `app/src/main/res/values/firebase_applet_config.xml` (already provisioned via AI Studio Firebase integration for project `gen-lang-client-0129154196`, package `com.aistudio.aegistriage.kxmzqv`).

### Build & Local Automated Tests
```bash
# Compile debug APK
gradle :app:assembleDebug

# Run all JUnit + Robolectric JVM tests (clinical engines, Room outbox, guest isolation, Compose navigation)
gradle :app:testDebugUnitTest

# Run Firestore security rules unit tests against local emulator (port 8085)
FIRESTORE_EMULATOR_HOST="127.0.0.1:8085" node --test firestore.test.js
```

### Physical Device Notes
- **Google Sign-In & Cloud Sync:** Requires Google Play Services with the signed debug/release SHA-1 registered in Firebase (`google-services.json`).
- **Cloud Gemini (Firebase AI Logic):** Protected by App Check (`DebugAppCheckProviderFactory` in debug builds via `FIREBASE_APPCHECK_DEBUG_TOKEN` intent extra, `RecaptchaAppCheckProviderFactory` in release builds using `R.string.recaptcha_site_key`).
- **On-Device Gemini Nano:** Devices without Android AICore / Gemini Nano support honestly report unavailability and execute the deterministic **Local Protocol Engine**.

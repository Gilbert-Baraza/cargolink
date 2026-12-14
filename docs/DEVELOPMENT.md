# CargoLink Development & Setup Guide

## 1. Prerequisites
- Android Studio Ladybug (2024.2.1) or newer.
- JDK 17 / Kotlin 2.1.0.
- Android SDK 35 (minSdk 26+).
- A Firebase project configured at [Firebase Console](https://console.firebase.google.com/).

---

## 2. Firebase Project Configuration
1. Create a Firebase project at [Firebase Console](https://console.firebase.google.com/).
2. Enable **Email/Password** under Authentication providers.
3. Enable **Cloud Firestore Database** in your preferred region.
4. Register an Android app with package name `com.example.cargolink`.
5. Download `google-services.json` and place it in `app/google-services.json`.

---

## 3. Building and Running the Android App
1. Open the project root folder in Android Studio.
2. Ensure `app/google-services.json` is present.
3. Sync project with Gradle files.
4. Run automated unit tests:
   ```bash
   ./gradlew :app:testDebugUnitTest
   ```
5. Build the debug APK:
   ```bash
   ./gradlew :app:assembleDebug
   ```
6. Deploy and run the app on an Android emulator or connected device (API 26+).

---

## 4. Deploying Firestore Security Rules
To deploy the local Firestore security rules to your live Firebase project:
1. Install Firebase CLI (`npm install -g firebase-tools`).
2. Log in to Firebase: `firebase login`.
3. Deploy security rules:
   ```bash
   firebase deploy --only firestore:rules
   ```

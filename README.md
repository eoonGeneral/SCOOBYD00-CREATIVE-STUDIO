# SCOOBYD00 Creative Studio

A mobile-friendly website design starter library and HTML editor, packaged as an Android app with Capacitor.

## Included in this prototype

- Responsive dark-and-gold studio interface
- Six structurally different starter concepts: restaurant, education, marketplace, dashboard, creative agency and real estate
- Search and category filters
- Save designs locally on the device
- Edit HTML and preview changes
- Copy source and export standalone HTML files
- GitHub Actions workflow to build a debug Android APK

## Build the Android APK

1. Open the repository's **Actions** tab.
2. Select **Build Android APK**.
3. Tap **Run workflow**, choose the `main` branch and confirm.
4. Wait for the workflow to finish successfully.
5. Open the completed run and download the artifact named **SCOOBYD00-Creative-Studio-APK**.

A build is also triggered by relevant pushes to `main`.

## Run locally

Requires Node.js 22 and Android Studio / Android SDK.

```bash
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```

The APK is generated at `android/app/build/outputs/apk/debug/app-debug.apk`.

## Prototype scope

This is the first working foundation, not the final million-template vision. It does not yet include account login, cloud sync, AI generation, hosted template updates or a million individually authored designs. Saved designs currently use device-local storage. Future releases can add these capabilities in stages while keeping the project on free-tier services where practical.

# MILO TV Android app

Initial Android APK wrapper for the MILO TV Arabic streaming UI. It uses a local HTML interface packaged in WebView and calls the provided Google Apps Script API from a native bridge to avoid browser cross-origin limitations.

## Build APK on GitHub
1. Create a new GitHub repository (e.g. `MILO-TV`).
2. Upload/push the contents of this project to the repository root.
3. Open **Actions** tab and run **Build MILO TV APK** (or wait for the main branch push workflow).
4. Open the successful workflow run and download the `MILO-TV-APK` artifact. It contains `app-debug.apk`.

## Build locally
Install Android SDK and Gradle 8.9+; run:
`gradle assembleDebug`
APK path: `app/build/outputs/apk/debug/app-debug.apk`.

API endpoint is set in `app/src/main/assets/index.html`.

This project is an early starter. Verify API response and video URLs with authorized content before release.

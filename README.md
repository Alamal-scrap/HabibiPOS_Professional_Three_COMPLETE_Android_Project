# Habibi POS Professional Three — V8 Android Test

A complete **Android Studio / GitHub Actions source project** built from the supplied `Habibi_POS_V8_Windows_Test(1).html`.

## Upload to a fresh GitHub repository
1. Create a new EMPTY repository, for example `HabibiPOS-Professional3` (no README / .gitignore generated on GitHub).
2. Extract this ZIP. Upload **all extracted files and folders**, including the hidden `.github` folder, to the repository root using GitHub web `Add file → Upload files`.
3. Commit directly to `main`, then open `Actions → Build Habibi POS Android APK`.
4. When build is green, open the run → `Artifacts` → `HabibiPOS-V8-Test-APK` → extract ZIP → install `app-debug.apk` on your tablet.

## What is included
- The **supplied V8 HTML** with Dubai Croissant topping selects enlarged for touch.
- Android WebView application using secure `https://appassets.androidplatform.net/assets/index.html` origin, so IndexedDB can persist.
- Android photo / JSON import chooser. Android backup exporter writes JSON files to `Downloads` via MediaStore.
- GitHub Actions workflow at exact path `.github/workflows/android-apk.yml`, Gradle config, Android manifest and Java source.
- No external product photos included. Upload menu photos in Manage Items on tablet.

## Critical test-only limitations
- **PayNow is simulated** in this source HTML. There is no real payment verification, and it MUST NOT be used as a proof of payment. Confirm actual transfers independently in bank app.
- Default logins `admin/1234` and `cashier/1234` are **NOT SECURE**. This is not a production-ready POS.
- Purchases, expenses, reports, users management and offline persistence are not independently end-to-end tested.
- Do not uninstall older Habibi POS or erase data. Export and independently inspect your backup before using this test app for live sales.
- APK build is designed for GitHub Actions but was **not compiled in the authoring environment**; inspect build logs before installing.

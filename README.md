# Breaking the Self AI — Android wrapper

This project packages the existing live Breaking the Self AI website inside an Android app using Capacitor. It does not copy or modify the website/backend; the app loads the live HTTPS site.

## Build an APK with GitHub Actions

1. Open the repository's **Actions** tab.
2. Select **Build Android APK** and choose **Run workflow** (the first push also starts a build).
3. When the workflow finishes successfully, open the run, scroll to **Artifacts**, and download `breaking-the-self-ai-debug-apk`.
4. Extract the ZIP and install `app-debug.apk` on your Android phone. You may need to allow installation from that browser/file manager.

## App details

- Display name: Breaking the Self AI
- Android application ID: `com.itzkeyde.breakingtheselfai`
- Website loaded: https://breaking-the-self-ai-5qb4jf.v2.appdeploy.ai/
- Build output: debug APK (not Play Store signed)

## Important

- This is a connected WebView wrapper, so an internet connection is required to use the AI and load the site.
- The existing website stays separate and unchanged.
- A debug APK is suitable for direct testing/sharing, not Play Store publishing. A Play Store release needs a signed Android App Bundle (AAB), release signing credentials, and Play Console setup.
- Do not commit signing passwords or private keystores to the repository.

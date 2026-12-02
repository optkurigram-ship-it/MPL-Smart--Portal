# MPL Smart Portal Android App

This Android Studio project wraps your Google Apps Script portal in a WebView and includes a movable floating-window mode.

## Build on GitHub (no Android Studio needed)
1. Create a new **public or private** GitHub repository.
2. Upload all files and folders from this project to the repository root.
3. Open **Actions** and enable workflows if GitHub asks.
4. Run **Build MPL Smart Portal APK** using **Run workflow**, or push a commit to `main`.
5. Open the completed workflow run, download the `MPL-Smart-Portal-APK` artifact, unzip it, and install `app-debug.apk` on Android.

## Floating window
Open the app, tap **Floating**. On first use Android opens the special-app-access screen. Enable **Display over other apps**, return to the app, and tap Floating again. Drag the floating window by its title bar; use × to close and ↻ to refresh.

## Important Google sign-in note
Google may block account sign-in inside embedded WebViews for some accounts/policies. This project enables cookies and DOM storage, but cannot override Google's restrictions. If sign-in is blocked, the portal needs an OAuth-compatible external-browser flow or a supported deployment/access configuration. Test with your organization's account before wider deployment.

## Security and permissions
- The app loads only the supplied HTTPS Apps Script URL.
- Location permission prompts and web geolocation are supported by WebView; grant only if your portal needs it.
- Floating mode requires Android's **Display over other apps** permission.
- Do not share APKs with users who should not have access to the underlying Google Apps Script.

## Project notes
This is a starter project. The floating window creates a second WebView instance, so the portal may request sign-in again depending on Google session behavior. A release APK should be signed with your own private signing key before distribution.

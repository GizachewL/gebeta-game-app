# Gebeta mobile builds

The Android and iOS apps package the web game from `public/` and use the
existing Render backend at `https://gebeta-0vpa.onrender.com`. They need an
internet connection for accounts, multiplayer, and MongoDB-backed data.

## Build Android

In GitHub, open **Actions → Build mobile apps → Run workflow**. Download the
`gebeta-android-apk` artifact and install `app-debug.apk` on an Android device.
Android may ask the user to allow installation from the browser or file manager.

## Build iOS

An Ad Hoc IPA requires an Apple Distribution certificate, an Ad Hoc provisioning
profile for `com.gizachewl.gebetagame`, and the target devices' UDIDs included in
that profile. Add these repository Actions secrets (never commit or paste their
values into source files):

- `IOS_CERTIFICATE_P12_BASE64`: base64-encoded `.p12` distribution certificate
- `IOS_CERTIFICATE_PASSWORD`: password for that certificate
- `IOS_PROVISIONING_PROFILE_BASE64`: base64-encoded Ad Hoc `.mobileprovision`
- `IOS_TEAM_ID`: Apple Developer Team ID

Then run the workflow with **Build a signed Ad Hoc iOS IPA** enabled and
download the `gebeta-ios-ipa` artifact. The IPA can only be installed on devices
listed in its provisioning profile.

## Local project commands

- `npm run mobile:sync` updates both native projects from `public/`.
- `npm run mobile:open:android` opens the Android project in Android Studio.
- `npm run mobile:open:ios` opens the iOS project in Xcode (macOS only).

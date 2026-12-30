# Basket Tracker Android project

Android Studio starter project for an Android HHD companion app.

## Build an APK
1. Install Android Studio and Android SDK Platform 35 / Build Tools.
2. Open this folder in Android Studio and allow Gradle sync.
3. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
4. The debug APK is normally created at `app/build/outputs/apk/debug/app-debug.apk`.

## First run
1. Open Basket Tracker and grant "Display over other apps".
2. In Android Accessibility settings, enable "Basket Tracker – Odin detection".
3. Open Odin in Chrome and test with an approved test picking session.

## Important limitations
- Detection reads only text exposed by Chrome's Android accessibility tree.
- It associates an Order ID with a basket only when both appear in the same accessible node text/description. It does not guess.
- Prefix extraction supports 2–4 alphanumeric characters before the first underscore.
- Basket-number matching currently expects a pattern like `N093`; confirm the actual format on the HHD.
- New assignment reset is currently a manual action: "Save assignment and start new". Automatic assignment-change detection needs a reliable Odin page signal.
- No OCR, screenshots, network transmission, or password reading is implemented.
- Validate on the actual HHD before warehouse deployment.

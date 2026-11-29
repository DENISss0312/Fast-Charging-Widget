# Fast Charge Widget (Samsung / Shizuku)

A minimal Android Studio project for a tappable home-screen widget that reads and toggles Samsung's
`adaptive_fast_charging` setting through Shizuku.

## Important limitations
- This is **source code**, not a prebuilt APK.
- It is an experimental project, not tested on your specific S23+ / One UI 9 firmware.
- It relies on the setting you tested manually: `settings get/put system adaptive_fast_charging`.
- Shizuku must be running, and this app must be granted Shizuku permission.
- Android launcher widgets are not guaranteed to refresh instantly after changes made outside this widget.
  The widget refreshes when tapped and on Android's periodic widget update schedule.
- The widget layout is intentionally simple in this starter project. You can refine it in Android Studio.

## Build
1. Install Android Studio (current stable) and Android SDK 35.
2. Open this folder as a project.
3. Let Gradle sync.
4. Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Install the debug APK on the S23+.
6. Start Shizuku, open Fast Charge, grant Shizuku permission.
7. Add the **Fast Charging** widget from the launcher's widget picker.

## Safety
The app only reads or writes `Settings.System.adaptive_fast_charging`. It does not change thermal limits,
battery protection, charging current, or any other power-management setting.

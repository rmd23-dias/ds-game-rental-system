# Android build — DS GAME TOURNAMENT

This is a small Android WebView shell around the offline app in `../web/index.html`.

## Build with Android Studio
1. Install Android Studio and JDK 17.
2. Open this `android/` directory as a project.
3. Allow Gradle sync to finish.
4. Choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Install the debug APK on an Android phone and test it.

## Build through GitHub Actions
1. Open the repository's **Actions** tab.
2. Select **Build DS GAME TOURNAMENT APK**.
3. Select **Run workflow**.
4. When the run succeeds, download the `DS-GAME-TOURNAMENT-debug-apk` artifact.

The workflow compiles a debug APK. It is not a Play Store release build and is not signed with a production release key.

## Offline behavior
- No Internet permission is declared in the app manifest.
- The HTML app is packaged into the APK as a local asset.
- Local tournament records use WebView local storage.
- Android app data clearing or uninstalling can remove tournament records. Export JSON backups regularly.

## Device test checklist
- First launch opens in Panitia mode.
- Switching to Admin requires the Admin PIN.
- Admin can create a tournament and generate the bracket.
- Panitia can add participants before bracket creation and input scores.
- BYE advancement and Best of 3 / Best of 5 progression work.
- Close/reopen the app and confirm data remains.
- Export and restore a JSON backup.
- Mirror the display to a TV and check readability.

The project source has not yet been confirmed by a successful GitHub Actions build or a physical-device test. Do not treat the APK as production-ready until the checklist has been completed. The workflow uses the Android SDK platform-tools package; it does not install the deprecated SDK tools package.

# Android build

1. Install Android Studio and JDK 17.
2. Open this `android/` folder in Android Studio.
3. Allow Gradle sync, then build the debug APK from **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. Test on a physical Android device.

The app packages the offline web MVP from the sibling `web/` folder as Android assets. The app has not yet been compiled or device-tested in this repository. Before release, test persistence, backup/restore, role PIN flow, tournament progression, and TV mirroring.

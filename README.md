# MoneyFix: setup
1. Download Android Studio from https://developer.android.com/studio and install with the Standard setup (includes SDK, Platform-Tools, emulator).
2. SDK Manager: tick "Android 15 (API 35)" and Apply.
3. Unzip this folder, then File > Open > MoneyFix. Wait for Gradle sync (needs internet). If asked to upgrade the Android Gradle Plugin, choose not now. If you get a Gradle JDK error, set Settings > Build Tools > Gradle > Gradle JDK to 21.
4. Phone: Settings > About phone > tap Build number 7 times, enable USB debugging, connect by cable, press Run.
5. APK: Build > Build APK(s) (or Build App Bundle(s) / APK(s)). Output: app/build/outputs/apk/debug/app-debug.apk
6. Tests: right-click app/src/test > Run tests.

## Files (app/src/main/java/com/moneyfix)
- Money.kt: money rules, in whole paise
- Data.kt: database tables and queries
- MainActivity.kt: the six screens
- Parts.kt: reusable UI pieces and the add/edit form

## Test by hand
Add income 18000, deposit 5000 in Safe: total stays 18000, available shows 13000. Withdraw 6000: refused.

## Not built yet
App lock, encrypted backup/restore, CSV export, monthly reminder, delete-all button, filter controls, trend charts, custom categories and accounts, database and backup tests.

# Bhairava 108
Native Android Java app. Offline content, no internet permission. Default daily notification 06:00 local time; day one begins on first launch. Exact alarms are optional; without permission Android may delay notifications. Open once after installation; force-stopping the app prevents alarms until reopened. On Samsung, consider Settings > Battery > Background usage limits > Never auto sleeping apps if reminders are delayed.

## Build
Create a private GitHub repository. Upload the contents of this folder including the hidden `.github/workflows/build.yml` file (not the enclosing folder). In Actions select Build APK, Run workflow if necessary. Download the Bhairava108 artifact, unzip, and open app-debug.apk on Android. Allow install unknown apps for the file manager and grant notifications. Alternatively open this project in Android Studio and build a debug APK. Debug signing keys may change between cloud builds; uninstalling to replace a differently signed APK resets preferences.

## Sources
Traditional names in the order published at https://www.drikpanchang.com/deities-namavali/gods/lord-bhairava/108-batuka-bhairava-names.html?lang=en . Other recensions differ, including https://sanskritdocuments.org/doc_shiva/batuka108.html . IAST, English glosses and devotional reflections are editorial interpretations, not copied commentary or verified by a Sanskrit scholar. Ambiguous names are marked where recognized. The supplied image is unchanged. No APK compilation or device testing has been performed in this environment.

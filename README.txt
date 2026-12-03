HABIT TRACKER APK - how to get the APK file

The tracker is already inside this project (app/src/main/assets/index.html).
The app works offline. Progress is saved on the device only (not to your Claude account).

EASIEST: build it free online with GitHub (no programs to install)
1. Make a free account at github.com and create a new repository (private is fine).
2. Upload everything in this folder to it (drag and drop the files and folders on the repository page; keep the .github folder).
3. Open the Actions tab, pick "Build APK", press "Run workflow".
4. After a few minutes open the finished run and download "HabitTracker-apk". Unzip it to get app-debug.apk.
5. Copy app-debug.apk to your phone or tablet, open it, and allow "install unknown apps" when asked.

OR: build it on your computer
1. Install Android Studio (free).
2. Open this folder as a project and wait for it to finish syncing.
3. Menu: Build > Build Bundle(s) / APK(s) > Build APK(s).
4. The file appears in app/build/outputs/apk/debug/app-debug.apk.

To update the tracker later, replace app/src/main/assets/index.html with a new copy and build again.

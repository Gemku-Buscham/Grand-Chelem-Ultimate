# Local editing guide — Grand Chelem Ultimate

## What can be edited

The entire project is supplied as ordinary local files, not only as an installed APK:

- `index.html` — browser game interface and game logic
- `android/app/src/main/assets/index.html` — Android-bundled copy (keep synchronized with root `index.html`)
- `android/app/src/main/java/com/ugch/game/MainActivity.java` — Android WebView and local document picker integration
- `android/app/src/main/AndroidManifest.xml` — app permissions and activity configuration
- `android/app/build.gradle`, `android/build.gradle`, `android/settings.gradle`, `android/gradle.properties` — Android build configuration
- `.github/workflows/android.yml` — cloud APK build workflow
- `game-data/*.json` — editable game content data

Use a text/code editor on Android to edit these files in `UGCH_Standalone`. The APK is a compiled package: files inside an installed APK are not directly editable. Change the project source and rebuild the APK to include source-code changes.

## Editing game content without rebuilding

In the game, open **Super Editor → Save**. Export the editable data pack, edit the resulting JSON in a text editor, and import it again. On Android, the app uses the system file picker to open and save JSON documents. This allows editing from Downloads/Documents without granting broad storage access.

## Important

1. Back up your career save before importing edited data.
2. Keep `index.html` and the Android asset copy synchronized when editing code.
3. Validate JSON before importing; malformed or missing required sections are rejected.
4. Do not edit Gradle or Java files unless you intend to rebuild the APK.

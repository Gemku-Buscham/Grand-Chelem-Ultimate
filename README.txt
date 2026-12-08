GRAND CHELEM ULTIMATE — INDEPENDENT ANDROID STARTER BUILD

ANDROID 12 COMPATIBILITY
- The Android app is configured with minSdk 23, so Android 12 devices are supported.
- The app is a native Android WebView shell around the included self-contained game.
- It is not a Project Ignis modification.

PLAY NOW WITHOUT INSTALLING
- Open index.html in a modern browser (Android Chrome recommended).
- Progress is saved in browser local storage.
- Use Super Editor > Save to export/import a UGCH JSON career.

BUILD AN APK
- The android/ folder is a standalone Android Gradle project.
- It uses Android Gradle Plugin 8.7.3, Gradle 8.9, and Java 17.
- The .github/workflows/android-apk.yml workflow can build a debug APK in GitHub Actions.
- In a GitHub repository containing this project, open Actions, choose "Build Grand Chelem Ultimate APK", and select "Run workflow".
- When the run finishes, open the run's Artifacts section and download "Grand-Chelem-Ultimate-Android-APK". Extract the downloaded artifact ZIP to get app-debug.apk.
- Install app-debug.apk on the Android 12 phone. If Android asks, allow installation from the browser or file manager used to open it.
- This is a debug APK for personal testing, not a Play Store release-signed package.

SCOPE
This is a playable prototype: team management, driver roster/traits, car and powertrain development,
race simulation, standings, finances, and JSON save import/export. This original standalone implementation
uses no Project Ignis code or assets.


END-OF-SEASON AWARDS UPDATE
- Awards ceremony appears after the final race of each season.
- Awards are calculated from stored race results and driver traits.
- Includes championship, wins, podiums, consistency and several Easter-egg awards.
- Award history is stored in the local career save and JSON export.
- Browser and Android WebView game HTML files are synchronized.


GAMEPLAY EXPANSION MILESTONE
- Added selectable Driver, Manager and Combined career modes.
- Added career identity, manager profile progression and season history.
- Added Track Studio: create, edit, delete and add circuits to the calendar.
- Track grip, tyre abrasion, overtaking, aerodynamic demand and weather now affect simulation.
- Added trait laboratory with built-in effects and custom trait creation.
- Trait effects influence race pace, wet-weather performance, qualifying, tyre wear, starts, overtaking, defence, restarts and other simulation factors.
- Added race strategy controls for tyres, aggression, fuel load, pit plan and weather.
- Added AI opponents, mechanical failure probability, morale changes and season progression.
- Updated save schema to version 2 with backward-compatible migration and JSON import/export.
- Browser and Android WebView HTML files are synchronized.

LIMITATIONS / NEXT MILESTONE
- Historical F1 season browsing remains an archive layer; it does not automatically populate fully verified historical playable grids.
- F4 series currently have series profiles, not verified year-by-year complete entries/results.
- Circuit geometry editor, multi-class race engine, full staff/recruitment system, contract market, and live race lap-by-lap interface remain future work.
- Current race simulation is a strategic result simulation, not a real-time physics simulation.


LOCAL FILE EDITING UPDATE
- Full project source remains unpacked and editable in UGCH_Standalone.
- Added game-data/editable-game-data.json starter content pack and game-data/README.md.
- Added Super Editor data-pack export/import/template actions.
- Added Android Storage Access Framework document open/save integration; users can choose JSON files in Downloads/Documents without broad storage permission.
- Added LOCAL_EDITING_GUIDE.md documenting source and data files.
- Root browser HTML and Android bundled HTML are synchronized.

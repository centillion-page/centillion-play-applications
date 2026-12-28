Centillion Play — Android
123 games. Fully offline. No downloads needed to play.
Centillion Play for Android is the native Android companion to play.centillion.page — a classic-2015-style game platform with 123 playable worlds, a game Studio, party play, and a credits/shop economy. The Android app bundles the full game library inside the APK, so every game works in airplane mode, on a bus, or anywhere with no Wi-Fi.
!Centillion Play home screen
<!-- Screenshot placeholder: replace docs/screenshots/home.png with a real capture -->
Features
123 games offline — the complete Centillion Play library (23 built-in classics + the 100-game Mega Drop) is bundled in the app's assets. No network required to play.
Online / offline toggle — switch in the in-game Offline card:
Offline mode (default): plays the bundled build — guest play, all 123 games, local progress.
Online mode: loads the live site at play.centillion.page for Clerk sign-in, chat, leaderboards, and the newest updates.
The choice is remembered between launches.
Godot-style physics — variable jump height (tap = short hop, hold = full jump), coyote time, jump buffering, substepped collision (no falling through floors), ground friction vs. air control, and frame-rate-independent movement.
Score posting — finishing a Mega Drop or Centillion Select game posts your score to the Centillion Play API, even from offline mode. If there's no connection, scores queue on-device and retry automatically when you're back online.
Native touches — haptic feedback on jump/land, immersive fullscreen, keep-screen-on while playing, external links open in your browser.
Party play — CENT-XXXX party codes work online; offline, bot rivals fill the server so games are never empty.
No ads, no purchases. Guest progress merges into your account when you sign in online.
Screenshots
Home (2015 landing)
Gameplay
Discover
!Home
!Gameplay
!Discover
<!-- Screenshot placeholders: add real PNGs under docs/screenshots/ -->
Build in Android Studio
Requirements: Android Studio (latest stable), JDK 17 (bundled with Android Studio), Android SDK 35.
Clone this repo and open the project folder in Android Studio.
Wait for Gradle sync to finish (first sync downloads dependencies).
Connect a phone with USB debugging on, or start an emulator (API 26+).
Press Run ▶.
That's it — the web game build is already bundled in app/src/main/assets/, so there's no manual copy step.
Build an APK manually
Debug APK: Build → Build App Bundle(s) / APK(s) → Build APK(s). Output lands in app/build/outputs/apk/debug/.
Release APK/AAB: Build → Generate Signed App Bundle / APK, using your own keystore.
Project facts


Package
page.centillion.play
Min SDK
26 (Android 8.0)
Target / Compile SDK
35
Language
Kotlin (Java 17 target)
Orientation
Landscape
Permissions
INTERNET, VIBRATE
APK builds with GitHub Actions
Every push to main builds a debug APK automatically:
Go to the Actions tab of this repo.
Open the latest Build Android APK run.
Download the centillion-play-debug-apk artifact.
Unzip it and install app-debug.apk on your phone (you may need to allow "install from unknown apps" for your browser/file manager).
The workflow (.github/workflows/android.yml) sets up JDK 17, runs ./gradlew assembleDebug, and uploads the APK as a build artifact. No secrets or signing keys are needed for debug builds.
API
The app talks to the public Centillion Play API at https://play.centillion.page. Guest requests work without an account; signed-in requests send a Clerk JWT as a Bearer token.
Endpoint
What it does
GET /api/version
API/app version, game count, minimum Android version
GET /api/games?topic=&source=&q=
Full 123-game catalog, filterable by topic, source, or search
GET /api/games/:id
One game's details
POST /api/scores
Submit a score: { "gameId": "...", "score": 123, "guestName": "..." }
GET /api/leaderboard/:game?limit=
Best-per-player leaderboard for a game
Example:
curl https://play.centillion.page/api/version
curl "https://play.centillion.page/api/games?topic=candy"
curl -X POST https://play.centillion.page/api/scores \
  -H "Content-Type: application/json" \
  -d '{"gameId":"candy-gem-scramble","score":420,"guestName":"Akira"}'
Native code calls these through CentillionApi.kt (OkHttp + coroutines), and the web layer can reach native features through the window.CentillionAndroid bridge: version(), platform(), haptic(ms), fullscreen(bool), share(text, url), and setClerkToken(jwt).
Updating the bundled games
When the web version ships new games or fixes:
Copy the new index.html, app.js, sw.js, manifest.webmanifest, and assets/ from the centillion-play repo into app/src/main/assets/.
Bump versionCode / versionName in app/build.gradle.kts.
Push — Actions builds a fresh APK.
Known limits
Clerk sign-in and chat need a real web origin, so they only work in online mode. Offline mode is guest-only by design.
Debug APKs from Actions are unsigned-for-release; use a signed build for the Play Store.
License
MIT — do what you like, keep the copyright notice. Centillion Play is an original project; it is not affiliated with Roblox Corporation. All game worlds, art, and code here are original or procedurally generated.

Made with 💚 by Centillion · Play in the browser at play.centillion.page

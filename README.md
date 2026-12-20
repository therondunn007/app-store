# Theron's App Store

Native Kotlin Android app store (`com.therondunn007.appstore`, v1.0 / versionCode 1).
Lists all 14 apps: 10 web games (Install/Open opens the live link, browser offers
Install/Add to Home screen) and 4 APK apps (Drone & Cub Simulator, Motion Watch,
SDR Radio, Trip Tracker — download from GitHub latest release, system installer,
installed/update detection via each app's update.json where published).
Gold-banner self-update from this repo's update.json.
Permissions: INTERNET + REQUEST_INSTALL_PACKAGES only. Android always requires
the user's Install tap; first APK install asks once to allow installs from this store.

Build: `./build.sh` (manual aapt2+kotlinc+d8+apksigner, same as Trip Tracker).
Keystore: `app-store.keystore` (alias appstore) — keep forever, never regenerate,
never publish. Cert SHA-256 starts 033b8e9e.

Publish (parent, browser): create GitHub repo `therondunn007/app-store` (public),
upload source + update.json (NOT keystore, NOT build/), release v1.0 with asset
exactly `app-store.apk`, then verify raw update.json. Release first, update.json last.
Play Store (#3) later: needs $25 dev account, AAB targetSdk 35+, store listing,
data-safety form; REQUEST_INSTALL_PACKAGES is restricted on Play — the Play
edition would link out instead of installing APKs.

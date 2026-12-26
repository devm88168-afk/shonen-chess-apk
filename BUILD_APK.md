# Shonen Chess — Android APK Build Guide

Is PC par `Java`, `Android SDK`, `Gradle`, aur `Node.js` installed nahi hain, isliye ready-to-compile native **Android WebView project** yahan bana diya gaya hai (`anime-chess-android/`). Yeh 100% offline chalta hai aur saare animations + sound effects support karta hai.

## Tareeka 1 — Bina Android Studio ke Free APK Banayein (GitHub Actions, ~2 Minute)
1. GitHub par ek naya repo banayein (e.g. `shonen-chess`).
2. `anime-chess-android` folder ke **andar ki saari files aur folders** (`.github/` folder samet) repo mein upload/push karein.
3. Repo ke **Actions** tab mein jayein → **“Build Shonen Chess Android APK”** workflow chalega (ya manually **Run workflow** dabayein).
4. Complete hone par **Artifacts** section se **`ShonenChess-debug-apk`** download karein → zip unzip karke **`app-debug.apk`** apne phone mein install kar lein!

*(Phone mein install karte waqt “Install from unknown sources” allow karein.)*

## Tareeka 2 — Android Studio se Local APK Banayein
1. PC par **Android Studio** install karein.
2. **Open** → `anime-chess-android` folder select karein.
3. Gradle sync poora hone ke baad top menu se:
   **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. APK yahan ban jayegi:
   `app\build\outputs\apk\debug\app-debug.apk`

## Game Update Karna
Agar `anime-chess/` mein koi rule ya animation badlo, toh bas `index.html`, `styles.css`, `powers.js`, `engine.js`, aur `app.js` ko copy karke `anime-chess-android/app/src/main/assets/www/` mein replace kar dena aur dobara APK build kar lena.

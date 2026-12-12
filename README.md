# VibeQuest

A beginner-friendly, offline-capable activity discovery app built with HTML, CSS and vanilla JavaScript. User data is stored locally with `localStorage`.

## Project structure

```text
VibeQuest/
├── www/
│   ├── index.html
│   ├── icon.svg
│   ├── manifest.webmanifest
│   └── sw.js
├── capacitor.config.json
├── package.json
├── .gitignore
└── README.md
```

## Run the web app

Open `www/index.html` in a browser. For PWA installation and service-worker testing, serve the `www` folder over localhost or HTTPS.

## Convert it into an Android project

### Requirements

- Node.js 22 or newer
- Android Studio and Android SDK
- Internet connection for initial package and SDK downloads

### Commands

Run these commands from the project root:

```bash
npm install
npm install @capacitor/android
npx cap add android
npx cap sync android
npx cap open android
```

Wait for Android Studio to finish Gradle sync. Then select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

The debug APK is normally generated at:

```text
android/app/build/outputs/apk/debug/app-debug.apk
```

After changing files in `www/`, run:

```bash
npx cap sync android
```

Then build the APK again.

## Upload to GitHub

1. Create a new empty repository on GitHub.
2. Extract this ZIP.
3. Open a terminal in the extracted `VibeQuest` folder.
4. Run:

```bash
git init
git add .
git commit -m "Initial VibeQuest project"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

Replace the remote URL with your own GitHub repository URL.

## Notes

- The Android `android/` platform folder is generated locally by `npx cap add android`; it is not included in this source ZIP.
- Do not commit signing keystores, passwords, `local.properties`, or other private credentials.
- This starter app does not include accounts, backend/cloud sync, push notifications, or native alarm scheduling.

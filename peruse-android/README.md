# Peruse — Android APK

A PDF reader where 1 page = 1 card. Read every page, or tap Summarize
for an AI summary (page-level and chapter-level) powered by Gemini
with your own Google AI API key.

## Build (no Android Studio needed)

1. Create a new GitHub repository and push this folder to it:
   ```
   git init
   git add .
   git commit -m "Peruse v1"
   git branch -M main
   git remote add origin https://github.com/<you>/peruse.git
   git push -u origin main
   ```
2. The **Build APK** workflow runs automatically (or trigger it from the
   Actions tab → Build APK → Run workflow).
3. When it finishes, download the `peruse-debug-apk` artifact,
   unzip it, and install `app-debug.apk` on your phone
   (allow "install from unknown sources").

## First run

1. Open the app → tap **⚙ API key** (top right).
2. Paste a Google AI API key (free at https://aistudio.google.com → "Get API key").
3. Upload a PDF and read. The key is stored in the app's localStorage,
   on-device only.

## Layout

```
app/src/main/assets/index.html   <- the entire app UI + logic
app/src/main/java/.../MainActivity.java  <- WebView wrapper + file chooser
.github/workflows/build-apk.yml  <- CI build
```

To iterate on the app, edit `index.html`, push, download the new APK.

## Notes

- Debug-signed APK: fine for personal use / sideloading. For Play Store,
  add a release signing config.
- The AI model is set in `index.html` (`AI_MODEL`, default `gemini-2.5-flash`).

# One Line — a dot puzzle

Draw a single unbroken line through every dot on the board, starting at the
orange ring (**S**) and ending at the teal square (**E**). No retracing, no
crossing your own line.

This repo contains:
- `index.html` — the game itself (pure HTML/CSS/JS, no build step, no
  dependencies)
- `electron/` — a desktop app wrapper (Windows `.exe`, Mac `.dmg`, Linux
  `.AppImage`)

---

## Play it instantly

Open `index.html` in any browser — that's the whole game, no install needed.

### Host it free with GitHub Pages
1. Push this repo to GitHub.
2. Go to **Settings → Pages** → set source to the `main` branch, root folder.
3. GitHub gives you a public URL like `https://yourname.github.io/one-line/`
   that anyone can play in a browser, on desktop or mobile.

---

## Build a desktop app (.exe / .dmg / .AppImage)

**Requirements:** [Node.js](https://nodejs.org) (LTS).

```bash
cd electron
npm install
npm run start        # optional: try it as a desktop window first
npm run dist:win      # → Windows .exe installer (NSIS)
npm run dist:mac      # → Mac .dmg   (must be run on macOS)
npm run dist:linux    # → Linux .AppImage
```

Output lands in `electron/dist/`. That installer file is what you share.

The Windows `.exe` can be built from Windows, Mac, or Linux. The Mac `.dmg`
must be built on an actual Mac, per Apple's tooling requirements.

The app is unsigned by default, so first-time users may see an "unknown
publisher" warning from Windows SmartScreen or Mac Gatekeeper — this is
normal for unsigned indie apps and doesn't affect functionality. Code
signing is an optional later step if you want to remove that warning.

---

## Build an Android app (.apk)

### Option A — PWABuilder (no Android SDK needed, recommended)
1. Publish `index.html` somewhere public — GitHub Pages (see above), Netlify,
   or Vercel all work and are free.
2. Go to **https://www.pwabuilder.com**, paste your site's URL.
3. Click **Package for stores → Android** to generate a downloadable `.apk`
   (and `.aab` if you later want the Play Store).

### Option B — Capacitor (local Android Studio build)
**Requirements:** Node.js + [Android Studio](https://developer.android.com/studio)
with the Android SDK installed.

```bash
cd electron
npm install @capacitor/core @capacitor/cli @capacitor/android
npx cap init "One Line" "com.yourname.oneline" --web-dir .
npx cap add android
npx cap copy
npx cap open android
```
Then in Android Studio: **Build → Build Bundle(s)/APK(s) → Build APK(s)**.
The `.apk` appears under `android/app/build/outputs/apk/`.

---

## How the game works

- 8-directional moves between dots (orthogonal + diagonal).
- The end dot (**E**) can only be the final move — you must visit every
  other dot first.
- Diagonal moves can't cross another diagonal move already drawn through
  the same cell, keeping the line tangle-free.
- Tap any earlier dot on your line to rewind to it. Lift and resume
  dragging from your last dot at any time.
- Puzzles are randomly generated and always solvable; grid size grows each
  level.

## License

MIT — see `LICENSE`.

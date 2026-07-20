# Half Marathon Tracker — install on your phone

This is an installable web app (PWA). Once hosted, it behaves like a native app: home screen icon, fullscreen, works offline, all data saved on your phone.

## Step 1 — Host it (free, ~5 min, pick one)

**GitHub Pages**
1. Create a free account at github.com, then create a new repository (e.g. `hm-tracker`), set it to Public.
2. Upload all files from this folder (index.html, manifest.webmanifest, sw.js, both icons) via "Add file → Upload files".
3. Repo Settings → Pages → Source: "Deploy from a branch" → branch `main`, folder `/ (root)` → Save.
4. After a minute your app is live at `https://YOURUSERNAME.github.io/hm-tracker/`

**Netlify**
1. Sign up free at netlify.com.
2. Drag this whole folder onto the "Deploy" drop zone. Done — you get a live URL instantly.

## Step 2 — Install on your phone

1. Open the URL in **Chrome** on your Android phone.
2. Tap the **⋮ menu → "Add to Home screen"** (or "Install app" if Chrome offers it).
3. Launch it from the icon — fullscreen, no browser bars.

## Notes

- Progress, weights, and run logs are stored on your phone (localStorage). Clearing Chrome's site data will erase them, so don't "clear browsing data" for this site.
- Works fully offline after the first visit.
- Data does not sync between devices — log on the phone you train with.

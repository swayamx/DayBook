# Daybook — Android App Setup

This folder is a complete installable app (a Progressive Web App / PWA). It looks
and behaves like a native Android app: full-screen, home-screen icon, works
offline, and everything you write is saved on your phone automatically.

## Folder contents
```
daybook-app/
├── index.html          → the whole app (diary, notebook, calculator)
├── manifest.json        → tells Android how to install it
├── sw.js                → enables offline use
└── icons/                → app icons (your phone's home screen icon)
```

## Step 1 — Put it online (required once)
Android can only "install" a web app from a real address (not a file on your
computer). Pick any free option — this takes about 2 minutes:

**Easiest: GitHub Pages**
1. Create a free GitHub account if you don't have one → github.com
2. Create a new repository, e.g. `daybook-app`
3. Upload all the files in this folder (drag and drop on the GitHub web page,
   keeping the `icons` folder intact)
4. Go to the repo's **Settings → Pages**, set source to the `main` branch, save
5. GitHub gives you a URL like `https://yourname.github.io/daybook-app/`

Other equally good free options: **Netlify Drop** (netlify.com/drop — just
drag the folder in, no account needed) or **Vercel**.

## Step 2 — Install it on your Android phone
1. Open the URL from Step 1 in **Chrome** on your Android phone
2. Tap the **⋮** menu (top right) → **"Add to Home screen"** (or you'll see an
   automatic "Install app" banner/prompt)
3. Confirm — Daybook now has a real icon on your home screen and opens
   full-screen, with no browser bar
4. From then on it works **offline** too — your diary, notes, and calculator
   tape are all stored directly on your phone

## (Optional) Step 3 — Get an actual installable .apk file
If you specifically want a `.apk` (e.g. to share the file directly, sideload
without Chrome, or publish to the Play Store):

1. Go to **https://www.pwabuilder.com**
2. Paste in your Step 1 URL and click **Start**
3. Choose **Android** as the platform and click **Generate Package**
4. Download the `.apk` (or `.aab` for Play Store submission)

This is a free Microsoft tool made exactly for converting PWAs like this one
into Android packages — no coding needed.

## Notes
- Your data lives in the phone's browser storage for that installed app. It
  won't sync between devices unless you add a backend — happy to help build
  that (e.g. with a simple cloud database) if you want cross-device sync later.
- Uninstalling the app from your home screen will also clear its saved data,
  same as any Android app.
- To update the app later, just re-upload changed files to the same hosting
  spot — installed users will get the update automatically next time they
  open it with a connection.

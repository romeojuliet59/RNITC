# RNITC Institute Management System (PWA)

A standalone, installable web app for student admissions, registration,
search, and fee receipts. No backend, no build step, no subfolders —
every file sits flat in one folder so you can upload it all in one go.

## Files in this folder

```
index.html
manifest.json
service-worker.js
icon-192.png
icon-512.png
icon-maskable-512.png
apple-touch-icon.png
favicon-32.png
README.md
```

## Deploy to GitHub Pages

1. Create a new repository on GitHub (e.g. `rnitc-ims`).
2. On the repo's home page, click **Add file → Upload files**, then drag in
   *all* the files above at once (straight into the repo root — no folders
   needed) and commit.
3. Go to **Settings → Pages → Build and deployment → Source → Deploy from a
   branch**, pick branch `main`, folder `/ (root)`, and save.
4. Wait a minute, then visit `https://<your-username>.github.io/<repo-name>/`.

That's it — no npm, no build tools.

## Installing it as an app

Once it's live over HTTPS (GitHub Pages gives you this automatically), open
the URL on a phone or desktop and:
- **Android/Chrome/Edge:** browser menu → "Install app" / "Add to Home screen"
- **iOS Safari:** Share button → "Add to Home Screen"
- **Desktop Chrome/Edge:** install icon in the address bar

It'll then open in its own window/icon, work offline after the first load,
and keep your data on that device.

## About your data

There's no server and no account system — every student record, fee
receipt, and payment is saved in **this browser's local storage on this
device only**. That means:
- Clearing your browser data / site data will erase it.
- It won't automatically appear on another phone or computer.
- Use the **Export backup** / **Import backup** buttons in the footer to
  move data between devices or keep a safety copy (downloads/loads a
  `.json` file). Do this periodically.

## Local testing before you deploy

Service workers need `http://` or `https://`, not `file://`. From this
folder, run a quick local server, e.g.:

```
python3 -m http.server 8000
```

then open `http://localhost:8000` in your browser.

## Updating the app later

- Bump `APP_VERSION` (and `APP_VERSION_DATE`) near the top of the
  `<script>` block in `index.html` for *any* change, big or small —
  it drives the version stamp shown in the header.
- Bump `CACHE_NAME` in `service-worker.js` to match, so installed
  copies pick up your update instead of serving a stale offline cache.
- Re-upload the changed file(s) to the repo — GitHub Pages redeploys
  automatically.

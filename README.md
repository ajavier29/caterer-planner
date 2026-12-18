# Caterer Planner

A phone app for caterers: dashboard, event calendar, menu with price per pax, billing with GCash / Maya / bank QR, government and private collectibles, color themes and light or dark mode.

It runs fully on the phone. After the first open, it works without internet.

## Files

| File | What it does |
| --- | --- |
| `index.html` | The whole app |
| `manifest.webmanifest` | Lets the phone install it with a name and icon |
| `sw.js` | Keeps a copy on the phone so it opens offline |
| `icons/` | App icons |

## Put it online with GitHub Pages

1. Create a new **public** repository, for example `caterer-planner`.
2. Upload every file in this folder, keeping the `icons` folder.
3. Open **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. Wait about a minute. Your app is at `https://YOUR-USERNAME.github.io/caterer-planner/`

## Install on a phone

- **Android (Chrome):** open the link, tap **⋮ → Add to Home screen → Install**.
- **iPhone (Safari):** open the link, tap **Share → Add to Home Screen**.

Open it once while online. After that it works offline.

## Pushing an update

1. Replace `index.html` with the new version (upload it again on GitHub, or `git push`).
2. In `sw.js`, change `VERSION` (for example `caterer-v1` to `caterer-v2`) so phones pick up the new copy.
3. Close and reopen the app on the phone while online.

## Your data

Events, menus, payments and settings are saved on each phone, inside the app. They are **not** uploaded to GitHub. To move data to another phone, use **Settings → Database → Export backup**, then **Import backup file** on the other phone. Export a backup regularly.

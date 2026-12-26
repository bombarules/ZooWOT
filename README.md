# Backyard Zoo (WOT)

A phone web app for tracking the animals in your backyard: crows, squirrels, blue jays, cats and more.

## Host it on GitHub Pages
1. Upload every file in this folder (the app, the icons, and the manifests) to this repository.
2. Settings > Pages > Branch: `main`, folder `/ (root)` > Save.
3. Open `https://YOUR-USERNAME.github.io/REPO-NAME/` and add it to your home screen.

## What's new in 1.2
Sticker book, crow flock counter, crow calendar, food test, gift shelf, animal of the day, yard sounds, season decorations, weather tags, camera stills, feeding reminder, family names, weekly recap card, and an About screen.

## Supabase
The app connects to the ZooWOT Supabase project automatically. There's nothing to type in. `supabase-setup.sql` is kept here in case the database ever needs to be set up again.

## App icon
Pick an icon in the app's Storage tab, then use Share > Add to Home Screen. Delete and re-add to change it later.

## App icon
Choose an icon in the app's Storage tab, then add WOT to your home screen (delete and re-add it if it's already there).

## What's in this zip
- Everything at the top level is the app. Upload those files (not the `extras` folder) to the root of your GitHub repo.
- `extras/screenshots`: theme previews and screenshots of the app.
- `extras/icon-artwork`: full-size artwork for the three app icons.

## Pushing an update
1. In `index.html`, change `const APP_VERSION = '1.1';` to the new number (for example `'1.2'`).
2. In `version.json`, set `"version"` to the same number and write a short `"notes"` line about what's new.
3. Upload both files. Anyone with WOT open sees a pink "New update" banner and taps Update.

## Crow crew pictures
The `crew` folder holds the drawings and camera close-ups for the six named crows (Lookout, Peanut Boss, Sky Gazer, Tail Spot, Puffball, Solo Scout). Keep it at the top of the repo, next to `index.html`.

## License
© 2026 Bombarules. All rights reserved. See `LICENSE`.

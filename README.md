# POWER V1.1 — Official release

Includes all V8 functionality and the approved crystal-glass dumbbell icon. Existing local storage keys and app identity are unchanged. Upload all six files to the existing GitHub Pages repository. Export a backup before updating. Android may require reinstalling the app to refresh its icon.

# POWER — Strength Training App

A mobile-first strength training web app (PWA) for tracking bench press, squat and deadlift progress.

## Files
- `index.html` — complete app
- `manifest.webmanifest` — installable app metadata
- `sw.js` — basic offline caching

## Updated features
- Main lift working weights calculate automatically from the saved current 1RM.
- Default training max is 90% of 1RM. The weekly main-lift intensity cycles through 70%, 75%, 80%, then 60% of training max for the deload week.
- You can edit, add or remove exercises on each day. Link an exercise to a lift 1RM and set a percentage to calculate its suggested load. Leave accessories unlinked (for example leg press) and choose an appropriate load based on your own performance.
- Bench press is on its own bench-focused day, not squat day.

## Publish with GitHub Pages
1. Create a GitHub repository named `power-strength-app`.
2. Extract this ZIP on your computer.
3. Upload **the files inside the folder** (not the ZIP itself) to the repository root using **Add file → Upload files**.
4. Commit the upload.
5. In the repository, open **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Select branch `main` and folder `/ (root)`, then Save.
8. Wait a minute or two. GitHub will show your site URL under Settings → Pages.

Open the URL on your phone. On iPhone use Share → Add to Home Screen. On Android use the browser menu → Install app / Add to Home Screen.

## Data
Workout records are stored locally in the browser on the device. Use **Workout history → Export data** to download a JSON backup. Data does not automatically sync between devices.

## Training note
Targets are set to 140 kg bench, 180 kg squat and 200 kg deadlift. Current 1RMs start at zero and must be entered by the user. The sample programme is a general template; adjust loads, exercise selection and volume to your ability, technique and recovery.

## Version 3
Dedicated legs, chest/shoulders/triceps, and back/biceps days. On first launch this update replaces the old exercise list (including custom exercises), preserving saved lift records, history and training settings. Subsequent edits persist. Export your data before updating if you want a copy of the old exercise list.

## Version 4
Settings supports themes, custom accent colours, density, workout names, training days, weekly percentages and JSON backup restore. Programme exercises can be reordered and assigned manual weights. Existing V3 data is retained on the same browser. Export a backup before updating.

## V5
Today and Train tabs, set logging, automatic calendar weeks anchored to a configurable start date. Existing V4 storage retained. Manual week selection disables automatic progression. Main lift loads use saved 1RM; accessories use manual loads.

## V6
Near-black and red default appearance (applied once to existing installations). Appearance remains editable. Plan includes a four-week kg and percentage table; Train and Plan show both kg and percentage for linked lifts. Existing records and workouts are preserved by retaining the same local storage key.

## V7 Android installation
Upload all six files to the repository root. Open the published HTTPS site in Chrome. Tap Install POWER when available or use Chrome’s installation menu. Remove the old shortcut, but do not clear site data if you want to retain workout records.

## V8
Dated 1RM history and lift charts, glass styling and animated startup. Existing undated maxes can be saved again to establish a dated baseline. Back up data before updating.

### V8 glass icon update
The Android icon now uses a red glass dumbbell on a glossy dark background. Existing installed icons may take time to refresh. If necessary, remove and reinstall the app without clearing browser site data. Export a backup first.

## V1.1
Upload all seven files. New opening animation and history deletion controls. Clearing history preserves current 1RMs, settings and programme. Export a backup before deleting.

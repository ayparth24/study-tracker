# Study Tracker

<img src="icon.png" width="96" height="96" alt="Study Tracker logo - a mint and cyan hourglass on a deep violet badge">

A small offline study app in one HTML file. Open it, pick a subject, start the timer, and it keeps track of chapters, revisions, test marks and how consistent you have been. Everything is saved in your browser.

Live app: https://ayparth24.github.io/study-tracker/

## Screenshots

| Timer and focus | Week, revision and subjects | Subjects and test marks |
| --- | --- | --- |
| ![Study Tracker timer](screenshot-1.png) | ![Study Tracker weekly chart](screenshot-2.png) | ![Study Tracker subjects](screenshot-3.png) |

## Features

- **Stopwatch or countdown** - switch on the timer card. Stopwatch counts up; countdown counts down from a time you pick (10m, 15m, 25m, 45m, 1h or any number of minutes) and saves the session when it ends.
- **Pomodoro mode** - 25 minutes of study, 5 minute break, repeating.
- **Focus screen** - starting a session takes over the screen with just the running timer, a 5 minute Break and Stop. Tap the time to pause.
- **Distraction watch** - leave the app for more than 20 seconds during a session and it counts a distraction, then shows a warning when you come back. Stopping a session never triggers it.
- **Daily goal** - no default: nothing is pre-set until you choose. Tap the Goal button on the timer card and enter hours (2.5, 2,5, 2h) or minutes (90m); the ring fills as you study.
- **Subjects and chapters** - add subjects from a built-in, searchable subject list (no typing needed), add chapters under each, tick them off as you finish.
- **Revisions** - chapters that are due for revision show up in a "Revision due" list; mark each revision as done.
- **Test marks** - log marks for tests per subject and see the scores together.
- **Activity heatmap** - a calendar heatmap of study days, plus a streak count.
- **Weekly view** - how much you studied this week, per day.
- **Backup** - export all data to a JSON file and import it back later.
- **Works offline** - no accounts, no server, no background traffic. The only network call is the optional update check described below.

## Run it locally

There is nothing to build. Either:

1. Download `index.html` and double-click it, or
2. Serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Your data

All data lives in your browser's `localStorage` on the device you use. Nothing is uploaded anywhere. That also means:

- Clearing browser data, or opening the app in a different browser or device, starts you with an empty tracker.
- Use **Export data** to save a backup file, and **Import data** to restore it.

## Android app

Installable build: **[study-tracker-1.6.0.apk](https://github.com/ayparth24/study-tracker/releases/download/v1.6.0/study-tracker-1.6.0.apk)** (release page: [v1.6.0](https://github.com/ayparth24/study-tracker/releases/tag/v1.6.0)).

The app is this same page wrapped with Capacitor, so it runs offline and keeps your data in the app's own local storage.

- **Logo** - an hourglass mark (mint to cyan sand on a deep violet badge), used as the launcher icon, the favicon and the release image. Artwork lives at the repo root: `logo-1024.png` (master), `icon.png` (512px app icon, used by the README and the store listing), `favicon-32.png`, `favicon-16.png`, `apple-touch-icon.png` and `social-1200x630.png` (release and link-preview image). `android-launcher-96.png` / `android-launcher-192.png` and their `-round` versions are the Android launcher icons the build copies into every mipmap density.
- **Signed with the project's permanent release key** (`studytracker`), so each new build installs straight over the previous one and keeps your data.
- The 1.0.0 build was debug-signed, which Android treats as a different app. If you installed that one, uninstall it once before installing 1.6.0 - the two signatures cannot replace each other.
- **Update check inside the app**: on launch it asks GitHub for the latest release and, if a newer version exists, shows a small banner with a download link. It stays silent when you are offline or already current, and dismissing it hides it for that version.
- Every push to `main` rebuilds and re-signs it: `.github/workflows/android.yml` copies `index.html` to `www/`, runs `npm install`, `npx cap add android`, `./gradlew assembleRelease`, decrypts `android-keystore.p12.enc` with the `KEYSTORE_PASSWORD` repository secret, signs the APK with `apksigner`, and re-attaches it to the release. Bump `APP_VERSION`/`RELEASE_TAG` in the workflow, the `versionName` sed step, `package.json` and the `APP_VERSION` constant in `index.html` together when releasing a new version.

The keystore is never committed in the clear. The encrypted copy in the repo is useless without the password, which lives in the vault - not in this repo and not in the workflow file.

## License

MIT - see [LICENSE](LICENSE).

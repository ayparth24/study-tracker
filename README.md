# Study Tracker

<img src="icon.png" width="96" height="96" alt="Study Tracker icon">

A small offline study app in one HTML file. Open it, pick a subject, start the timer, and it keeps track of chapters, revisions, test marks and how consistent you have been. Everything is saved in your browser.

Live app: https://ayparth24.github.io/study-tracker/

## Features

- **Focus timer** - a countdown timer per subject, with a live progress ring.
- **Pomodoro mode** - 25 minutes of study, 5 minute break, repeating.
- **Daily goal** - a target study time (default 4h) and how much of it is done.
- **Subjects and chapters** - add subjects, add chapters under each, tick them off as you finish.
- **Revisions** - chapters that are due for revision show up in a "Revision due" list; mark each revision as done.
- **Test marks** - log marks for tests per subject and see the scores together.
- **Activity heatmap** - a calendar heatmap of study days, plus a streak count.
- **Weekly view** - how much you studied this week, per day.
- **Backup** - export all data to a JSON file and import it back later.
- **Works offline** - no accounts, no server, no network requests.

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

A ready-to-install Android build is attached to the [v1.0.0 release](https://github.com/ayparth24/study-tracker/releases/tag/v1.0.0):

**[Download app-debug.apk](https://github.com/ayparth24/study-tracker/releases/download/v1.0.0/app-debug.apk)** (about 3.6 MB)

The app is this same page wrapped with Capacitor, so it runs offline and keeps your data in the app's own local storage.

- It is **debug-signed**. That is fine for sideloading (copy the file to the phone, open it, allow installing from that source), but it is not a Play Store build - that needs a release keystore and an AAB.
- Every push to `main` rebuilds it. `.github/workflows/android.yml` runs `npm install`, `npx cap add android`, `./gradlew assembleDebug`, uploads the APK as a workflow artifact and re-attaches it to the `v1.0.0` release. Bump the version in `package.json` and in the workflow when you want a new release tag.

## License

MIT - see [LICENSE](LICENSE).

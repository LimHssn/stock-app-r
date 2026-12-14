# Stock

A small stock app for one iPhone. You add it to the home screen and it works like a normal app. All data stays on that phone. When stock runs low, staff can send the list of low items through WhatsApp.

## Install on the iPhone

1. Open the app's GitHub Pages link in **Safari**.
2. Tap **Share → Add to Home Screen**.
3. Always open it from the home-screen icon. Safari keeps a separate copy of the data.
4. In **Settings**, add the business name and logo. Both are stored on the phone, not in this repo.

## Keeping data safe

- Use **Settings → Save backup file** about once a week, and keep the file somewhere off the phone.
- To set up a new phone, install the app, then use **Settings → Restore from backup**.
- Deleting the home-screen icon deletes its data.

## Updating

Push changes to `main`. The phone loads the new version the next time it's opened (sometimes it takes a second open). If an update doesn't appear, bump `CACHE` in `sw.js`.

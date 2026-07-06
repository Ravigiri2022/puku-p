# Luna 🌸 — a private period & cycle tracker

A gentle mobile web app for tracking periods, symptoms, and cycle patterns.
**All data stays on the phone** — no account, no server, no tracking.

## Features

- Log periods with one tap ("My period started today")
- Calendar with period days, predicted periods, fertile window & ovulation estimates
- "Day X of cycle" home screen with next-period countdown (and a calm "days late" indicator)
- Daily log: flow, 12 symptoms, mood, free-text notes
- Cycle stats: average cycle & period length, shortest–longest, regularity, full history
- Reminder notification when the period is ≤2 days away (shown when the app opens)
- Works offline, installable to the home screen (PWA)
- Export / import JSON backups (Settings tab)
- Light & dark theme (follows the phone's setting)

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app — markup, styles, and logic in one file |
| `manifest.json` | PWA manifest (name, icons, standalone display) |
| `sw.js` | Service worker — caches everything for offline use |
| `icon-*.png` | App icons (180 for iOS, 192/512 for Android) |

## Putting it on her phone

The PWA bits (offline + home-screen install) need HTTPS hosting. Any free static host works:

**GitHub Pages** — push this folder to a repo, enable Pages in repo settings.
**Netlify Drop** — drag the folder onto <https://app.netlify.com/drop>, done in 10 seconds.

Then on her phone, open the URL and:
- **iPhone (Safari):** Share → *Add to Home Screen*
- **Android (Chrome):** Menu → *Install app*

After that it opens full-screen like a native app and works offline.

> Data lives in the browser's localStorage for that site — use **Settings → Export backup**
> occasionally so nothing is lost if the browser data is ever cleared.

## Notes

- Predictions use the average of her last 6 cycles (default 28 days until there's history).
- Fertile window / ovulation are estimates for awareness only — **not** contraception.
- Reminders fire when the app is opened (web apps can't schedule background pushes without a server).

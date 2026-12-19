# 90 Day Challenge PWA

## Included
- January–March 2027 calendar (90 days)
- Nine habit check-ins per day
- Completion percentage, total check-ins and perfect-day streak
- Individual reminder times for all nine habits
- Local device storage and JSON backup/restore
- Installable PWA shell and offline app shell

## Install on Android
1. Upload the contents of this folder to an HTTPS host (for example, GitHub Pages or Netlify).
2. Open the HTTPS URL in Chrome on Android.
3. Tap **Install app** if offered, or Chrome menu → **Add to Home screen**.
4. Open the installed app and tap **Enable notifications**.

## Important reminder limitation
This is a static PWA with no push-notification server. Individual reminders use browser timers while the app is open. Android/Chrome may pause timers when the app is closed, the device is in battery saver, or the browser is suspended. For dependable reminders when the app is fully closed, a hosted push-notification backend or a native Android app with scheduled alarms is required.

Progress and reminder settings are stored locally in this browser on this device. Use Export progress to back up.

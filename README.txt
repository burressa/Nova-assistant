NOVA Android starter (PWA)

This is a first usable app foundation, not yet a native APK and not yet connected to a cloud AI model.

Features:
- Home dashboard and task manager
- Notes saved locally on the device/browser
- Browser speech recognition where supported
- Spoken responses using device/browser text-to-speech
- Adjustable voice style and speed
- Installable PWA when hosted over HTTPS

IMPORTANT: local browser storage can be cleared by browser settings. Export/backup and sync are not included yet. Voice recognition support varies by Android browser. Background notifications and reliable scheduled reminders are not included yet.

To install on Android:
1. Host these files at an HTTPS address (for example, a GitHub Pages site).
2. Open that HTTPS address in Chrome on Android.
3. Open Chrome's menu and choose Install app or Add to Home screen.
4. Launch NOVA from the home screen.

Next development stages:
1. Add secure AI backend integration.
2. Add reliable reminders/notifications and backup/sync.
3. Package as a native Android app (APK/AAB) and test on the device.

Do not put private API keys in index.html or any other browser-delivered file.

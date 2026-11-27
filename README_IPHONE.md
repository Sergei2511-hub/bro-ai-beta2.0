# BRO AI Beta 0.2 — iPhone-friendly finance tracker

## What works now
- Responsive web app designed for iPhone Safari.
- English / Ukrainian interface.
- Add income and expense entries.
- Separate currency totals (no invented exchange rates).
- Monthly spending budget.
- Local data persistence in this browser on this device.
- CSV export.
- Demo assistant response based on entered data.
- PWA manifest and offline service worker when hosted over HTTPS.

## Important limitations
This is a private beta finance tracker, not a bank or a production AI agent. It does not connect to banks, send payments, sell subscriptions, sync across devices or back up data to a server. The assistant is deterministic demo logic, not a live language model. Do not enter bank credentials, card details, passwords or sensitive personal data. Export CSV backups regularly.

## Run locally
Open `index.html` in a desktop browser for a basic test. For PWA installation and offline caching, host the files over HTTPS.

## Publish free with GitHub Pages (can be done from iPhone Safari)
1. Sign in or create an account at github.com.
2. Create a new public repository named `bro-ai-beta`.
3. In the repository choose **Add file → Upload files**.
4. Upload `index.html`, `manifest.webmanifest`, `sw.js`, and the `assets` folder (containing `icon.svg`). If mobile upload cannot select a folder, create `assets` in GitHub and upload `icon.svg` inside it.
5. Commit the files to the `main` branch.
6. Open repository **Settings → Pages**.
7. Under Build and deployment choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
8. Wait for GitHub Pages to publish. The URL will be shown on the Pages settings screen, usually `https://YOUR-USERNAME.github.io/bro-ai-beta/`.
9. Open that HTTPS URL in Safari on iPhone 13.
10. Tap Share → Add to Home Screen → Add.

GitHub UI labels may vary. Do not share the repository publicly if you later add private business logic or secrets. This static beta contains no API keys or secrets.

## Data and backups
Data is saved in Safari local storage for this site. Use Settings → Export regularly. Browser cleanup, private browsing or changing device can remove local data. This beta has no cloud account or sync.

## Before real customers or real payments
Add authentication, server-side database, privacy policy, terms, secure audit trail, monitoring, independent security review and legal assessment. For bank/payment functionality, use appropriately licensed partners and required authorizations in each target country. Payment approval must be a separate strong-authentication flow; never let a language model directly move funds.

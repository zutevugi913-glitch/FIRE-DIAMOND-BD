# FIRE DIAMOND BD

Logo-matched navy/electric-blue/fire/gold top-up website cloned locally from the existing Friend/Misu codebase structure. Friend Top-Up and Misu AI Top Up were not modified.

## Included
- Storefront (`FFX.html`) with a 10-item catalogue: FF Likes, UID Topup (BD), Weekly/Monthly, Weekly Lite, Level Up Pass, Indonesia Server, UniPin, E Football, TikTok Coin, IMO Diamonds
- Admin panel (`/admin`, `admin.html`) — set the admin password yourself in Render Environment as `FFX_PASS`
- Username/password login + Google login code-ready (`/auth/google`)
- Wallet, orders, Add Money / Instant Pay code-ready (UddoktaPay/Paymently)
- Supplier auto-delivery code-ready (keys only via Environment)
- User-supplied FIRE DIAMOND BD logo (`Main logo.jpg`), logo-matched PWA icon and 3 logo-matched banners

## No secrets copied
No passwords, API keys, OAuth secrets, payment keys or supplier keys were copied. All are read from Environment variables only.

## Render Environment to set (new account/service)
- `SITE_URL` = the new Render URL (e.g. https://fire-diamond-bd.onrender.com)
- `FFX_PASS` = admin password (choose/set it yourself; never send it in chat)
- `FFX_G` = GitHub token for data sync (only if using GitHub data storage)
- `FFX_REPO` = `micriyan-sysok/<new-repo-name>` (only if using GitHub data storage)
- `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` = new Google OAuth client for this site
  - Authorized redirect URI: `<SITE_URL>/auth/google/callback`
- `UDDOKTAPAY_API_KEY` / `UDDOKTAPAY_BASE_URL` = this site's own Paymently/UddoktaPay instance
- Optional supplier keys: `FREFIRETOPUP_API_KEY`, `VERTEX_API_KEY`

## Run locally
`node server.js` then open http://localhost:3000 (admin at /admin).

## Before going live
Replace placeholder contact links in `account.js` / footer (Telegram, YouTube, email, phone), confirm prices, and set the Environment variables above. Google login and auto payment stay off until their keys are set.

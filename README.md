# NetWorth Pro

A private, encrypted net worth tracker. It's a static web app with no server and no account. Your data is encrypted in the browser with a key derived from your master password.

## Features

- **Profiles:** separate profiles, plus an "All profiles" view with combined totals, charts and a combined PDF report (read-only)
- **Assets:** stocks on about 40 exchanges, mutual funds (India, via MFapi.in), crypto, gold (24K, 22K, 18K), FDs, EPF/PPF/NPS, real estate, cash and other assets
- **Live prices:** stock, crypto and gold prices in ₹, with day change and 30-day trend lines. Foreign prices convert to ₹ automatically
- **SIP and SWP:** monthly plans for mutual funds, with next due dates
- **Liabilities:** payoff timelines and EMI warnings
- **Cash flow and budgets:** income, expenses, categories, savings rate, CSV import and export
- **Goals, insights and calculators:** EMI, SIP and FD calculators
- **Reports:** PDF report per profile or combined
- **Security:** AES-256-GCM encryption, fingerprint or face unlock, auto-lock, encrypted backups, privacy mode that hides amounts
- **Appearance:** System, Light, Dark and AMOLED themes
- **Install:** works as an app on Android, iPhone and desktop, with offline access to the app itself

## Files

    index.html              the app (all code in one file)
    sw.js                   offline cache for the app
    manifest.webmanifest    install settings
    icon-192.png, icon-512.png, icon.svg   app icons
    proxy/worker.js         Cloudflare Worker: stock, crypto, gold and currency prices
    proxy/README.md         proxy notes and test links
    proxy/wrangler.toml     optional, for command-line deployment only
    .nojekyll               tells GitHub Pages to serve files as they are

## 1. Deploy the Worker (Cloudflare, no command line)

1. In the Cloudflare dashboard, go to **Workers & Pages → Create → Create Worker**. Name it `networth-proxy` and deploy the placeholder.
2. Click **Edit code**, replace all the code with `proxy/worker.js`, and click **Deploy**.
3. Go to **Settings → Variables and Secrets → Add**:
   - Name: `ALLOW_ORIGIN`
   - Value: your app's address exactly, for example `https://howgreatiam1-pixel.github.io`. No path, no trailing slash, no spaces.
4. Optional, for a dedicated gold source: add `METALS_API_KEY` with a GoldAPI.io token (use **Secret** if offered).
5. Click **Deploy** again, so the variables take effect.
6. Copy the Worker's address, for example `https://networth-proxy.<your-subdomain>.workers.dev`.

## 2. Deploy the app (GitHub Pages)

1. Create a public repository, for example `networth-pro`.
2. Upload every file in this folder to the top level of the repository, including the hidden `.nojekyll` file.
3. Go to **Settings → Pages**. Set **Source** to **Deploy from a branch**, **Branch** to `main`, and the folder to `/ (root)`. Save.
4. Once the site is live, tick **Enforce HTTPS**.

Your app will be at `https://<your-username>.github.io/<repo-name>/`.

## 3. Connect the app to the Worker

1. Open the app and create your vault with a master password of at least 10 characters. Keep it safe; the data can't be recovered without it.
2. Go to **Settings → Live prices**.
3. Paste the Worker address into **Proxy URL**, with no path. Leave the other endpoint fields empty.
4. Click **Save endpoints**.

## 4. Test

- In a browser tab: `<worker>/quote/RELIANCE?ex=NSE`, `<worker>/crypto/price?id=BTC`, `<worker>/gold/price?karat=24`. Each should return JSON.
- In the app: Assets → Add → Gold. The price per gram should load under the button.

## Install on your phone

- **Android (Chrome):** menu → **Install app**
- **iPhone (Safari):** Share → **Add to Home Screen**
- **Desktop (Chrome or Edge):** the install icon in the address bar

## Updating

- **App:** replace `index.html` and `sw.js` in the repository, commit, then reload the app. If an old version persists, clear the site data or reinstall the app.
- **Worker:** paste the new `proxy/worker.js` under **Edit code** and deploy. Keep the variables.

## Notes

- Only stock symbols, fund codes, coin tickers and gold purities are sent to the Worker. Your amounts and names never leave your device.
- Mutual funds (MFapi.in) cover Indian funds only.
- Prices come from unofficial public data sources, which can rate-limit or block requests. The app shows the reason on each holding.
- If you forget the master password, the data can't be recovered. Export encrypted backups regularly from Settings.

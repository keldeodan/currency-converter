# Currency Converter

A single-file, no-build currency converter — TRY, USD, EUR, GBP, KRW, JPY by default, swap in any of ~50 currencies, drag or nudge rows to reorder, live exchange rates, whole-number/decimal toggle, light/dark mode. Comic Sans, because why not.

## Deploy to GitHub Pages

1. Create a new GitHub repo (public).
2. Upload `index.html` to the root of the repo (drag-and-drop works fine on github.com, or `git push`).
3. Go to **Settings → Pages**, set Source to the `main` branch, root folder.
4. Wait a minute, then visit `https://<your-username>.github.io/<repo-name>/`.
5. On iPhone: open that link in Safari → Share → **Add to Home Screen** for an app-like icon.

No build step, no npm install — it's plain HTML loading React + Babel from a CDN.

## Live rates

Rates come from [open.er-api.com](https://www.exchangerate-api.com/docs/free), a free endpoint that needs no API key and updates once a day. If the fetch ever fails (offline, endpoint down), the app falls back to built-in approximate rates and shows an "error" status with a retry button.

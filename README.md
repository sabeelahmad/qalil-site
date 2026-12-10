# qalil-site

The website for [Qalil](https://qalil.app), an app for reading a little Quran every day (iPhone now; Android later). Served by GitHub Pages from `main` at https://qalil.app.

Plain HTML and CSS, with no build step, no JavaScript (except the one-line store redirect in `get/`), no trackers and no external requests.

| Path | Page |
| --- | --- |
| `index.html` | Home |
| `privacy/index.html` | Privacy policy: https://qalil.app/privacy/ |
| `support/index.html` | Support, FAQ and credits: https://qalil.app/support/ |
| `guides/` | Guides (index + one folder per guide): https://qalil.app/guides/ |
| `get/index.html` | https://qalil.app/get/: redirects to the App Store (Google Play for Android once `PLAY_URL` is set) |
| `android-version.json` | The newest Qalil version on Google Play, read by the Android app's "Update available" alert. Raise `latest` only once that version is live for everyone on Play (review done, rollout at 100%); see PLAY.md in the app repo |
| `404.html` | Not found |

- `assets/site.css`: all styles. Colours match the app (dark only).
- `assets/fonts/`: Inter 200, 300 and 300 italic, subset to Latin as woff2 (SIL OFL 1.1, see `Inter-OFL.txt`).
- `assets/img/`: `logo.svg`, `lockup.svg` and `icon-1024.png` copied from the app's `assets/brand/`; `og.png` (1200×630) is the lockup on the base colour; `apple-touch-icon.png` and `favicon-32.png` are resized from `icon-1024.png`.
- `CNAME`: the custom domain. `.nojekyll`: serve the files as they are.
- `assets/img/app-store-badge.svg`: Apple's official "Download on the App Store" badge (black, US-UK English), from Apple's marketing tools (toolbox.marketingtools.apple.com), unmodified. Every page has the Smart App Banner (`apple-itunes-app`, app ID 6820683400).
- `robots.txt` and `sitemap.xml`: for search engines. **Add every new page to `sitemap.xml`**, and update a page's `lastmod` when its content changes.
- The home page has schema.org structured data (`application/ld+json`, a data block, not a script). Keep it true to the app: change `offers` when the price changes.

To preview locally: `python3 -m http.server 8000`, then open http://localhost:8000.

**Changing the privacy policy:** update the "Effective" date and add a line under "Changes to this policy" with the date and what changed. Publish it before the app version that needs it.

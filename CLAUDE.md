<!--
Maintainers: this file is loaded into every Claude Code session, so keep it short.
HTML comments like this one are stripped before Claude reads the file.
-->

# PokerTrackPro marketing site

Static site served by GitHub Pages from `main` at
https://tavori-s-org.github.io/PokerTrackerApp-site/. There's no build step: each page is
one HTML file with inline CSS. Preview with `python3 -m http.server 8000`.

## Don't break

- `privacy.html`, `privacy-android.html` and `support.html` are linked from App Store
  Connect and Google Play. Never rename or move them.
- `google8eb435bd67c8a6f3.html` is the Google Search Console verification file. Keep it,
  even though it's empty.
- Absolute URLs (canonical, Open Graph, `sitemap.xml`) use the GitHub Pages address above.
  If the domain changes, update all of them together.

## When editing

- Prices, the trial length and free-versus-Pro claims must match the iOS app (currently a
  7-day trial, then $10/year in the US). The app repo's README is the source of truth. If
  the two disagree, ask rather than guess.
- After changing a page, set its `<lastmod>` in `sitemap.xml` to today.
- App Store buttons need the `app-store-link` class and a `data-ct` placement name. The
  campaign-attribution script at the end of `index.html` adds tracking parameters to them.

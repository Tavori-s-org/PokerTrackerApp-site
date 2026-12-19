# PokerTrackerApp-site

Marketing, privacy and support pages for PokerTrackPro, the poker session tracker for
iPhone and Apple Watch.

Live at https://tavori-s-org.github.io/PokerTrackerApp-site/

| Page | Purpose |
|------|---------|
| `index.html` | Landing page: features, pricing, App Store link |
| `privacy.html` | iOS app privacy policy (linked from App Store Connect) |
| `privacy-android.html` | Android app privacy policy (linked from Google Play) |
| `support.html` | Support and contact page |

Plain HTML with no build step. GitHub Pages deploys `main` automatically. To preview locally:

```bash
python3 -m http.server 8000
```

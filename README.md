# Cleanr legal pages

Static HTML for the Privacy Policy and Support pages required by Apple App
Store Connect.

## Hosting on GitHub Pages (recommended)

The main `photo_manager` repo is private, so GitHub Pages on it would require
GitHub Pro. The simplest free path is to copy this folder into a brand-new
**public** repo and enable Pages there.

```bash
# 1. Create a new public repo on github.com (UI):
#    Repository name: cleanr-legal
#    Visibility:      Public
#    Don't initialize with README/.gitignore/license — we already have files.

# 2. Push only the contents of legal/ to that repo:
cd legal
git init -b main
git add .
git commit -m "Initial Cleanr legal pages"
git remote add origin git@github.com:Marujinho/cleanr-legal.git
git push -u origin main

# 3. On github.com → Marujinho/cleanr-legal → Settings → Pages:
#    Source:  Deploy from a branch
#    Branch:  main / (root)
#    Click Save. URL becomes https://marujinho.github.io/cleanr-legal/
#    First publish takes ~1 minute.
```

After Pages is live, paste these URLs into App Store Connect:

| ASC field            | URL                                                       |
| -------------------- | --------------------------------------------------------- |
| Privacy Policy URL   | `https://marujinho.github.io/cleanr-legal/privacy.html`   |
| Support URL          | `https://marujinho.github.io/cleanr-legal/support.html`   |
| Marketing URL (opt.) | `https://marujinho.github.io/cleanr-legal/`               |

## Updating the pages later

Edit the HTML files inside `mobile/`'s parent repo (`legal/`), copy them into
the public `cleanr-legal` repo, push. GitHub Pages redeploys automatically.

If/when you add a real marketing site, you can move these pages there and
update the URLs in App Store Connect at any time without resubmitting the
binary (URLs are listing-level metadata, not version-level).

## Last review

- 2026-05-14 — initial drop, content reviewed against Apple App Review
  Guidelines 5.1 (Privacy), App Privacy questionnaire fields used by the
  current Cleanr 1.0.x build (AdMob banner, RevenueCat for IAP, no analytics,
  no remote photo storage). Update `Last updated:` in `privacy.html` whenever
  the data practices change.

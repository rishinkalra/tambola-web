# Tambola Night website

Home, help and privacy pages for **Tambola Night: Family Housie**, served by GitHub Pages from `docs/`
at https://tambola.rishinkalra.com/ (the same way as broadside-web and silentdepths-web). Plain HTML and CSS, no build step, no analytics.

- `docs/app-ads.txt` is Google AdMob's file for publisher pub-4832012928148578. AdMob reads it from the developer website in the store listings.
- `docs/privacy/` is the privacy policy linked from both stores. Update its date when it changes.
- `docs/support/` is the App Store support URL. Its wording follows the app's own labels.
- Colours follow the app's printed-ticket look (`lib/ui/theme.dart` in the app repo). Never say "free" in store-facing words.
- When the game reaches the stores, replace the "Coming soon" line on the home page with store buttons.

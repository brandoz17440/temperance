# Temperance

*Nothing in excess.* A calorie and kilojoule journal that runs as a web app on iPhone.

## Features

- **Setup calculator.** Daily maintenance from the National Academies (2023) *Dietary Reference Intakes for Energy* equations (sex, age, height, weight and activity level), with resting energy from Mifflin-St Jeor for reference. Goals from lose 1 kg a week to gain 0.5 kg a week.
- **Saved foods.** Store a food per serving or per 100 g, in kcal or kJ (enter Australian labels as printed). Foods sort by most recent use.
- **Quick add** for one-off entries.
- **Progress ring** that fills through the day and shows an ember overflow arc past your target.
- **Journal.** Month calendar with a mini ring for each logged day. Tap a day to see what you ate and how it compared with that day's target.
- **Weight log** with a trend chart. After two weeks of logs and weigh-ins, the app calculates your real maintenance from your own intake and weight trend, and offers it as your new target.
- **kcal / kJ toggle** in Settings.
- **Backup.** Export to a JSON file (share sheet on iPhone) and import to restore.
- **Offline.** A service worker caches the app after the first visit.
- A daily line from Stoic, Taoist, biblical and Nietzschean texts, each checked against a public-domain translation. Tap it for the next one.

## Put it on GitHub Pages

1. Create a new **public** repository on GitHub, e.g. `temperance`. (GitHub Pages on a free account needs a public repo. The repo holds only code; your data never leaves your phone.)
2. **Add file → Upload files**, and upload these seven files to the root of the repo:
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`
   (`README.md` and `icon.svg` are optional.)
3. **Settings → Pages.** Under *Build and deployment*, set Source to **Deploy from a branch**, Branch **main**, folder **/ (root)**, then **Save**.
4. Wait a minute, then open `https://<your-username>.github.io/temperance/` in **Safari** on your iPhone.
5. Tap **Share → Add to Home Screen**. Open it from the home-screen icon from then on.

## Updating the app later

Change the files in the repo, then bump the cache name at the top of `sw.js` (e.g. `temperance-v1.0.1`). The app picks up the new version the next time it opens with a connection.

## Your data

Everything lives in the app's local storage on your phone. Nothing goes to GitHub or anywhere else. Use **Settings → Backup → Export** now and then, and keep the file in iCloud Drive or similar. Deleting the home-screen app deletes its data.

## Sources

- National Academies of Sciences, Engineering, and Medicine (2023). *Dietary Reference Intakes for Energy*, Table S-1. https://nap.nationalacademies.org/read/26818/chapter/2
- Health Canada. Equations to estimate energy requirement. https://www.canada.ca/en/health-canada/services/food-nutrition/healthy-eating/dietary-reference-intakes/tables/equations-estimate-energy-requirement.html
- Frankenfield D, Roth-Yousey L, Compher C (2005). Comparison of predictive equations for resting metabolic rate in healthy nonobese and obese adults: a systematic review. *J Am Diet Assoc* 105(5):775–789. https://doi.org/10.1016/j.jada.2005.02.005
- Hall KD (2008). What is the required energy deficit per unit weight loss? *Int J Obes* 32:573–576. https://pubmed.ncbi.nlm.nih.gov/17848938/
- Thomas DM et al. (2013). Can a weight loss of one pound a week be achieved with a 3500-kcal deficit? Commentary on a commonly accepted rule. *Int J Obes* 37:1611–1613. https://pmc.ncbi.nlm.nih.gov/articles/PMC4024447/
- NHMRC Nutrient Reference Values: Dietary energy. https://www.eatforhealth.gov.au/nutrient-reference-values/nutrients/dietary-energy

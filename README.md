# Excursion picker

A shared page for four of us to rank MSC Fantasia shore excursions, compare picks per couple, and plan the week.

- Hosted on GitHub Pages; data lives in the `excursionpicker` Firebase project (Firestore).
- `seed.json` loads the starting excursions once, the first time the page is opened against an empty database.
- `firestore.rules` is the copy of the rules to paste into Firebase console > Firestore > Rules.

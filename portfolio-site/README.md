# Clement Joubert portfolio

Static site, no build step. Open `index.html` or deploy the folder as-is to Vercel.

- `index.html`, `styles.css`: main page
- `demos/`: three in-browser project demos (SQL lab, ETL pipeline, retail price explorer)
- `data/`: seed SQL for the SQL lab and the scraped retail snapshot
- `vendor/`: sql.js and Chart.js, kept locally so the demos don't depend on a CDN
- `fonts/`: Schibsted Grotesk and JetBrains Mono (SIL Open Font License)

To test locally: `python -m http.server` in this folder, then open http://localhost:8000.
(The demos fetch their data files, so opening index.html straight from disk won't load them.)

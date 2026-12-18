# Mess Food Saver (static site + optional AI function)

## Open it locally
- Quickest: double-click `index.html` (everything works except the optional Claude AI call, which falls back to the built-in rule engine).
- Or run a local server: `python3 -m http.server 8000` and open http://localhost:8000

## Deploy to Vercel
Vercel's dashboard does not accept zip uploads, so use one of these:

**A) Vercel CLI (2 minutes)**
1. Unzip this folder and open a terminal inside it.
2. `npm i -g vercel` then `vercel` (log in, accept the defaults, framework = "Other"). Use `vercel --prod` for the final URL.

**B) GitHub**
1. Create a GitHub repo and push the contents of this folder.
2. On vercel.com choose Add New > Project > import the repo > Deploy (no build settings needed).

## Turn on the AI (optional)
Vercel > Project > Settings > Environment Variables:
- `ANTHROPIC_API_KEY` = your key (required for AI)
- `ANTHROPIC_MODEL` = optional override (default `claude-sonnet-5-5`)
Then redeploy. Without a key the site still works: the badge shows "Rule engine".
Note: `/api/predict` is a public endpoint; set a spend limit on your key and remove the key after the event.

## Files
- `index.html`, `css/styles.css`, `js/engine.js` (prediction, quantities, CSV, messages), `js/app.js` (UI + charts)
- `api/predict.js` serverless AI call, `vercel.json`, `data/sample_data.csv`

# SCOPSim Daily

### ▶ [Read today's brief](https://punch-k.github.io/scopsim-daily/)

One supply chain news brief every morning: a TL;DR, the lead story (what happened, why it matters, what to watch), the other key stories, shipping and cost signals, and a takeaway linked to a SCOPSim concept.

## How it works
- `.github/workflows/daily.yml` runs every day at 11:07 UTC (and on demand from the Actions tab).
- `daily_brief.py` reads 12 trade-press feeds, picks the day's stories, writes the brief and renders the static site into `docs/` (served by GitHub Pages).
- **Writer:** Gemini, when a `GEMINI_API_KEY` repo secret exists (one request a day fits the free tier). Without a key, or if Gemini fails, it publishes a plain headline digest so no day is skipped.
- Briefs are written only from each outlet's headline and feed summary, and every story links to the original article.
- Each day's raw brief is saved in `data/YYYY-MM-DD.json`; pages are re-rendered from it on every run.

Run locally: `python daily_brief.py` (without `GEMINI_API_KEY` it produces the headline digest).

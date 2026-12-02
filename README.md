# Options Ideas

Mark's daily options research, built with Jekyll for GitHub Pages. Each trading day gets one page with the ranked screen, the earnings plays and the day's calendar. The weekly pages from before daily posting stay in `_weeks/`. The site also lists every idea by ticker and by strategy, and has a search.

Research only, not financial advice. Premiums are model estimates, not live quotes.

## Add a day

1. Copy `_templates/new-day.md` into `_days/`.
2. Name it for the trading day, for example `2026-12-02.md`. The file name becomes the web address (`/days/2026-12-02/`).
3. Fill in the front matter and notes, then commit.

The home page, the Archive, the Tickers and Strategies indexes and the search all update from the new file, newest first. Nothing else needs editing.

## Add a week (older format)

1. Copy `_templates/new-week.md` into `_weeks/`.
2. Name it for the Monday the week starts, for example `2026-12-07.md`. The file name becomes the web address (`/weeks/2026-12-07/`).
3. Fill in the front matter: one block under `ideas` for each setup or earnings play, the `screened_out` list and the `events` calendar. Write the notes below the front matter in Markdown.
4. Commit and push. GitHub Pages rebuilds the site in a minute or two.

The home page, the Archive, the Tickers and Strategies indexes and the search all update from the new file. Nothing else needs editing.

### Idea fields

| Field | What it holds |
|---|---|
| `kind` | `screen` for the day's or week's setups, `earnings` for earnings plays |
| `rank` | Its rank within that list |
| `ticker`, `company` | The symbol and the company or fund name |
| `strategy` | The structure, spelled as in `_data/strategies.yml`, for example "Iron condor" |
| `bias` | Bullish, Bearish, Neutral or Big move |
| `legs`, `expiry` | The strikes in words, and the expiry |
| `est_price` | Estimated debit or credit per share |
| `max_loss`, `max_gain`, `breakeven` | Per contract unless the line says otherwise |
| `reward_risk` | Screen ideas |
| `catalyst`, `thesis` | What happens inside the expiry, and why the setup pays |
| `target`, `stop`, `time_stop` | Screen exit rules |
| `reports`, `implied_move`, `past_move`, `win_rate`, `ev`, `plan` | Earnings plays |
| `vol_note`, `watch`, `verdict` | Optional notes and a label like "Pass" |

A new strategy name gets its own section on the Strategies page automatically. Add a one-line description for it in `_data/strategies.yml` if you want one.

## Run it on your computer

```
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000/option-ideas/.

## Turn on GitHub Pages

Settings, then Pages, then deploy from the `main` branch and the `/ (root)` folder. On a free GitHub account the repository has to be public for Pages to work.

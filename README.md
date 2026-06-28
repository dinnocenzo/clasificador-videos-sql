# Clasificador de rendimiento de videos — SQL + CASE WHEN

An interactive SQL project that classifies 12 videos into four performance tiers using a 2×2 matrix of **reach (views)** and **engagement (likes per 100 views)**. The whole classifier is a single `CASE WHEN` expression, built up layer by layer in a live in-browser SQL console.

Built as part of a self-directed data science track (Phase 1, Week 1: SQL expressions & conditional logic).

## Live demo

Once GitHub Pages is enabled:

`https://<your-username>.github.io/clasificador-videos-sql/`

The page is in Spanish and includes a live SQLite console (via WebAssembly) — every query runs and can be edited directly in the browser.

## What it does

Each video is labeled by crossing two thresholds — views ≥ 100,000 (high reach) and engagement ≥ 8% (high engagement):

| | Low engagement | High engagement |
|---|---|---|
| **High views** | 📣 Alcance amplio | ⭐ Estrella |
| **Low views** | 🔧 A revisar | 💎 Joya escondida |

## Skills practiced

- Computed columns (engagement = likes × 100.0 / views), avoiding integer division
- `CASE WHEN` on a single column
- `CASE WHEN` over a calculated expression
- Multi-condition `CASE` using `AND` (the 2×2 logic)
- Wrapping a `CASE` in a subquery + `GROUP BY` to summarize counts

## Key findings

- **TikTok holds both ⭐ Estrellas** (Apps ocultas, Atajos de teclado): high reach *and* high engagement.
- **4 💎 Joyas escondidas** (fitness and lo-fi shorts) engage strongly but barely get seen — the clearest growth opportunity: content that resonates but lacks distribution.
- **High raw views ≠ best content.** TikTok's "iPhone trucos" and YouTube's "SQL desde cero" land in 📣 Alcance amplio: lots of views, engagement just under the bar.
- The 4 categories split evenly (4 / 4 / 2 / 2), which makes the portfolio of videos easy to act on rather than judging by a single metric.

## Tech

- Plain HTML / CSS / JavaScript — single file (`index.html`), no build step.
- [sql.js 1.12.0](https://github.com/sql-js/sql.js) (SQLite via WebAssembly), loaded from CDN.
- Fonts: Bricolage Grotesque, Inter, JetBrains Mono.

## Run locally

Open `index.html` in any modern browser (needs internet the first time to load the SQL engine and fonts).

## License

MIT — see [LICENSE](LICENSE).

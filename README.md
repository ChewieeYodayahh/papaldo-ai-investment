<p align="center">
  <img src="docs/images/banner.png" alt="Papaldo Ka, a practice stock market for Filipinos" width="100%">
</p>

<p align="center"><strong>Learn how investing works with $100,000 in practice money and real US market prices.</strong></p>

<p align="center">
  <img alt="Next.js: 15" src="https://img.shields.io/badge/Next.js-15-0b0b0b?style=flat-square">
  <img alt="TypeScript: strict" src="https://img.shields.io/badge/TypeScript-strict-3178c6?style=flat-square">
  <img alt="Supabase: Postgres + RLS" src="https://img.shields.io/badge/Supabase-Postgres%20+%20RLS-3ecf8e?style=flat-square">
  <a href="https://github.com/ChewieeYodayahh/papaldo-ai-investment/actions/workflows/ci.yml"><img alt="CI status" src="https://img.shields.io/github/actions/workflow/status/ChewieeYodayahh/papaldo-ai-investment/ci.yml?style=flat-square&label=CI"></a>
  <a href="LICENSE"><img alt="license: MIT" src="https://img.shields.io/badge/license-MIT-9ef06b?style=flat-square"></a>
</p>

<p align="center">
  <a href="https://papaldo-ka.vercel.app">Open the app</a> &nbsp;|&nbsp; <a href="#how-it-works">How it works</a> &nbsp;|&nbsp; <a href="#quick-start">Quick start</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#documentation">Docs</a>
</p>

> [!IMPORTANT]
> Papaldo is for practice only. No real money moves, no order reaches a broker, and nothing in it is investment advice.

You answer six questions, get a risk level, and see the funds and companies that suit it. Then you buy and sell at real prices with money that isn't real, and learn from what happens.

## What it looks like

| Find your risk level | Practice an order |
|---|---|
| ![Quiz result showing a Moderate investor and suggested holdings](public/landing/shots/quiz-laptop.webp) | ![Order confirmation showing the cost and the cash left after](public/landing/shots/trade-laptop.webp) |
| **See the whole market** | **Learn one lesson at a time** |
| ![Heatmap of companies sized by value and colored by the day's move](public/landing/shots/markets-laptop.webp) | ![Tutorial Mode explaining the Cost of Waiting tool](public/landing/shots/learn-laptop.webp) |

**It works on a phone too, with nothing to install.**

| Dashboard | Orders | Lessons |
|---|---|---|
| ![Dashboard on a phone](public/landing/shots/dashboard-phone.webp) | ![Practice order on a phone](public/landing/shots/trade-phone.webp) | ![Lesson on a phone](public/landing/shots/learn-phone.webp) |

## What you can do

- **Risk quiz:** six questions with three choices each. You can retake it, and earlier results are kept.
- **Practice portfolio:** 70 US companies and funds across twelve sectors. No borrowing and no short selling.
- **Markets:** prices, a sector heatmap, and fifteen years of the PSEi compared with New York.
- **Money tools:** cost of waiting, dollar-cost averaging, purchasing power, budget, savings and returns.
- **Community:** public profiles, friends and a blog.
- **Pesos or dollars:** switch the display at any time.

## How it works

```mermaid
flowchart LR
  A[Six questions] --> B[Risk level]
  B --> C[Suggested holdings]
  C --> D[Practice orders]
  E[Alpaca and Finnhub prices] --> D
  D --> F[(Supabase)]
  F --> G[Dashboard and lessons]
```

The browser never talks to the database or a price service directly. It calls the app's own API routes, and database rules limit each person to their own rows.

## Quick start

You need Node.js and a [Supabase](https://supabase.com) project.

```bash
git clone https://github.com/ChewieeYodayahh/papaldo-ai-investment
cd papaldo-ai-investment
npm install
cp .env.example .env.local
npm run dev
```

Fill in `.env.local`, then open <http://localhost:3001>. `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` are required. The other keys turn on live prices, news, peso display and profile pictures. The database schema is in `supabase/migrations`.

| Command | What it does |
|---|---|
| `npm run dev` | Starts the app on port 3001 |
| `npm test` | Runs the unit tests |
| `npm run lint` | Checks code style |
| `npm run typecheck` | Checks types |
| `npm run build` | Makes a production build |

## Project structure

```
src/app/<route>/page.tsx      one thin page per route
src/app/api/                  the app's API routes
src/app/features/<feature>/   each feature's logic, components and pages
src/app/core/services/        connections to outside services
supabase/migrations/          database schema
python/                       weekly market data jobs
```

## FAQ

**Is any real money involved?** No. You start with $100,000 in practice money. There is nothing to deposit or withdraw.

**Are the prices real?** Yes, for US stocks and funds. They come from Alpaca and Finnhub.

**Can I trade Philippine stocks?** No. You can compare the PSEi with US indexes, but not trade it.

**How is my risk level decided?** By a fixed score from your six answers, not by AI. The topics follow Manulife's Client Suitability Assessment, in Papaldo's own plain wording.

**Is Papaldo a Manulife product?** No. It is a personal project.

## Documentation

- [Domain terms and architecture rules](CONTEXT.md)
- [Every outside service, and why it is used](EXTERNAL_SERVICES.md)
- [Requirements](REQUIREMENTS.md)
- [Build log](PROGRESS.md)

## License

[MIT](LICENSE). Built by [David Jamandre](https://davidjamandre.vercel.app).

# FundLens

An explorer for Indian mutual funds. Search 38,000+ schemes, see NAV history and returns, backtest a SIP, and ask an AI assistant questions about a fund.

**Live:** https://fundlens-in.netlify.app

> Educational project. Nothing here is investment advice, and past returns don't guarantee future returns.

## Features

- **Fund search:** server-rendered search across every scheme in AMFI's NAV data.
- **Fund pages:**
  - latest NAV and key facts;
  - 1, 3 and 5 year returns and returns since the data starts (CAGR);
  - an interactive NAV chart (6M, 1Y, 3Y, 5Y, MAX).
- **SIP calculator:** backtests a monthly SIP over 1–10 years on real NAVs and shows the amount invested, current value and XIRR.
- **AI fund assistant:**
  - answers questions about one fund, streaming the reply;
  - uses only a fact sheet calculated from real NAV data (returns, calendar-year returns, largest fall);
  - calls a tool for returns between specific dates;
  - never gives buy or sell advice.
- **Accessible:** keyboard friendly, screen reader labels, and automated axe checks in the E2E tests.

## Tech stack

| Area | Tools |
| --- | --- |
| Framework | React 19, Next.js 16 (App Router, Cache Components), TypeScript |
| UI | Tailwind CSS v4, shadcn/ui (Base UI), Recharts |
| AI | Vercel AI SDK, Google Gemini |
| Validation | Zod |
| Testing | Vitest, Playwright, axe-core |
| CI and hosting | GitHub Actions, Netlify |
| Data | [mfapi.in](https://www.mfapi.in/) (AMFI NAV data) |

## How rendering works

Most of the app is plain React. Next.js handles the data fetching, rendering and caching:

| Page | Strategy |
| --- | --- |
| Home | Static, with popular funds fetched at build time |
| `/funds?q=` (search) | Server-rendered on each request, streamed with `Suspense` |
| `/funds/[code]`, popular funds | Pre-rendered at build time (SSG via `generateStaticParams`) |
| `/funds/[code]`, any other fund | Rendered on first visit, then cached and refreshed daily (`"use cache"` + `cacheLife("days")`) |
| `/api/chat` | Route handler that streams the AI answer |

The chart, SIP calculator and chat are client components. The finance maths runs in the browser from the NAV history the server sends once.

## Project structure

```
src/
  app/
    page.tsx                 Home page
    funds/page.tsx           Search results
    funds/[code]/page.tsx    Fund page (SSG + cached on demand)
    funds/error.tsx          Error boundary with retry
    api/chat/route.ts        AI assistant endpoint
  components/funds/          Chart, SIP calculator, returns, chat, search form
  lib/
    funds/api.ts             mfapi.in client with caching
    funds/parse.ts           Turns the API response into typed data
    funds/returns.ts         CAGR, XIRR, SIP backtest, calendar-year returns, max drawdown
    funds/series.ts          Chart ranges and downsampling
    ai/                      Model config, fund fact sheet, rate limiter
e2e/
  fundlens.spec.ts           Playwright tests
  mock-mf-api.mjs            Mock mfapi.in server used by the E2E tests
```

## Getting started

You need Node.js 22 and pnpm.

```bash
pnpm install
pnpm dev
```

Open http://localhost:3000.

### Environment variables

Create a `.env.local` file in the project root. Everything is optional: without a Gemini key the app works and simply hides the AI assistant.

| Variable | Purpose | Default |
| --- | --- | --- |
| `GOOGLE_GENERATIVE_AI_API_KEY` | Turns on the AI assistant. Get a free key from [Google AI Studio](https://aistudio.google.com/apikey). | not set (assistant hidden) |
| `GEMINI_MODEL` | Gemini model to use | `gemini-3.5-flash` |
| `MF_API_BASE_URL` | Base URL of the fund data API (the E2E tests point this at the mock) | `https://api.mfapi.in/mf` |

Never commit `.env.local`; it is already in `.gitignore`.

## Scripts

| Command | What it does |
| --- | --- |
| `pnpm dev` | Start the dev server |
| `pnpm build` / `pnpm start` | Production build and server |
| `pnpm lint` | ESLint |
| `pnpm test` | Unit tests (Vitest) |
| `pnpm test:e2e` | E2E tests (Playwright) on desktop and mobile |

Before the first E2E run, install the browsers:

```bash
pnpm exec playwright install --with-deps chromium
```

## Testing

- **Unit tests (Vitest):** 35 tests for parsing and the finance maths, such as CAGR, XIRR, SIP backtests, month-end date handling and chart ranges.
- **E2E tests (Playwright):** 24 tests on desktop and a Pixel 7 viewport, covering:
  - search, fund pages, chart ranges and the SIP calculator;
  - invalid input, young funds and unknown funds;
  - axe accessibility checks on every page.

  The tests run against a local mock of mfapi.in (`e2e/mock-mf-api.mjs`), so they are fast and don't depend on the real API.
- **CI:** GitHub Actions runs lint, unit tests and E2E tests on every push to `main` and on every pull request. The Playwright report is uploaded when a test fails.

## AI assistant safeguards

- **Grounded answers:** the model gets a fact sheet built from real NAV data and is told to answer only from it.
- **No advice:** it never recommends buying, selling or holding.
- **Request validation:** questions are limited to 500 characters, and only the last 10 messages are sent to the model.
- **Rate limiting:** 8 questions a minute and 60 a day per visitor. This is in memory, so it is per server instance; a production app would use Redis.
- **No key, no assistant:** if no API key is set, the endpoint returns 503 and the UI hides the chat.

## Data source

NAV data comes from [mfapi.in](https://www.mfapi.in/), a free API over AMFI's published NAVs. It isn't affiliated with this project, and the data may be delayed or incomplete.

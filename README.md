# iofund-iq

An AI layer over an [I/O Investment Fund](https://io-fund.com) subscription: chat over the fund's research, automatic ingestion of new trades and articles, portfolio analysis & comparison.

![Fund overview](assets/home-screen.png)

## What it does

- **Chat.** Ask "what's the view on optical networking?" or "why did they close NVDA?" The agent searches distilled article summaries, the live trade log, and real-time quotes, then answers with sources. Pick Sonnet or Opus per message; stop a response mid-stream and your message returns to the composer; search past conversations from the sidebar.
- **Ingests trades.** A cron polls the fund's trade-alert API and upserts them into Postgres (1,300+ indexed). Each trade updates a live positions snapshot.
- **Distills articles.** A daily cron summarizes each new paywalled article with Sonnet 4.6. Since late September 2026 the fund's member API no longer returns article bodies, so new articles are read through the operator's logged-in browser and added by hand.
- **Portfolio gap analysis.** Connect a Robinhood account (official Agentic Trading MCP, per-user OAuth, read-only) or paste a brokerage screenshot, and see where your holdings sit against the fund's, by theme. Weights are computed from live Yahoo Finance prices.
- **Weekly digest.** A Friday cron summarizes the week's trades and articles with Opus 4.8, and updates the thesis doc on main when new activity contradicts it. Emailed via Resend.
- **MCP service.** Outside agents and apps can plug into the same capabilities through a key-authenticated MCP endpoint at `/api/mcp`: the fund book, trade log, digests, article search, gap analysis, live quotes. Read-only by construction, and fund content is gated on the key holder's own subscription. Setup and tool list in `chat/README.md`.

![Assistant chat](assets/chat-dark.png)

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                   The user's I/O Fund subscription              │
│      (io-fund.com/api/v1 · Firebase bearer token, read-only)    │
└────────────────────────────┬────────────────────────────────────┘
                             │  polls
                             ▼
       ┌──────────────────────────────────────────────────┐
       │   GitHub Actions crons (scripts/*.py)            │
       │   • poll-trades.yml       · */30 weekdays        │
       │   • discover-articles.yml · 0 14 * * *           │
       │   • ingest-portfolio.yml  · 30 14 * * *          │
       │   • weekly-digest.yml     · 0 21 * * 5           │
       └────────┬─────────────────────────────┬───────────┘
                │                             │
                ▼                             ▼
       ┌────────────────┐         ┌──────────────────────────┐
       │  Neon Postgres │◀────────│  AI Gateway (Sonnet 4.6) │
       │  • trades      │  body    │     distills article     │
       │  • articles    │         └──────────────────────────┘
       │    + body+FTS  │
       │  • positions   │
       │  • iof_creds   │
       └────────┬───────┘
                │
                ▼
       ┌──────────────────────────────────────────────────┐
       │   Next.js 16 chat app  (Vercel)                  │
       │   • Neon Auth (Google + email/password)          │
       │   • AI SDK v6 streamText + 5-step tool loop      │
       │     (Sonnet 4.6 default · Opus 4.8 selectable)   │
       │   • Tools: read_doc · query_trades ·             │
       │     search_articles · read_article · get_quotes ·│
       │     analyze_portfolio_gap · get_my_portfolio ·   │
       │     get_my_realized_pnl                          │
       │   • Sources block from tool-call trace           │
       │   • MCP service at /api/mcp                      │
       │     (API keys · 11 read-only tools)              │
       └──────────────────────────────────────────────────┘
                     ▲                  ▲
                     │                  │
                   User          external agents
                                 (MCP clients)
```

## Quick start

```bash
cd chat
pnpm install
npx vercel link
npx vercel env pull .env.local --environment=production
pnpm dev
```

Open the URL the dev server prints, sign in, connect your I/O Fund account at `/onboarding/connect-iof`, and start chatting.

Tests: `pnpm test` (TypeScript suites) and `cd scripts && python -m pytest` (Python ingest logic). The cron workflows need `IO_FUND_USERNAME`, `IO_FUND_PASSWORD`, `DATABASE_URL`, and `AI_GATEWAY_API_KEY` as GitHub secrets.

## Credit

I/O Fund's research, trade ideas, and framework material belong to the firm and its team. This project helps a subscriber get more out of an existing subscription. It doesn't redistribute paid content.

# The Strike Line MVP Trading Journal — v1.0.2

Trading journal + market calendar for The Strike Line audience. Single-file, local-first
(localStorage, no account), mobile-first PWA. Separate from PopMash Games.

## ⚠️ Name warning
**"Strike Journal" is taken** — strikejournal.com is a live trading-journal product
(free + $9.99/mo Pro, launched July 2026). Do not use that exact name.
Display name (Gregory, Dec 24, 2026): **The Strike Line MVP Trading Journal** (short name: Strike Line Journal).
Alternatives if wanted: StrikeLedger, Gamma Journal, StrikeLine Ledger, Wall & Flip Journal.
Domain/trademark checks still needed before public launch.

## Features
- Trade log: add/edit/delete — date, ticker, type (long call/put, shares, futures, forex, perp),
  strike, expiry, entry/exit, size, fees, auto P&L (options ×100) + manual override,
  setup tags (gamma pin, wall rejection, auction fade, breakout, scalp, swing, custom),
  notes/lessons, screenshot note, WIN/LOSS auto-tag, setup/ticker filters.
- Calendar heatmap: green/red days by P&L, event dots, tap day → trades, day P&L,
  gamma levels (call wall / put wall / flip), day notes.
- Stats: total P&L, win rate, avg win/loss, expectancy, profit factor, best/worst day,
  equity curve (SVG), P&L by setup / ticker / weekday, journaling streak, weekend review prompt.
- Economic calendar 2026–2027: FOMC decisions, CPI, jobs, monthly OPEX, NYSE holidays,
  early closes, Treasury auction note. Upcoming-events list.
- CSV export + tolerant CSV import (header-name matching). Demo data button (labelled, one-tap clear).
- Free vs Pro pricing section: Free $0 / Pro $12/mo planned, waitlist mailto (no fake checkout),
  advanced-analytics locked teaser.
- Settings: USD/CAD display currency (currencies never summed), optional account size.
- **Broker connect (🔌 Broker tab):** Alpaca available now — user-supplied API key+secret,
  paper/live toggle, read-only fill import (`/v2/account` + `/v2/account/activities?activity_types=FILL`,
  paginated to 500), OCC option-symbol parsing, preview + dedupe by broker activity/order ID,
  confirm before adding, auto-check-on-open prompt (never silent-add). Fills import as legs.
  Wealthsimple = **no public API** (labelled honestly, CSV/email route). Questrade (OAuth),
  Tradier (full-access token), tastytrade (OAuth), Schwab (approved app + 7-day re-login),
  IBKR (local Client Portal Gateway) = coming soon, never faked.
- **Email sync:** paste trade-confirmation text (Wealthsimple/Questrade/IBKR/Schwab/TD styles)
  → on-device parser (ticker, buy/sell, qty, price, date, option strike/expiry) → preview/dedupe/confirm.
  Gmail auto-sync scaffold: Google Identity Services, `gmail.readonly` scope, search + parse +
  preview; **inactive until `GOOGLE_CLIENT_ID` is set** (shows "coming soon", never fakes connected).
- **Security model:** broker keys session-only by default (sessionStorage), remember-on-device is
  explicit opt-in with warning, keys sent only to the broker API, never logged/analytics,
  Disconnect wipes session + remembered keys. Gmail token memory-only, disconnect revokes + wipes.
  App never places orders; users told to use paper/read-only keys, never withdrawal permission.
- CSV fallback with guided Wealthsimple (Profile → Documents → Generate document → Custom
  activity statement → Download CSV, web only, ~1,000 activities/file) + Questrade steps in-app.

## Activating Gmail sync (Gregory, ~10 min, free)
1. console.cloud.google.com → create/select project → APIs & Services → enable **Gmail API**.
2. OAuth consent screen: External, app name "The Strike Line MVP Trading Journal",
   scope `.../auth/gmail.readonly`; add yourself as test user (or publish for public use).
3. Credentials → Create OAuth client ID → **Web application** → Authorized JavaScript origins:
   the deployed origin (e.g. `https://strike-line-journal.pages.dev`) + `http://localhost:8791` for testing.
4. Copy the Client ID into `GOOGLE_CLIENT_ID=''` in index.html (Broker section) and redeploy.
   Client ID is public/safe to ship; there is no client secret in this flow.
- Onboarding tour, install prompt, Support & Feedback (mailto gregorykarras7@gmail.com),
  GoatCounter (cribclash account) + `?src=` first-touch tagging (`/src/strikejournal/<src>`).

## Economic calendar sources (verified Dec 24, 2026)
- FOMC: federalreserve.gov/monetarypolicy/fomccalendars.htm (note: Oct 26–27, 2027 is a
  strategy meeting with no rate decision; no Dec 2027 meeting on current calendar).
- CPI: bls.gov/schedule/news_release/cpi.htm + FRED release calendar (2026 full year;
  Dec 2026 CPI releases 2027-01-13). 2027 CPI dates beyond January not yet embedded.
- Jobs: bls.gov/schedule/news_release/empsit.htm (Dec 2026 jobs releases 2027-01-08;
  Apr 3, 2026 jobs release falls on Good Friday market closure).
- OPEX: third Friday, Thursday when Friday is a holiday (Jun 18, 2026; Jun 17, 2027) —
  Cboe/OCC calendars via daystoexpiry.com / stocknear.com.
- NYSE holidays/early closes: nyse.com/trade/hours-calendars + corroborating calendars.
  Early closes: 2026-11-27, 2026-12-24, 2027-11-26 only. Dec 24, 2027 is a full closure.
- Treasury auctions: recurring note only (10Y/30Y usually 1:01 p.m. ET) — exact auction
  dates not embedded; users directed to TreasuryDirect.

## Tests
- `node --check`: all 3 inline scripts + sw.js pass.
- Headless logic suite (26 assertions, all pass): options/shares P&L, override, stats
  (total/win rate/expectancy/profit factor/avg win-loss/best-worst day), calendar
  aggregation, group-by-setup, event lookups (FOMC/holiday/half-day/OPEX exception),
  CSV roundtrip incl. quoted notes, tolerant-header import.
- Broker/email suite (Dec 24, 2026): full DOM-stub regression + new logic = **105 assertions,
  all pass** — Alpaca mock FILL mapping (OCC call/put, shares, DIV excluded, buy-entry/sell-exit),
  dedupe (fresh/dupe/within-batch), email parser on 7 invented confirmation samples
  (Wealthsimple call/shares, IBKR BOT/SLD, Questrade, Schwab put, TD CAD), multi-line, garbage→none,
  Gmail scaffold honesty (empty client ID → "coming soon"), v1.0.0 at the time.
  Local HTTP serve check: index 200.
- Not tested: real Alpaca keys (none available — live fetch/CORS unproven in-browser; Alpaca
  documents CORS allowed for Trading API, app detects TypeError and falls back honestly),
  real Gmail OAuth (needs Gregory's client ID), real-phone rendering/tap feel, install prompt,
  iOS Safari, GoatCounter hits.

## Preview
Open `index.html` in a browser (or serve the folder: `python3 -m http.server` then visit
localhost). Tap "See demo data" to preview populated. Note: service worker + install need
HTTPS or localhost; plain file:// still runs the journal.

## Deployment next steps (not done yet — Gregory eyeballs first)
1. Pick final name (see warning) + check domain availability.
2. Create GitHub repo (browser, Gregory signed in — connector cannot create repos),
   push index.html, manifest.json, sw.js, icon.svg, og-card.svg, README.md (one batched push).
3. Cloudflare Pages project (e.g. `strikelinejournal`) connected to repo, branch main,
   no build command, output `/` → clean pages.dev link.
4. Add slug to GoatCounter stats pipeline + App Analytics dashboard if desired.
5. Polar account (Gregory: identity/payout verification) → Pro checkout wiring; never share secret keys in chat.
6. Promote: Strike Line Shorts/Daily Zones descriptions + pinned comments with `?src=youtube`.

## v1.0.1 — Dec 24, 2026

- Calendar day detail: every trade now shows a labelled **Strike price / Entry / Exit / P&L** section (strike shown for options, `—` when not applicable or not entered).

## v1.0.2 — Dec 24, 2026

- Interactive equity curve: tap / hover / drag shows a crosshair + tooltip (date, cumulative P&L, trade P&L); axis labels **P&L** (Y) and **Date** (X); arrow keys work too.

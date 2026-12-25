## v1.6.9 — How-to video USD/CAD bullet removed (Dec 25, 2026)
Removed the late-appearing "USD + CAD kept separate" bullet from the final slide of the welcome how-to video (it popped in at ~2:47 after the earlier trim) and the matching written lines in Preferences/Help. Final slide now ends Install / Share / Export CSV / Support + Feedback. Video re-embedded as how-to-video.js.

## v1.6.8 — How-to video trim (Dec 25, 2026)
Removed the "Canadian and US dollars are never mixed" line and the
"USD + CAD kept separate" bullet from the welcome how-to video
(174.5s). Everything else unchanged.

## v1.6.7 — Donate button, Strike Line email (Dec 24, 2026)
Small ❤️ Donate at the very bottom of the page. Tap opens a polite
thank-you popup: thank you for using our app and supporting our
mission for free data; donations help keep this app free; thank you
for considering donating and supporting our app. Donations email
thestrikeline@gmail.com with a Copy email button.

## v1.6.6 — Donate button removed (Dec 24, 2026)
Donate button and popup removed from the journal at Gregory's direction.

## v1.6.5 — Donate button (Dec 24, 2026)
Small ❤️ Donate at the very bottom of the page, almost unnoticeable
unless you're looking for it. Tap opens a thank-you popup: it helps
keep this journal free and supports local families in the developer's
area. Donations email gregorykarras7@gmail.com with a Copy email
button (same style as the PopMash games' Donate).

## v1.6.4 — TradingView chart size slider + full screen (Dec 24, 2026)
📐 Chart size slider under the symbol row blows the TradingView chart up
or shrinks it (55–150% of the default height, choice saved on device).
⛶ Full screen button beside Lock screen fills the whole screen (native
fullscreen, CSS fallback where the browser blocks it) with a ✕ Exit full
screen button on the chart. Help copy updated.

## v1.6.3 — Slogan + social banners add live order flow (Dec 24, 2026)
Slogan updated everywhere (header tagline, meta/OG/Twitter description,
manifest, share text): **Auto trading journal, market calendar and live
order flow**. OG share banner (og-card.svg) now carries the slogan plus
"Buyers vs sellers · Delta · CVD · order book" and "Free · Live order
flow data". New ready-to-upload social banners in `social-banners/`
(X 1500×500, Facebook 1640×924, YouTube 2560×1440) with the same slogan
and order-flow line — uploading them to the live social profiles is a
browser step.

## v1.6.2 — Welcome, video + explanations cover order flow & gamma (Dec 24, 2026)
New stuff added everywhere a new user looks: welcome/intro overlay now
names 🌊 live order flow, 🧲 Gamma map and 🔓 chart lock (copy updated to
3-minute tour); ❓ Help gained plain 🌊 Live order flow and 🧲 Gamma
paragraphs (verdict/Delta/CVD/book/big trades/intervals/keeps-running;
walls/flip/spot/regime/any-ticker/major strikes) and the Charts paragraph
now explains Lock screen; order-flow ℹ️ Explanation gained an Instruments
line; Gamma tab gained its own ℹ️ Explanation collapsible (3 lines, spot,
positive/negative regime, symbols/custom, Auto fetch fallback, major
strikes table). How-to video: two new narrated slides (live order flow,
gamma map) inserted before the closing slide — 177.7s total, British male
narration, re-embedded as how-to-video.js base64 (MD5-matched to
how-to.mp4). Note: the older "Five tabs" slide still says five; the new
slides + Help/welcome cover the sixth (Gamma) tab.

## v1.6.1 — CVD bars spread out, bottom numbers readable (Dec 24, 2026)
Live order-flow footprint/CVD chart now shows only the last 8 bars, spread
across the full width with wide gaps between bars. Delta under each bar is
bigger/bold and the price under it is bigger/brighter, with more room
reserved at the bottom — no more numbers squeezed together on a phone.
CVD gold line, intervals and live feed unchanged.

## v1.6.0 — Gamma map: many more symbols (Dec 24, 2026)
Gamma tab symbol picker expanded beyond QQQ/SPY: Index/ETF (QQQ, SPY, SPX,
NDX, IWM, DIA, RUT, VIX), Big tech (NVDA, TSLA, AAPL, MSFT, AMZN, META,
GOOGL, AMD, AVGO, NFLX), More (GLD, SLV, TLT, USO, XLF, SMH, COIN, MSTR,
PLTR) — plus a Custom ticker box for any other options ticker. Index symbols
use CBOE's underscore feed code (_SPX etc.); adjusted-contract roots are
filtered out of the gamma math. Levels save per symbol on the device (QQQ
also still saves to the Calendar day), switching symbols loads that symbol's
saved levels and clears the strikes table, and the verdict/table name the
symbol. Auto fetch remains CBOE delayed chain, gamma × open interest, with
typed-levels fallback if the feed blocks.

## v1.5.9 — Trades & Filters collapsed by default (Dec 24, 2026)
Journal tab: 📓 Trades & Filters section now starts collapsed (tap to open); hint text follows open/closed state. Nothing removed.

## v1.5.8 — Order flow keeps running 5–10 minutes, Refresh + auto-restart (Dec 24, 2026)
Once started, Live order flow no longer stops when you look around the app
(other tabs) or step out of it: it keeps running while away, then
pauses after 5 or 10 minutes (⏸ Stop after away pills, choice remembered) to save battery/data. Coming back to Charts, returning to the app, or
reopening it restarts the feed by itself (instrument remembered); if the
socket dies while away it also restarts on return. 🔄 Refresh restarts the feed fresh anytime. Tap ⏹ Stop to turn it off
completely — manual stop clears the remembered live state. Explained in the
ℹ️ Explanation collapsible.

## v1.5.7 — Bigger order-flow line chart + numbers (Dec 24, 2026)
Order-book depth line chart is much taller (canvas 200→560) with big bold
numbers: Bids/Asks totals and mid price ~30px, edge prices 26px, thicker
green/red lines; breakdown line above it is 16px. Footprint/CVD chart
also taller (300→440) with bigger CVD, delta and price labels so numbers
are readable on a phone. Same live feed, no data changes.

## v1.5.6 — Order-flow interval selector (Dec 24, 2026)
⏱ Interval pills under the instrument in Live order flow: **10s / 30s / 1m /
3m / 5m / 15m** (1m default, choice remembered on the device). Bars, the
Delta chip label and the stats line follow the picked interval; the canvas
labels e.g. "5m bars". Changing interval mid-feed rebuilds the bars from the
trades recorded since Start live (kept in memory, capped with a CVD base
offset) — the live feed keeps running, CVD total is unchanged, and the
verdict/bar still read the last 60 seconds. Explanation updated (Delta chip
label matches interval; short interval = fast tape, long = bigger picture).

## v1.5.5 — Order-flow Explanation collapsible (Dec 24, 2026)
All explanatory text in Live order flow now lives inside one collapsed
ℹ️ Explanation section at the top of the panel — nothing explanatory sits
outside it; the live panel shows only controls and data. Explanation covers:
green/red meaning, verdict + bar (last 60 seconds), **Delta** (buy volume
minus sell volume; + buyers stronger, − sellers stronger; Delta (1m) and the
number under each bar), **CVD** (Cumulative Volume Delta — delta added up
since Start, gold line; rising = buyers piling in, falling = sellers; price
up + CVD down divergence caution; resets on Start/switch), 1-minute bars,
order book/walls/spread/depth line chart, big-trades tape, and the honest
XYZ100/GOLD/tokenized labels.

## v1.5.4 — Big-trades tape follows instrument switches (Dec 24, 2026)
Fixed big trades not updating when switching instruments in Live order flow. Three causes: (1) the old instrument's tape stayed on screen after a switch (tape array cleared, display not), so it looked frozen; (2) the old socket's close event fired after the new feed started and flipped the panel to stopped, so later switches did nothing — sockets are now generation-guarded and stale messages/closes from the previous instrument are ignored (plus coin/symbol checks on every trade/book update); (3) a fixed ≥$5k threshold rarely triggers on GOLD/tokenized symbols (live sample Dec 24 night: GOLD trades ~$350 max), so the big-trade threshold now scales per instrument — XYZ100/BTC/ETH ≥$5k, SOL/XRP/DOGE ≥$500, GOLD/QQQx/SPYx/PAXG/GLDx ≥$250 — with the heading and a "waiting… biggest so far" line updating on switch so the tape visibly follows the new instrument. Switching while live restarts the feed on the new instrument; switching while stopped clears the stale tape/book/verdict.

## v1.5.3 — Collapsible groups (Dec 24, 2026)
Grouped into collapsible sections: 📈 Live chart and 🌊 Live order flow in Charts; 🧲 Gamma map and 📋 Major strikes table as separate collapsible groups in the Gamma tab. Tap a heading to collapse/open.

## v1.5.2 — Gamma map tab (Dec 24, 2026)
Own collapsible 🧲 Gamma tab: small 3-line chart — 🟢 call wall top, 🟡 gamma flip middle (dashed), 🔴 put wall bottom, dynamic strike prices at both ends, ⚪ spot line tracked separately, positive/negative gamma regime from spot vs flip. Loads saved Calendar gamma levels, editable + Save to today. Auto fetch tries CBOE delayed options chain and calculates walls/flip from gamma × open interest (next 45 days, ±25% of spot); honest fallback to typed morning-brief levels if feed blocks. Small collapsible major-strikes table (top 8 by total OI: call/put OI + volume, net GEX) fills from Auto fetch. Not verified against a paid gamma provider.

## v1.5.1 — Easier order-flow tape (Dec 24, 2026)
Plain verdict on top of Live order flow (🟢 Buyers winning / 🔴 Sellers winning / ⚖️ Even, from last-60-seconds volume), green/red Buyers vs Sellers % bar, Delta (1m) and CVD with ▲/▼ arrows. Big-trades tape labelled big-only (≥$5k) with size bars. Same live feed, updates in real time (throttled 250ms).

## v1.5.0 — Chart screen lock (Dec 24, 2026)
🔓 Lock screen button beside the TradingView chart (in the symbol row): one tap locks the page (no scroll/pull-refresh, Wake Lock where allowed) so dragging moves the chart, not the page; double-tap unlocks; switching tabs unlocks. Short hint line under the button.

## v1.4.9 — Order book breakdown + simple line chart (Dec 24, 2026)
Under the live order book: plain breakdown (bids vs asks total/%, verdict buyers/sellers stacked heavier or balanced, spread, biggest bid/ask walls) plus a simple cumulative-depth line chart (green bids below price, red asks above, gold mid line). Same live feed, redraws in real time (throttled 200ms) from the same book updates as the ladder.

## v1.4.8 — Gold + Nasdaq order flow (Dec 24, 2026)
Live order flow now defaults to Nasdaq-100-style XYZ100 perp, plus GOLD perp (Hyperliquid trade.xyz public WS, real trades/book, 24/7) and Kraken tokenized QQQx/SPYx/PAXG/GLDx. Honest labels: perp/token flow, not CME NQ/COMEX/QQQ full tape (paid). Verified live sockets Dec 24, 2026 evening (XYZ100 ~27,981, GOLD ~3,638.7, Kraken QQQx/PAXG subs accepted).

## v1.4.7 — Live order flow (Dec 24, 2026)
Charts tab: 🌊 Live order flow panel — Kraken public WebSocket (free, no key), BTC/ETH/SOL/XRP/DOGE. 1-minute footprint bars split buy/sell volume with delta, CVD line, order-book ladder, big-trade tape (≥$10k). Connects only on Start, stops when tab hidden. Crypto only: true QQQ/SPY order flow needs paid SIP/CME full tape; free stock feeds are partial, not faked.

# The Strike Line MVP Trading Journal — v1.4.6

Auto trading journal, market calendar and live order flow for The Strike Line audience.
Slogan (Gregory, Dec 24, 2026): **Auto trading journal, market calendar and live order flow** — header tagline, meta description, OG description, manifest description. Single-file, local-first
(localStorage, no account), mobile-first PWA. Separate from PopMash Games.

## ⚠️ Name warning
**"Strike Journal" is taken** — strikejournal.com is a live trading-journal product
(free + $9.99/mo Pro, launched July 2026). Do not use that exact name.
Display name (Gregory, Dec 24, 2026): **The Strike Line MVP Trading Journal** (short name: Strike Line Journal).
Alternatives if wanted: StrikeLedger, Gamma Journal, StrikeLine Ledger, Wall & Flip Journal.
Domain/trademark checks still needed before public launch.

## Features
- **Intro video (v1.4.6):** 137-second captioned feature-tour MP4 with slow slides (~13–18s each) and a British male narrator: five-tabs walkthrough (Journal/Calendar/Charts/Stats/Broker), how to edit a trade (tap trade → Edit → Save, P&L recalculates), and feature showcase (filters/notes/tags, calendar events/gamma, chart placement, stats, paste/CSV/Alpaca, install/share/CSV backup, USD+CAD separate). `how-to.mp4`, embedded lazy-loaded as `how-to-video.js` base64 so it pushes as text; opens in a modal on first visit with Skip / Start journaling; replay any time from ❓ Help → ▶ Watch the 2-minute feature tour. Existing users (already toured) are not forced to watch.
- Trade log: add/edit/delete — date, ticker, type (long call/put, shares, futures, forex, perp),
  strike, expiry, entry/exit, size, fees, auto P&L (options ×100) + manual override,
  setup tags (gamma pin, wall rejection, auction fade, breakout, scalp, swing, custom),
  notes/lessons, screenshot note, WIN/LOSS auto-tag, setup/ticker filters.
- Calendar heatmap: green/red days by P&L, event dots, tap day → trades, day P&L,
  gamma levels (call wall / put wall / flip), day notes.
- Stats: total P&L, win rate, avg win/loss, expectancy, profit factor, best/worst day,
  equity curve (SVG), P&L by ticker / weekday, journaling streak, weekend review prompt.
- Economic calendar 2026–2027: FOMC decisions, CPI, jobs, monthly OPEX, NYSE holidays,
  early closes, Treasury auction note. Upcoming-events list.
- CSV export + tolerant CSV import (header-name matching). Demo data button (labelled, one-tap clear).
- Free vs Pro pricing section: Free $0 / Pro $12/mo planned, waitlist mailto,
  advanced-analytics locked teaser.
- Settings: USD/CAD display currency (currencies never summed), optional account size.
- **Broker tab (v1.0.16):** top line “Tap the way you want your orders journaled — manually, or automatic through your broker / email”; each method/broker (Manual, Alpaca, Wealthsimple-email, Questrade, Tradier, tastytrade, Schwab, IBKR, Email sync any broker, CSV) is a collapsed tap-to-open section.
- **Broker connect:** Alpaca available now — user-supplied API key+secret,
  paper/live toggle, read-only fill import (`/v2/account` + `/v2/account/activities?activity_types=FILL`,
  paginated to 500), OCC option-symbol parsing, preview + dedupe by broker activity/order ID,
  confirm before adding, auto-check-on-open prompt (never silent-add). Fills import as legs.
  Wealthsimple = CSV/email route. Questrade (OAuth),
  Tradier (full-access token), tastytrade (OAuth), Schwab (approved app + 7-day re-login),
  IBKR (local Client Portal Gateway) = coming soon.
- **Email sync:** paste trade-confirmation text (Wealthsimple/Questrade/IBKR/Schwab/TD styles)
  → on-device parser (ticker, buy/sell, qty, price, date, option strike/expiry) → preview/dedupe/confirm.
  **Gmail auto-sync (v1.0.3):** Google Identity Services, `gmail.readonly` scope. On connect and
  on every app open (Auto-check toggle ON by default after connect; silent reconnect attempted,
  explicit Connect tap if Google requires interaction) it searches the last 30 days for trade
  confirmations, parses on-device, dedupes by Gmail message + fill fields, and — after the first
  sync preview is manually confirmed — auto-imports new fills (Auto-import toggle, default ON after
  that first confirm) with a “N fills synced” toast; Calendar/Stats/Journal re-render immediately
  and Calendar focuses the latest imported day. Turning Auto-import off restores preview-every-sync.
  Disconnect revokes the token when present and wipes it from memory + clears the connected flag.
  **v1.0.4:** a built-in Google OAuth Web Client ID ships with the app, so email auto-sync is
  ready — tap Connect Gmail. The Google app is in Testing mode: only approved test users,
  including gregorykarras7@gmail.com, can connect until Google verification allows public
  access. A valid Client ID pasted in Journal → Settings (format-validated, localStorage only)
  overrides the built-in ID; clearing it falls back to built-in. Outlook/Microsoft Graph auto-sync is
  labelled coming soon; paste-confirmation works for Outlook today.
- **Security model:** broker keys session-only by default (sessionStorage), remember-on-device is
  explicit opt-in with warning, keys sent only to the broker API, never logged/analytics,
  Disconnect wipes session + remembered keys. Gmail token memory-only, disconnect revokes + wipes.
  App never places orders; users told to use paper/read-only keys, never withdrawal permission.
- CSV fallback with guided Wealthsimple (Profile → Documents → Generate document → Custom
  activity statement → Download CSV, web only, ~1,000 activities/file) + Questrade steps in-app.

## Gmail sync — ready (v1.0.4)
Built-in Client ID is wired in: Broker → Email sync → **Connect Gmail (read-only)**.
Google app is in Testing mode — only approved test users, including
gregorykarras7@gmail.com, can connect until Google verification for public access.
Optional own-Client-ID setup (exact steps also live in-app under “Email auto-sync is ready”):
1. console.cloud.google.com → create/select project (e.g. “Strike Line Journal”).
2. APIs & Services → Library → **Gmail API** → Enable.
3. APIs & Services → OAuth consent screen (Google Auth Platform): External, app name
   “The Strike Line MVP Trading Journal”, support email; Data access/Scopes add only
   `https://www.googleapis.com/auth/gmail.readonly`.
4. While in Testing, add the Gmail address receiving broker confirmations as a test user.
   Enough for Gregory's own use; public Gmail sync later requires Google publishing/verification
   for this restricted scope.
5. Credentials → Create credentials → OAuth client ID → **Web application** →
   Authorized JavaScript origins: exactly `https://strike-line-journal.pages.dev`
   (origin only, no path); optionally `http://localhost:8791` for local testing.
   No redirect URI needed for the GIS token flow; no client secret is used.
6. Copy the Client ID ending `.apps.googleusercontent.com` into the journal:
   Journal → Settings → Google OAuth Client ID → Save Client ID (stored in that browser's
   localStorage; activation needs no code edit or redeploy).
7. Broker → Email sync → Connect Gmail (read-only) → choose mailbox → allow.
   First sync previews once; confirm it, then Auto-import is ON and later fill emails
   update the Calendar automatically on connect/app open.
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
- Gmail auto-sync suite (v1.0.3, Dec 24, 2026): **35 assertions, all pass** — Client ID
  validation/save/localStorage, honest disconnected state with empty ID, parser call/put/garbage,
  first-sync preview → confirm → Auto-import ON, auto-import dedupe (existing + within batch),
  Calendar day/grid rendering of imported fills, “1 fill synced” toast, mocked Gmail search
  (`newer_than:30d`, base64url body parse, message-ID dedupe on re-search), disconnect wipes
  token/flag. All 3 inline scripts + sw.js compile.
- Not tested: real Alpaca keys (none available — live fetch/CORS unproven in-browser; Alpaca
  documents CORS allowed for Trading API, app detects TypeError and falls back honestly),
  real Gmail OAuth/silent reconnect (needs Gregory's Google Cloud Client ID + test-user consent),
  real-phone rendering/tap feel, install prompt, iOS Safari, GoatCounter hits.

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

## v1.4.6 — Dec 24, 2026
- How-to video rebuilt as a slower 137-second narrated feature tour: all five tabs walked through, edit-a-trade steps added, features shown off. Help/modal copy now says 2-minute feature tour.

## v1.4.5 — Dec 24, 2026
- How-to video slowed down: slides ~10–13s each (66s total, was 30s) with a calm
  British male narrator synced per slide, music ducked underneath. Help/modal copy
  now says 1-minute video.

## v1.4.4 — Dec 24, 2026
- QA fixes: Help follow copy adds X @TheStrikeLine; privacy policy notes Gmail sync
  coming soon for new users (already-connected keeps working, paste + CSV today);
  Pro details gets a one-line "Coming soon." body; og:url + absolute og:image +
  Twitter card meta.

## v1.4.2 — Dec 24, 2026
- Gmail sync disabled for newcomers until Google approval: Connect/Sync disabled with
  "Gmail sync — Coming soon / waiting on Google approval" in Broker + Help; paste + CSV
  work today. Existing users (live token or saved `gmailConnected` flag) keep syncing,
  reconnecting and auto-checking as before. Flip `GMAIL_NEWCOMER_SYNC` to `true` in
  index.html once Google approval lands.

## v1.4.1 — Dec 24, 2026
- Bottom social row: added X @TheStrikeLine (https://x.com/TheStrikeLine).

## v1.4.0 — Dec 24, 2026
- Bottom: Install on Home Screen button (PWA prompt, iOS Share fallback) + social row — YouTube (@TheStrikeLine?src=journal), Facebook, Instagram @thestrikeline.

## v1.3.9 — Dec 24, 2026
- Feedback button at the bottom (email, app + version in subject); Help ? top-right opens a short simple guide: tabs, sync, filters, calendar colours/EOD, chart placement, share.

## v1.3.8 — Dec 24, 2026
- Calendar early-close cell shortened to "EOD 1 PM"; legend explains EOD = end of day / early close.

## v1.3.7 — Dec 24, 2026
- Whole Trades & Filters section collapses/expands by tapping its header (open by default).

## v1.3.6 — Dec 24, 2026
- Fix: collapsed trade rows are truly one line; sticky filter bar is solid, full-width and flush under the tab bar so trades no longer show sliding underneath it.

## v1.0.1 — Dec 24, 2026

- Calendar day detail: every trade now shows a labelled **Strike price / Entry / Exit / P&L** section (strike shown for options, `—` when not applicable or not entered).

## v1.0.2 — Dec 24, 2026

- Interactive equity curve: tap / hover / drag shows a crosshair + tooltip (date, cumulative P&L, trade P&L); axis labels **P&L** (Y) and **Date** (X); arrow keys work too.

## v1.0.3 — Dec 24, 2026

- Gmail email auto-sync: connect + auto-check on app open (toggle ON by default after connect),
  60-day confirmation search, on-device parse, dedupe, first-sync preview once, then Auto-import
  fills (default ON after first confirm) with “N fills synced” toast and immediate
  Calendar/Stats/Journal update. Disconnect revokes/wipes token.
- In-app “Turn on email auto-sync” Google Cloud guide + paste Client ID field in Settings
  (validated, localStorage, no redeploy). Outlook/Microsoft labelled coming soon (Graph OAuth);
  paste-confirmation works today.

## v1.0.4 — Dec 24, 2026

- Built-in Google OAuth Web Client ID wired as the default, so Gmail email auto-sync is
  ready out of the box: tap Connect Gmail (read-only). Settings Client ID still overrides
  when a valid ID is saved; clearing the override falls back to the built-in ID.
- Guide copy updated: Google app in Testing mode — only approved test users, including
  gregorykarras7@gmail.com, can connect until Google verification allows public access.

## v1.0.5 — Dec 24, 2026

- `privacy.html` privacy policy (effective Dec 24, 2026) for Google verification:
  data stays on device, Gmail read-only only to find trade confirmations, parsed
  on-device, nothing uploaded/sold/shared, disconnect revokes, contact
  gregorykarras7@gmail.com. Linked from Settings and footer; cached by service worker.
  Live: https://strike-line-journal.pages.dev/privacy.html

## v1.0.6 — Dec 24, 2026

- **Refresh no longer opens Google sign-in.** Auto-check on open now requests a Gmail
  token with `prompt:'none'` (truly silent, with the connected mailbox as `hint`).
  If Google requires interaction, nothing pops up: the journal stays open and shows
  a **Reconnect Gmail** button + status in Broker → Email sync. The Google account
  chooser only appears when Gregory taps Connect/Reconnect. Connected flag, mailbox
  email and last-sync time persist across refreshes; token stays memory-only.

## v1.0.27 — Dec 24, 2026
- Stats: By setup section removed (By ticker + By weekday kept; setup tags/filter unchanged).

## v1.0.26 — Dec 24, 2026
- Calendar market status: purple NYSE holiday cells labelled Closed, gold early-close cells labelled Early close 1 PM, legend, day-view open/close times (regular 9:30 AM–4:00 PM ET, early 1:00 PM, holiday/weekend closed).

## v1.0.25 — Dec 24, 2026
- Journal filter chips multi-select: toggle several at once (AND logic), All clears, counts update with selection.

## v1.0.24 — Dec 24, 2026
- Header title on two lines: “The Strike Line” / “MVP Trading Journal”, slogan below.

## v1.0.23 — Dec 24, 2026
- Slogan “Auto trading journal, market calendar and live order flow” as header tagline + meta/OG/manifest description; “private / data stays on this device” marketing lines removed from header/footer/tagline/meta (Privacy Policy link + page kept).

## v1.0.22 — Dec 24, 2026
- Chart placement: Show chart on Journal / Calendar / Stats / Charts only (persisted, above trades/content), symbol persists, lazy-loads when its screen opens.

## v1.0.21 — Dec 24, 2026
- Pro moved out of top tab row to collapsed ⭐ Pro — Coming soon + waitlist at bottom of page.

## v1.0.20 — Dec 24, 2026
- Charts tab: TradingView advanced chart widget (dark, QQQ default, symbol search/change, intervals, quick symbols), lazy-loaded on first open. Free-widget data may be delayed.

## v1.0.19 — Dec 24, 2026
- Auto-filled trades (email/broker/CSV) notes start with fill timestamp + source; resync/reimport dedupes.

## v1.0.18 — Dec 24, 2026
- Email sync Client ID settings section removed (built-in ID; override code dormant). Privacy link in Preferences/footer. Notes field at top of Log/edit trade form.

## v1.0.17 — Dec 24, 2026
- Broker copy trimmed short and simple; Coming soon labels and security warnings kept.

## v1.0.15 — Dec 24, 2026

- Events list shows only the current month + upcoming month (from today);
  past and later months are hidden. Calendar event dots are unchanged.

## v1.0.14 — Dec 24, 2026

- Calendar day view: Gamma levels and Day notes are collapsed by default;
  tap each header to expand and edit. Save / Log trade / Delete this day
  stay visible.

## v1.0.13 — Dec 24, 2026

- Calendar cell cents render smaller, superscript-style (e.g. +$123 with
  .56 at ~65% font), helping P&L fit the cell. Day view stays normal size.

## v1.0.12 — Dec 24, 2026

- Calendar cell P&L format tiers, never overflowing (font auto-shrinks by
  length, tabular numbers): under $1k full with cents when present
  (+$123.45), $1k–$9,999 full comma (+$4,321), $10k–$99,999 compact
  (+$12.3k), $100k+ (+$123k), $1M+ (+$1.2M). Full exact amount always
  in the day view summary and trade detail.

## v1.0.11 — Dec 24, 2026

- Calendar day view trades are collapsed by default: each trade is a compact
  ticker / type / P&L row; tap to expand strike / entry / exit detail
  (plus Edit), tap again to collapse. Day summary and Delete this day
  stay visible.
- Calendar cells fit 4–5 digit P&L on phones: full comma format under $10k
  (e.g. -$9,876), compact +$12.3k at/above $10k in the cell (full amount in
  day view), P&L font auto-shrinks by text length, tighter cell padding,
  tabular numbers, no wrap/overflow at 360px.

## v1.0.10 — Dec 24, 2026

- Calendar day cells bigger and taller (88px, 80px on phones), larger date
  and P&L type, trade count inside each day ("3 trades"), compact P&L in
  cells (+$1.25k) so nothing overflows on mobile; full amounts stay in the
  day view. Comfortable tap targets.

## v1.0.9 — Dec 24, 2026

- Calendar day view: **Delete this day** removes only that day's entries
  (confirm shows count, trading P&L and cash flow; day notes/gamma stay;
  Undo toast restores).
- Journal filter chips with counts: All / Buys / Sells / Deposits / Expired /
  Wins / Losses / Open, combined with the existing setup + ticker filters.
  Buys = entries with an entry fill, Sells = closed by a sell fill (expired
  worthless is its own filter), Open = entry with no exit yet.
- **Deposit / Withdrawal entry types** (cash flow): log them from Log a trade,
  shown in Journal + Calendar (💵 marker, day cash total), excluded from
  trading P&L, stats and the equity curve. CSV export/import round-trips them.
- All guide/help text shortened to short plain sentences (email sync, broker
  connect, CSV import, Pro, onboarding tour). No features removed; privacy
  line kept.

## v1.0.8 — Dec 24, 2026

- Gmail sync window shortened to the last 30 days (`newer_than:30d`).
- Options expiring worthless count as losses: an open long call/put past its
  expiry date (ET; expiry day only after 4:00 p.m. ET — 1 p.m. early-close days
  use the same 4 p.m. approximation) auto-closes at exit $0, labelled
  "Expired worthless", P&L = −entry × 100 × size − fees, counted on the expiry
  date in Journal, Calendar, Stats and the equity curve. Editing the trade
  (new exit / later expiry / P&L override) un-expires it; a real sell fill
  merging later also un-expires it. Wealthsimple/broker "options expired
  (worthless)" emails parse as a $0 close leg ("order has expired" unfilled
  orders and "expiring today" notices do not).
- Organized into collapsed categories (tap to open): Broker tab — Connect,
  Email sync, Import / Export; Journal settings — Preferences, Email sync.
  Nothing removed.

## v1.0.7 — Dec 24, 2026

- **Email parser fixed for real broker fill emails** (Gregory's live Wealthsimple
  fill failed to parse in v1.0.6). Generic labelled-field parser: strips
  HTML/entities/zero-width characters, reads Type/Action, Contracts/Shares/
  Quantity, Average/Fill price, Expiry/Expiration, Total cost/proceeds,
  Time/Date, ticker+strike+call/put headers and OCC symbols, BOT/SLD and
  Bought/Sold lines, USD/CAD (US$/CA$). Formats covered with headless samples
  (invented from known formats): Wealthsimple (exact live format), Questrade,
  IBKR, TD Direct Investing, RBC Direct, BMO InvestorLine, Scotia iTRADE,
  Schwab, Fidelity, Robinhood, E*TRADE, tastytrade, Webull, Alpaca.
- Buy-to-Open + Sell-to-Close legs (same ticker/strike/expiry/size) pair into
  one trade with entry+exit, whether they arrive in the same sync or a later
  one; leg-level dedupe prevents re-import on every 60-day Gmail re-scan.
- Gmail search broadened to broker senders (incl.
  `from:notifications@o.wealthsimple.com subject:filled`) and
  filled/confirmation/executed subjects; up to 100 messages per sync.

## v1.0.28 — Dec 24, 2026
Pro section stripped to '⭐ Pro — Coming soon' only, no pricing/features/waitlist until decided.


## v1.0.30 — Dec 24, 2026
Clean trade info only: ticker, Buy to Open / Sell to Close label, strike,
premium entry/exit, timestamp, expiry. Import source text (broker/email/CSV)
removed from notes and trade rows; existing notes cleaned on display.

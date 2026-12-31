# Poker Dashboard — Project Overview

## What It Is
Private analytics dashboard for NLHE session tracking. Pulls session data from a
published Google Sheet CSV and renders KPIs, a cumulative-profit chart, filters,
and a paginated session table.

Formerly hosted at `poker.marctorrence.com/dashboard`; moved to its own repo +
domain so it is not discoverable from the public poker tools site.

## Architecture
- **No build tools, no frameworks.** Vanilla HTML/CSS/JS in a single `index.html`.
- **Client-side only.** No backend, no database — reads a published Google Sheet CSV.

## Folder Structure
```
/
├── PROJECT.md     # This file
├── BACKLOG.md     # Feature backlog + completed items
├── README.md      # Quick overview
├── CNAME          # Custom domain (dashboard.marctorrence.com)
└── index.html     # The dashboard app
```

## Deployment
- GitHub Pages from `main` branch, root `/` path
- Repo: `marcdt11/dashboard`
- Custom domain: `dashboard.marctorrence.com`
- DNS: `dashboard` CNAME → `marcdt11.github.io` (GoDaddy)
- No CI/CD — push to main auto-deploys

---

## Technical Details

### Data Source
- Published Google Sheet CSV fetched client-side
- **Direct fetch first** — the published endpoint sends `Access-Control-Allow-Origin: *`, so the browser fetches it directly. The CORS proxy chain (allorigins → corsproxy.io → api.codetabs.com) is now only a fallback if the direct fetch ever fails.
- Stakes, hours, variant and notes are located by header name, because the sheet's columns have moved before; other columns are still read by position
- Cache-busting query param appended to each request
- Fetch kicks off on script load (parallel with the password gate) rather than after submit, so data is ready by the time the user enters the password — `csvPromise` is created at module scope and awaited inside `init()`

### Authentication
- Simple password gate stored in `sessionStorage` (password hardcoded in source — not secure, just a casual gate)

### Features
- **KPI Cards** — Total buy-ins, total cashouts, net profit/loss, ROI, session count, win rate, hourly rate. Hourly counts only sessions with hours logged (`hourlyRate()`)
- **Cumulative Profit Chart** — Chart.js line chart with toggle between cumulative profit and hourly rate views
- **Filters** — One set at the top of the page, applied to every section. Multiselect dropdowns for type, sub-type, game (the venue or site), game type (NLH, PLO, Mixed; from the sheet's Variant column), stakes and online/live, plus date range inputs. Blank values show as "Not set". Dropdowns show only options available given other active filters. Select all/none controls.
- **Performance Breakdown** — Results grouped by game, stakes, type, sub-type or online/live (tabs), sortable. In the stakes view, sessions without stakes group under their type (`groupKey()`)
- **Details dialog** — Clicking a session or breakdown row opens one shared `<dialog>` (bottom sheet on phones). A breakdown group also lists its sessions, each of which opens with a Back button
- **Session Table** — Paginated (25 rows), sortable, showing date, type, sub-type, game, online/live, in for, out for, net, notes.
- **Mobile layout (≤768px)** — Same section order as desktop: date shortcuts, summary card, chart, breakdown, sessions. Filters collapse behind a button. `updateTable()` and `updateBreakdown()` add one `td.m-row` card to each row; CSS shows that card on phones and the normal cells on desktop, so nothing scrolls sideways. Breakdown lists 8 groups until "Show all". Amounts of $100+ show as whole dollars (`moneyHtml()`)
- **Responsive** — viewport `maximum-scale=1.0` prevents iOS auto-zoom on input focus (e.g. tapping the password field) which would otherwise persist after the keyboard closes; `text-size-adjust: 100%` on `body` prevents iOS Accessibility "Larger Text" from inflating text and overflowing the viewport (user pinch-zoom still works on iOS 10+)

### Design System
- Black theme with a light blue accent (no gold). All colors are CSS variables in `:root`, and the chart reads them from there
- Fonts: Outfit (UI) + JetBrains Mono (numbers)
- Green/red profit coloring

## Known Issues
- **Security**: The subdomain keeps the dashboard off the public poker site, but the page itself is publicly reachable to anyone who knows the URL, and the password is hardcoded in source (not a real security measure). The underlying Google Sheet is published/public.
- **CORS proxies (fallback only)**: The third-party proxies (allorigins/corsproxy.io/codetabs) are unreliable and have all degraded (408/400/403). They're now only a fallback behind the direct fetch; if Google ever stops sending CORS headers and the proxies are down, data loading breaks.

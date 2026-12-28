<p align="center"><img src=".github/assets/hero.png" alt="InvoiceForge: Single-page invoice generator for Upteach (lessons pasted from Google Calendar) and Accurova (line items), print-ready" width="100%"></p>

# InvoiceForge · Upteach & Accurova

Single-page invoice generator covering both businesses:

<!-- tbj:badges:start · managed by thebooleanjulian-brand — edits inside are overwritten -->
[![License](https://img.shields.io/badge/license-AGPLv3%20%2F%20Commercial-00E5FF)](LICENSE)
[![thebooleanjulian.dev](https://img.shields.io/badge/by-thebooleanjulian.dev-05060D)](https://thebooleanjulian.dev)
<!-- tbj:badges:end -->

- **Upteach** — paste lesson dates/times copied from Google Calendar,
  set an hourly rate, get a print-ready client invoice.
- **Accurova** — manual line items (description / qty / unit price) for
  photography packages, add-ons, prints, travel fees, etc.

Both share a Quotation / Invoice / Receipt toggle, PayNow QR + payment
reference, and print-to-PDF output. Switch businesses with the toggle at
the top of the sidebar — branding, field labels, settings, invoice
numbering, and the item-entry UI all adapt automatically.

The whole app is `public/index.html` — no build step, no framework.
`server.js` is a thin Express wrapper that just serves that file, so
Zeabur's Node buildpack has a clean, unambiguous entrypoint.

## Screenshots

All names, numbers and amounts shown are demo data.

![InvoiceForge in Upteach mode: lesson details in the sidebar and a print-ready invoice with four parsed lessons](docs/screenshots/upteach-invoice.png)

![InvoiceForge in Accurova mode: a quotation with three line items and an estimated total](docs/screenshots/accurova-quotation.png)

## Stack

- Static HTML/CSS/JS (`public/index.html`)
- Express static server (`server.js`) — Node ≥18
- No database. Settings, PayNow QR, and invoice sequence numbers persist in
  the browser's `localStorage`, scoped to whatever domain this ends up on
  — separately per business. That means data does **not** sync across
  devices/browsers yet.

## Invoice numbering

Each business × doc-type combo gets its own sequence:
`UT-YYMM-###` / `UT-Q-YYMM-###` / `UT-R-YYMM-###` for Upteach, and
`AC-YYMM-###` / `AC-Q-YYMM-###` / `AC-R-YYMM-###` for Accurova.

## Local dev

```
npm install
npm start
```
Serves on `http://localhost:8080` (or `$PORT` if set).

## Deploy — GitHub → Zeabur

Same flow as the rest of the fleet:

1. Push this repo to GitHub, work in `feature/*` branches, merge to `dev`
   for staging, then `main` for production.
2. In Zeabur: **New Service → Deploy from GitHub → select this repo**.
   Zeabur auto-detects Node from `package.json` and runs `npm install && npm start`.
3. Point a Zeabur domain (or your Cloudflare CNAME, same pattern as
   `juliancheung.com`) at the service.
4. No environment variables are required. `PORT` is injected by Zeabur automatically.

`.github/workflows/ci.yml` boots the server and hits `/healthz` on every
push to `feature`/`dev`/`main` and on PRs into `dev`/`main` — catches a
broken commit before Zeabur's own deploy webhook picks it up.

## Roadmap (deferred from MVP)

- Auto-pull lessons from Google Calendar (currently manual paste-and-parse)
- Invoice history / per-client saved profiles
- Cross-device sync for settings + PayNow QR (currently per-browser `localStorage`)
- Accurova: optional shoot-date field per line item (currently description/qty/price only)

<!-- tbj:license:start · managed by tbj-brand — edits inside are overwritten -->
## License

This project is dual licensed.

- **Community Edition** — [GNU Affero General Public License v3 (AGPLv3)](LICENSE). Free to use, modify, and self-host. If you distribute a modified version or run it as a network service, you must make the corresponding source available.
- **Commercial License** — for organisations that want to embed, modify, or distribute this software without AGPLv3's obligations. See [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md).
<!-- tbj:license:end -->

<!-- tbj:footer:start · managed by thebooleanjulian-brand — edits inside are overwritten -->
---

<div align="center">
<sub>Built by <a href="https://github.com/TheBooleanJulian">@TheBooleanJulian</a> · <a href="https://thebooleanjulian.dev">thebooleanjulian.dev</a></sub>
</div>
<!-- tbj:footer:end -->

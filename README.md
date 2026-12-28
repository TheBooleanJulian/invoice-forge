<p align="center"><img src=".github/assets/hero.png" alt="InvoiceForge: Single-page invoice generator for Upteach (lessons pasted from Google Calendar) and Accurova (line items), print-ready" width="100%"></p>

# InvoiceForge - Upteach & Accurova

Single-page invoice generator covering both businesses:

- **Upteach**: paste lesson dates/times copied from Google Calendar, set an hourly rate, get a print-ready client invoice.
- **Accurova**: manual line items (description / qty / unit price) for photography packages, add-ons, prints, travel fees, etc.

Both share a Quotation / Invoice / Receipt toggle, PayNow QR + payment reference, and print-to-PDF output. Switch businesses with the toggle at the top of the sidebar; branding, field labels, settings, invoice numbering, and the item-entry UI all adapt automatically.

Signed-out visitors see a **demo company** (memory only, nothing saved). Signing in with Google gives each account its own saved details, PayNow QR and invoice numbers, isolated from every other account.

The whole app is `public/index.html`: no build step, no framework. `server.js` is a thin Express wrapper that serves that file and `/healthz`.

## Screenshots

All names, numbers and amounts shown are demo data.

![InvoiceForge demo company, signed out: the demo banner, sign-in button, and a print-ready invoice with three sample lessons](docs/screenshots/demo-company.png)

![InvoiceForge in Upteach mode: lesson details in the sidebar and a print-ready invoice with four parsed lessons](docs/screenshots/upteach-invoice.png)

![InvoiceForge in Accurova mode: a quotation with three line items and an estimated total](docs/screenshots/accurova-quotation.png)

## Accounts and data

- **Sign in with Google** (Supabase Auth). No passwords are stored by this app.
- Saved per account in `invoice_forge.app_settings` (one row per setting, keyed by user): business name, PayNow mobile, default rate, PayNow QR image, QR caption, and invoice sequence numbers for each business and document type.
- Row-level security is on. A signed-in user can read and write only their own rows. The `anon` role has no grants on the table.
- Lessons and line items are not saved; they live on the page only, as before.
- Signed-out visitors (and deployments without sign-in configured) use the demo company. Nothing is written anywhere.
- After signing in, **Import settings saved in this browser** appears if the pre-login version left settings in this browser's `localStorage`. It is opt-in. If the account already has a value for a setting, the account's value is kept.

## Stack

- Static HTML/CSS/JS (`public/index.html`), no build step
- Express static server (`server.js`), Node 18 or later
- Supabase for Google sign-in and per-user storage. The browser loads `@supabase/supabase-js` 2.121.0 from jsDelivr with a pinned SRI hash.
- Per-deployment settings in `public/config.js` (Supabase URL and anon key only; blank = demo only)

## Invoice numbering

Each business and document type gets its own sequence per month:
`UT-YYMM-###` / `UT-Q-YYMM-###` / `UT-R-YYMM-###` for Upteach, and
`AC-YYMM-###` / `AC-Q-YYMM-###` / `AC-R-YYMM-###` for Accurova.

## Setup (per Supabase project)

The shared Supabase project is the `thebooleanjulian` project; schema migrations live in `thebooleanjulian-db`.

1. Apply `supabase/migrations/20261228100000_invoice_forge.sql` in `thebooleanjulian-db` (creates the `invoice_forge` schema and table, with RLS).
2. Project Settings > Data API > **Exposed schemas**: add `invoice_forge`. This is a dashboard setting, not SQL.
3. Authentication > Providers > **Google**: enable it, with a Google OAuth client ID and secret. The authorised redirect URI in Google Cloud is `https://<project-ref>.supabase.co/auth/v1/callback`.
4. Authentication > URL configuration: set the Site URL and add the app's URL (and `http://localhost:8080` for local runs) to the redirect allow-list.
5. Authentication > Sign In / Providers: decide whether sign-ups stay open (the SaaS default) or are restricted. See the open decisions in the pull request.
6. Set the project URL and **anon** key in `public/config.js` for the deployed copy. Never put the `service_role` key in this repo or in the browser.

## Local dev

```
npm install
npm start
```
Serves on `http://localhost:8080` (or `$PORT` if set). With `public/config.js` blank, the app runs in demo-only mode. To test sign-in locally, fill in the values from setup step 6 in your local copy only.

## Testing access (before any release)

Use two Google accounts, A and B:

1. Sign in as A, save a PayNow mobile and a rate, then sign out.
2. Sign in as B. Confirm A's values do not appear.
3. Using B's session, try to read or change A's rows through the Data API (filter by A's `user_id` or key). Expect zero rows or a permission error.
4. Confirm the anon key alone returns nothing from `app_settings`.

## Deploy

The target is Cloudflare Workers with static assets from `public/` (`wrangler.jsonc`). Deploy-on-push via Workers Builds, connected per repository. `.github/workflows/ci.yml` boots the Express server and hits `/healthz` on every push to `feature`, `dev` and `main`, and on PRs into `dev` and `main`.

## Roadmap (deferred from MVP)

- Auto-pull lessons from Google Calendar (currently manual paste-and-parse)
- Save invoice history and per-client profiles to the account
- Save lessons and line items to the account (currently page-only)
- Accurova: optional shoot-date field per line item (currently description/qty/price only)
- Generic business profile for public users (currently the two built-in profiles, Upteach and Accurova)

<!-- tbj:license:start · managed by tbj-brand — edits inside are overwritten -->
## License

This project is dual licensed.

- **Community Edition** — [GNU Affero General Public License v3 (AGPLv3)](LICENSE). Free to use, modify, and self-host. If you distribute a modified version or run it as a network service, you must make the corresponding source available.
- **Commercial License** — for organisations that want to embed, modify, or distribute this software without AGPLv3's obligations. See [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md).
<!-- tbj:license:end -->

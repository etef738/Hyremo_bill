# Hyremo Bill

**Quotes, invoices and receipts in one place.** Send a quote, turn it into an invoice, and issue a numbered receipt when you get paid. Built for freelancers and small businesses.

Live app: **https://hyremo.app**

> This repository is a public **portfolio showcase** of a product I designed and built.
> The production code lives in a private repository. See [LICENSE](LICENSE): all rights reserved.

## What it does

- **Quote → invoice → receipt** flow with numbered documents, deposits and partial payments.
- **Six professional document looks** (classic, band, sidebar, letterhead, mono, bold). Your brand colour is picked from your logo automatically.
- **Industry layouts** for auto repair, cleaning, trades, events, consulting, web and more: vehicle and insurance blocks, job-site details, work summaries, suggested terms.
- **AI assistant** that drafts quotes, invoices, expenses and time entries from text, photos or PDFs, in the user's own language, with the documents written in English. It only prepares drafts; the owner always reviews before anything is saved or sent.
- **Local-first privacy**: invoices, clients and payments stay on the user's own device. The platform never holds or moves customer money or business data.
- **Premium plan** through Stripe, installable as a web app, with iOS and Android builds.

## Screenshots

Sample documents (made-up data), the six looks:

![Invoice looks](docs/screenshots/invoice-six-looks.png)

![Receipt looks](docs/screenshots/receipt-six-looks.png)

## Tech

React, TypeScript, Tailwind CSS, shadcn/ui, Vite, Express, Drizzle, Supabase Auth, SQLite in the browser (sql.js), jsPDF, Vercel AI SDK, Stripe, Capacitor, Netlify, Vitest.

## Engineering notes

- Security first: no secrets in code, least privilege, fail closed, strict input validation on every server endpoint, per-user rate limits on AI calls.
- Documents are drawn on the device, so customer data never needs to leave it.
- Automated tests and CI on every pull request, with code review before merge.

## About

Designed and developed by **[Melaku Digital Inc.](https://melakudigitalinc.com/)**, Toronto, Canada.
Built by Etefworkie Melaku.

© 2026 Melaku Digital Inc. All rights reserved.

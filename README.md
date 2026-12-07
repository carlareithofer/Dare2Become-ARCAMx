# FacturCMR – eCMR platform for road transport companies
 
**The electronic CMR, filled in and signed on the phone. From delivery to invoice, on the same day.**
 
Prototype built by team **ARCAMx** in **Dare2Become**, a startup and entrepreneurship program organized by Dare.Gen (Oct–Dec 2026).
 
🔗 **Live demo:** https://facturcmr.vercel.app · driver app code: `ION123`
 
> **Status:** concluded. The team withdrew from the program one week before the final pitch. This repository is kept as a working frontend prototype with demo data; the backend (database, accounts, real signatures storage) was designed but not implemented.
 
---
 
## Contents
- [The problem](#the-problem)
- [The solution](#the-solution)
- [How it works](#how-it-works)
- [Screenshots](#screenshots)
- [Features](#features)
- [Try the live demo](#try-the-live-demo)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Data model](#data-model)
- [Business model](#business-model)
- [What we learned](#what-we-learned)
 
---
 
## The problem
 
Truck drivers carry a **CMR** (the international consignment note) throughout every transport. They fill it in by hand and get it stamped at loading and delivery. At the end of a delivery, the driver usually sends a photo of the CMR on WhatsApp, and someone in the office types the driver's data into the invoicing software by hand.
 
This means:
- invoices go out **days or weeks** after the delivery, so the money comes in later;
- office staff spend time **retyping data**;
- CMRs get lost, and problems (missing stamp, damaged goods) are discovered late.
 
Reading the paper CMR with AI (OCR) is not a reliable fix: transport companies told us that drivers' handwriting is often unreadable.
 
We started from a broader problem, companies that don't know how to use AI to automate repetitive work, and narrowed it down to this niche.
 
## The solution
 
A logistics platform that makes it easy to adopt the **electronic CMR (eCMR)**:
 
- the **transport company** manages trips, drivers and eCMRs in a web dashboard;
- the **driver** uses a free, simple mobile app;
- the **sender and consignee** sign directly on the driver's phone, with no account and nothing to install;
- **nothing is written by hand**: remarks are picked from a list and backed by photos.
 
## How it works
 
```
Company creates the trip  ──►  eCMR is generated automatically
            │
            ▼
Driver starts the trip in the mobile app
            │
            ▼
Loading: the sender signs on the driver's phone
            │
            ▼
Delivery: goods OK or remarks from a list + photos + consignee signs
            │
            ▼
Company sees the completed eCMR instantly and approves it for invoicing
```
 
Each signature is saved with the signer's name, time, GPS location and a fingerprint (SHA-256 hash) of the document.
 
Trip statuses: **Planned → In progress → Loaded → Delivered → Invoiced**.
 
## Screenshots
 
### Driver app
From the trip list to the consignee's signature, on the phone.
 
![Driver app: my trips, trip details, delivery remarks and the consignee's signature](docs/screenshots/driver-app.png)
 
### Company dashboard
All trips and their eCMRs, with status filters and indicators.
 
![Company dashboard with the trip list](docs/screenshots/dashboard.png)
 
### Trip details and the eCMR
The completed eCMR with signatures, delivery remarks and approval for invoicing.
 
![Trip details with the completed eCMR](docs/screenshots/trip-ecmr.png)
 
## Features
 
### 📱 Driver app (`/sofer`)
Designed for the phone: large buttons, readable text, one main action fixed at the bottom.
- Login with an invitation code, no password.
- My trips: active, planned and completed trips.
- Trip details: route, dates, truck, dispatch contact and the full eCMR.
- Loading: the sender signs on screen; time and location are saved.
- Delivery in 3 steps: goods OK? → remarks from a list (missing packages, damaged packaging, damaged goods, delay, other) + photos → consignee signature.
- Installable on the phone as an app (PWA).
 
### 🖥️ Company dashboard (`/firma`)
- Trip list with status filters and indicators (active trips, to approve for invoicing, deliveries with remarks, invoiced).
- New trip: parties, schedule, driver, truck, goods and price; the data fills in the eCMR automatically.
- Trip details: the full eCMR, trip history with signatures, remarks and delivery photos.
- Approval for invoicing, with the data taken directly from the eCMR.
- eCMR export to PDF (browser print).
- Monthly calendar with all trips.
- Drivers: current / next trip and invitation codes.
 
### Both
- Live updates between the driver app and the dashboard.
- Light / dark theme toggle (Auto → Light → Dark).
- Interface in Romanian.
 
## Try the live demo
 
No installation needed: open the link on a laptop or a phone.
 
| Interface | Link |
|---|---|
| Choose a role | https://facturcmr.vercel.app |
| Driver app | https://facturcmr.vercel.app/sofer |
| Company dashboard | https://facturcmr.vercel.app/firma |
 
**Demo data** (fictional, stored only in your browser): company *Trans Exemplu SRL*, 8 trips in every status, 3 trucks, 6 partners.
 
| Driver | Code |
|---|---|
| Ion Popescu | `ION123` |
| Mihai Dumitru | `MIH456` |
| Andrei Stan | `AND789` |
 
**Tip:** open `/firma` and `/sofer` in two tabs of the same browser. Create a trip for Ion Popescu in the dashboard, complete loading and delivery in the driver app, then approve it for invoicing in the dashboard. "Reset demo data" (bottom of the company menu) restores the initial data.
 
## Tech stack
 
| What | With |
|---|---|
| Framework | Next.js 16 (App Router, Turbopack) |
| Language | TypeScript |
| Styling | Tailwind CSS v4 |
| Icons | lucide-react |
| Signatures | react-signature-canvas |
| Data (prototype) | mock store in `localStorage` |
| Data (planned) | Supabase / PostgreSQL |
| Hosting | Vercel, auto-deployed from `main` |
 
### Run locally
```bash
npm install
npm run dev
```
Then open http://localhost:3000.
 
## Project structure
 
```
app/
├── page.tsx                  role picker (demo)
├── sofer/                    driver app
│   ├── login/                invitation code login
│   ├── page.tsx              my trips
│   └── cursa/[id]/           trip details, loading, delivery
└── firma/                    company dashboard
    ├── page.tsx              trip list + indicators
    ├── curse/noua/           new trip
    ├── curse/[id]/           trip details + eCMR + approval
    ├── calendar/             monthly calendar
    └── soferi/               drivers + invitation codes
components/                   UI, EcmrView, SignaturePad, PhotoPicker, ThemeToggle…
lib/
├── types.ts                  shared types (follow the planned database schema)
├── data/index.ts             data functions used by the interface
├── data/store.ts             mock localStorage store
└── mock/seed.ts              demo data
```
 
The interface only talks to the functions in `lib/data/index.ts`. To connect a real backend, these functions can be reimplemented (for example with Supabase) with the same names and return types, without changing the pages. More technical context in [`CLAUDE.md`](CLAUDE.md).
 
## Data model
 
The planned PostgreSQL schema has 12 tables built around the trip and its eCMR:
 
`companies` · `profiles` (admin, dispatcher, driver) · `invites` · `vehicles` · `partners` (senders, consignees, clients) · `trips` · `ecmrs` (with a frozen snapshot of the data at issue and a document hash) · `ecmr_goods` · `signatures` (sender, carrier, consignee) · `remarks` · `photos` · `invoices`
 
## Business model
 
- **Who pays:** small road transport companies (2–10 trucks), about 26,000 of the ~48,000 in Romania.
- **Free:** the driver app, and signing for senders and consignees.
- **Planned pricing** (monthly, VAT excluded, first month free): **Start** 1–3 trucks, 119 lei · **Fleet** 4–10 trucks, 219 lei · **Pro** over 10 trucks, 20 lei per truck.
- **Later:** a subscription for freight forwarders, for verified statistics on transport companies.
 
## What we learned
 
The most important lesson: **talk to customers before you build.** We started the prototype after too few interviews, so we still didn't know whether transport companies would pay for it or even needed it. Market research is not a step you can skip.
 
Built with the help of Claude (Anthropic).
 

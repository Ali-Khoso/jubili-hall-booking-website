# JUBLII GROUP — Booking Manager

Internal, login-only venue-management tool for a banquet / marriage hall
business. No public/customer-facing site — every screen requires a
Supabase Auth login.

## Stack

- React 18 + TypeScript + Vite
- React Router, Tailwind CSS, lucide-react, Recharts
- Supabase (PostgreSQL + Auth)

## Modules

**Working now**

- Dashboard — KPIs, booking-trend chart, quick actions, venue performance
- Events → Venues — add / edit halls
- Events → Booking Calendar — month view, status colours, click to book
- Events → New Booking — 3-step wizard (details → charges → review)
- Events → Bookings — list, filters, search, CSV export
- Booking detail — status workflow, charges, payments, balance
- Invoices — list + printable invoice
- Settings → Company Settings — business info, tax, event types, time slots
- Settings → Users & Roles — invite staff, assign roles, granular
  permissions, activate / deactivate

**Scaffolded (navigation + permissions wired, screens next)**

- Accounts (Chart of Accounts, Journal, Trial Balance, Ledgers)
- Inventory · Finance Vouchers · Financial Reports · Staff & Payroll

## Download the project

**Clone it with Git:**

```bash
git clone https://github.com/Ali-Khoso/jubili-hall-booking-website.git
cd jubili-hall-booking-website
```

**Or download it without Git:** click the green **Code** button at the top of this page, choose **Download ZIP**, extract it and open the `jubili-hall-booking-website-main` folder.


## Run it

You need **Node.js 20.19 or newer** and a free [Supabase](https://supabase.com) project.

1. Install the packages, inside the project folder:

   ```bash
   npm install
   ```

2. Create a file named `.env` in the same folder, with the values from your Supabase project's API settings:

   ```
   VITE_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
   VITE_SUPABASE_ANON_KEY=YOUR_ANON_KEY
   ```

3. In the Supabase **SQL Editor**, run `supabase/SETUP_FRESH_DATABASE.sql`, then create your admin account as shown in [SETUP.md](SETUP.md).
4. Start the app and open http://localhost:5173:

   ```bash
   npm run dev
   ```

Other commands: `npm run typecheck` and `npm run build`.

## First-time setup

See [SETUP.md](SETUP.md) — migrations, auth settings, and creating staff
accounts.

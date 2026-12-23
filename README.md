# Anganwadi Care Portal — Child Records & Food Distribution Management

A production-ready React + Tailwind CSS + Supabase (PostgreSQL + Auth + Row Level Security) web application for Anganwadi workers to securely register children, track automatically calculated ages, manage nutritional food distribution dates, and isolate every worker's records at the database layer.

---

## Tech Stack

- **Frontend:** React.js (Vite), React Router, Tailwind CSS, Lucide Icons
- **Backend & Database:** Supabase PostgreSQL (tables, check constraints, triggers, GIN trigram index, atomic `SECURITY INVOKER` RPCs)
- **Authentication:** Supabase Auth (Email/Password registration, login, logout, forgot password & password reset)
- **Authorization:** PostgreSQL Row Level Security (RLS) + composite foreign-key constraints isolating each worker's records
- **Testing:** Vitest + React Testing Library (unit/component tests) + Live Supabase integration tests (auth, CRUD, persistence, multi-worker RLS isolation)

---

## Features Implemented

1. **Worker Authentication (`/login`, `/register`, `/forgot-password`, `/reset-password`)**
   - Email & password registration with Anganwadi worker name and optional center name
   - Secure login, persistent session across page refreshes, and clean logout
   - Forgot password email flow (`resetPasswordForEmail`) and password reset handler (`updateUser`)
   - Passwords are never stored in plain text or in public tables — handled entirely by Supabase Auth (`auth.users`)

2. **Dashboard (`/dashboard`)**
   - **Total Registered Children** summary card
   - **Total Food Distributions Recorded** summary card
   - **Upcoming Scheduled** & **Overdue Follow-ups** summary cards
   - **Upcoming Food Distribution Dates** list with status badges (`Overdue`, `Due Today`, `In Xd`) and quick **Distribute** action
   - **Recently Updated Child Records** feed

3. **Child Registration (`/children/new`)**
   - Child's full name
   - Date of birth (validated between `1990-01-01` and today)
   - **Automatically calculated age** (calendar-accurate years, months, days)
   - Food distribution date
   - Next food distribution date
   - Optional Parent/Guardian name, Ration type, and Nutrition notes

4. **Child Record Management (`/children`)**
   - View all child records owned by the signed-in worker
   - Real-time search by child name (accelerated with PostgreSQL `pg_trgm` GIN index)
   - Filter by upcoming distribution date (`All Records`, `All Upcoming`, `Due Today`, `Next 7 Days`, `Next 30 Days`, `Overdue`, or `Specific Date`)
   - Update child records via modal
   - Record additional food distributions & view distribution history per child
   - Delete child records with a confirmation modal

---

## Database Schema & Security

SQL migrations live in [`supabase/migrations/`](./supabase/migrations):

- [`0001_initial_anganwadi_schema.sql`](./supabase/migrations/0001_initial_anganwadi_schema.sql)
- [`0002_index_food_distributions_child_worker.sql`](./supabase/migrations/0002_index_food_distributions_child_worker.sql)

### Tables & Relationships

- `public.workers` (`id uuid PK -> auth.users.id`, `email`, `full_name`, `center_name`, `created_at`, `updated_at`)
  - Auto-provisioned on signup via `private.handle_new_user()` trigger on `auth.users`.
- `public.children` (`id bigint PK`, `worker_id uuid FK -> public.workers.id`, `full_name`, `date_of_birth`, `guardian_name`, `last_distribution_date`, `next_distribution_date`, `notes`, `created_at`, `updated_at`)
- `public.food_distributions` (`id bigint PK`, `child_id bigint`, `worker_id uuid`, `distribution_date`, `next_distribution_date`, `ration_type`, `notes`, `created_at`, `updated_at`)
  - Linked with composite FK `(child_id, worker_id) -> public.children(id, worker_id) ON DELETE CASCADE` so a worker can never attach distribution rows to another worker's child.

### Row Level Security (RLS)

- `anon` and `public` roles have **no privileges** on `workers`, `children`, or `food_distributions`.
- `authenticated` policies require `(select auth.uid()) IS NOT NULL AND (select auth.uid()) = worker_id` across `SELECT`, `INSERT`, `UPDATE` (with `WITH CHECK`), and `DELETE`.

---

## Configuring Supabase Environment Variables

1. In the Supabase Dashboard, open **Project Settings -> API** (or **API Keys**).
2. Copy your **Project URL** (`https://<project-ref>.supabase.co`) and **Publishable Key** (`sb_publishable_...` — or legacy `anon` key if your project only uses legacy keys).
3. Create `.env.local` in the project root (copy `.env.example`):

```env
VITE_SUPABASE_URL=https://your-project-ref.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=sb_publishable_your_key_here
```

> **Security note:** Never place your `service_role` or `sb_secret_...` key in `.env.local` or any `VITE_*` variable, as Vite exposes `VITE_*` variables in browser bundles.

### Configure Auth Redirect URLs & Email Settings (Required for Registration & Password Reset)

In your Supabase Dashboard, go to **Authentication -> URL Configuration**:

1. Set **Site URL** to your deployed production URL (e.g., `https://your-anganwadi-app.vercel.app`) or `http://localhost:5173` during local development.
2. Under **Redirect URLs**, add:
   - `http://localhost:5173/**`
   - `https://your-anganwadi-app.vercel.app/**`

> **Email delivery note:** Hosted Supabase projects enable **Confirm email** by default and use Supabase's built-in email service, which is limited to organization team member email addresses and 2 emails/hour. For production use with multiple Anganwadi workers, configure a **Custom SMTP** provider under **Authentication -> Emails -> SMTP Settings** (or for quick multi-worker local testing, temporarily toggle **Confirm email** under **Authentication -> Sign In / Providers -> Email**).

---

## Running Locally

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Run unit & component tests
npm test

# Build production bundle
npm run build
```

### Applying Migrations to a New Supabase Project

If you connect a different Supabase project, run the SQL files in order inside **Supabase Dashboard -> SQL Editor** (or via Supabase CLI `supabase db push`):
1. `supabase/migrations/0001_initial_anganwadi_schema.sql`
2. `supabase/migrations/0002_index_food_distributions_child_worker.sql`

---

## Deploying to Production

This is a standard Vite React SPA that deploys cleanly to **Vercel**, **Netlify**, or **Cloudflare Pages**:

### Option 1: Vercel
1. Push your repository to GitHub/GitLab/Bitbucket (ensure `.env.local` is gitignored — it is included in `.gitignore`).
2. Import the repository in [Vercel](https://vercel.com/new).
3. Framework Preset: **Vite** (`Build Command`: `npm run build`, `Output Directory`: `dist`).
4. Add Environment Variables in Vercel Project Settings:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_PUBLISHABLE_KEY`
5. Add a `vercel.json` SPA rewrite (already included in this repo) so deep links like `/reset-password` and `/children` work on refresh.
6. Deploy, then add your Vercel URL (`https://your-app.vercel.app/**`) to **Supabase -> Authentication -> URL Configuration -> Redirect URLs**.

### Option 2: Netlify
1. Connect your repository in Netlify.
2. Build command: `npm run build` | Publish directory: `dist`.
3. Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` under **Site configuration -> Environment variables**.
4. Add a `_redirects` rule (`/* /index.html 200`, already included under `public/_redirects`) for client-side routing.
5. Update **Supabase -> Authentication -> URL Configuration -> Redirect URLs** with your Netlify domain.

# WhatsApp Outreach

A full-stack, semi-automated WhatsApp outreach workspace for local and healthcare businesses. It helps sales teams import leads, personalize niche-specific message templates, track outreach status, and open pre-filled WhatsApp chats through `wa.me` links.

Live deployment: https://outreach-six-beta.vercel.app

## Features

- Account signup and login with JWT authentication
- Create, edit, delete, search, and filter contacts
- Import leads from `.xlsx`, `.xls`, or `.csv` files
- Duplicate-phone detection and Indian-number validation
- Manual or niche-based automatic message template selection
- Custom message composition with contact placeholders
- Personal preview for each generated message
- Generate, copy, and open WhatsApp links
- Bulk open selected contacts in WhatsApp
- Lead statuses: pending, contacted, no answer, or interested
- Per-user cloud persistence for contacts, templates, and settings
- Debounced saves and visible saving/saved/error sync status
- Responsive desktop and mobile interface
- Serverless API with CORS support and health check endpoint

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite 7
- **Styling:** Tailwind CSS 4
- **Excel/CSV parsing:** SheetJS (`xlsx`)
- **Backend:** Vercel serverless JavaScript functions
- **Database:** Supabase PostgreSQL
- **Authentication:** bcrypt password hashes and JSON Web Tokens
- **Primary deployment:** Vercel

## Project Structure

```text
src/
  App.tsx             Main application, UI, state, imports, and API calls
  main.tsx            React entry point
  index.css           Global stylesheet entry
  utils/cn.ts         Tailwind CSS class merging helper

api/
  auth/signup.js      Create an account
  auth/login.js       Authenticate and issue a JWT
  me.js               Return the authenticated user
  data.js             Get or save the user's contacts, templates, and settings
  health.js           API health check
  _lib/auth.js        JWT creation and bearer-token verification
  _lib/http.js        CORS and JSON request/response helpers
  _lib/supabase.js    Supabase service-role client

supabase_schema.sql           app_users and user_data table definitions
.env.example                  Frontend and server environment variables
vercel.json                   Vercel serverless function configuration
SPEC.md                       Product specification and design requirements
BACKEND_SETUP.md              Backend quick-start
VERCEL_DEPLOY_SUPABASE.md     Full Vercel and Supabase deployment guide
```

## How It Works

1. A visitor creates an account or logs in through the React interface.
2. `api/auth/signup.js` or `api/auth/login.js` verifies credentials against Supabase.
3. Authentication endpoints return a JWT valid for 14 days.
4. The frontend stores the token in `localStorage` and sends it as a bearer token.
5. `api/_lib/auth.js` verifies the token and loads the matching user from `app_users`.
6. `api/data.js` reads or upserts that user's contacts, templates, and settings in `user_data`.
7. The frontend builds personalized messages, creates pre-filled `https://wa.me/<number>?text=<message>` links, and opens or copies them.

Opening WhatsApp does not send a message automatically. The user reviews and sends it from WhatsApp.

## Prerequisites

- Node.js 18 or newer
- npm
- A Supabase project
- A Vercel account for deployed hosting (optional for local frontend work)

## Supabase Setup

Run [`supabase_schema.sql`](./supabase_schema.sql) in the Supabase SQL Editor. It creates:

- `public.app_users` for account names, emails, and bcrypt password hashes
- `public.user_data` for JSON contact, template, and settings data
- A unique index on user email and cascading deletion for a user's saved data

From Supabase **Project Settings → API**, collect:

- Project URL
- `service_role` key

The service-role key must only be used by server-side API functions.

## Local Development

1. Clone the repository:

```bash
git clone https://github.com/harshvishwakarma0/Outreach.git
cd Outreach
```

2. Install dependencies:

```bash
npm install
```

3. Create `.env.local` in the project root:

```dotenv
VITE_API_BASE_URL=
SUPABASE_URL=https://YOUR-PROJECT-REF.supabase.co
SUPABASE_SERVICE_ROLE_KEY=YOUR_SUPABASE_SERVICE_ROLE_KEY
JWT_SECRET=replace-with-a-long-random-secret-at-least-32-characters
FRONTEND_ORIGIN=http://localhost:5173
```

4. Start the Vite development server:

```bash
npm run dev
```

Open the address printed by Vite, normally `http://localhost:5173`.

> Vite serves the frontend locally. Vercel serverless routes require the Vercel runtime or a Vercel deployment unless they are exposed through another compatible local API setup.

## Available Scripts

```bash
npm run dev      # Start the Vite development server
npm run build    # Create a production build
npm run preview  # Preview the production build locally
```

## API Routes

| Method | Route | Description | Authentication |
| --- | --- | --- | --- |
| `POST` | `/api/auth/signup` | Create an account | No |
| `POST` | `/api/auth/login` | Log in and receive a JWT | No |
| `GET` | `/api/me` | Get the current user | Bearer JWT |
| `GET` | `/api/data` | Load saved contacts, templates, and settings | Bearer JWT |
| `PUT` | `/api/data` | Save contacts, templates, and settings | Bearer JWT |
| `GET` | `/api/health` | Check that the API is available | No |

Example health check:

```text
GET /api/health

{"ok":true}
```

## Environment Variables

| Variable | Required | Purpose |
| --- | --- | --- |
| `VITE_API_BASE_URL` | No | Optional API origin. Leave empty to use same-domain `/api` routes. |
| `SUPABASE_URL` | Yes | Supabase project URL. |
| `SUPABASE_SERVICE_ROLE_KEY` | Yes | Server-only Supabase service-role key. Never expose it in frontend code. |
| `JWT_SECRET` | Yes | Secret used to sign and verify 14-day JWTs. Use at least 32 random characters. |
| `FRONTEND_ORIGIN` | Recommended | Allowed frontend origin for CORS. |

See [`.env.example`](./.env.example) for a starting template.

## Import Format

The importer accepts spreadsheet and CSV data and matches common aliases for these fields:

- Contact name: `Name`, `Doctor Name`, or `Contact Name`
- Business name: `Gym/Studio Name`, `Clinic Name`, `Hospital Name`, `Shop Name`, or `Academy Name`
- Phone: `Phone`, `Mobile`, `Mobile Number`, or `WhatsApp Number`
- Niche: `Niche Name` or `Niche`
- Status: `Lead Status` or `Status`
- Lead metadata: `Lead ID`, `Niche ID`, and `Rating`

Valid Indian phone numbers contain 10 digits or a 12-digit `91`-prefixed number. Importing also removes duplicate phone numbers and ignores an existing `WhatsApp Pitch` column.

## Message Placeholders

Messages support square-bracket and curly-bracket placeholders, including:

- `[Name]`, `[Full Name]`, or `{firstName}`
- `[Clinic Name]`, `[Clinic]`, or `{clinicName}`
- `[Gym Name]`, `[Studio Name]`, `[Academy Name]`
- `[Niche Name]` or `[Niche]`
- `[gym/studio/clinic]`
- `[Product]` or `{product}`

## Vercel Deployment

Deploy the repository on Vercel with the Vite framework preset, then add:

```dotenv
SUPABASE_URL=https://YOUR-PROJECT-REF.supabase.co
SUPABASE_SERVICE_ROLE_KEY=YOUR_SUPABASE_SERVICE_ROLE_KEY
JWT_SECRET=YOUR_LONG_RANDOM_SECRET
FRONTEND_ORIGIN=https://YOUR-APP.vercel.app
VITE_API_BASE_URL=
```

The repository's `vercel.json` allows up to 30 seconds for serverless functions under `api/**/*.js`.

After deployment:

1. Open `/api/health` and verify `{"ok":true}`.
2. Open the app and create an account.
3. Add or import contacts.
4. Open the app in a different session to confirm Supabase persistence.

Complete instructions are in [`VERCEL_DEPLOY_SUPABASE.md`](./VERCEL_DEPLOY_SUPABASE.md).

## Safety and Usage

This tool creates WhatsApp links and opens them in the user's browser. It does not send messages without user action. Follow applicable outreach, privacy, and anti-spam requirements, and only contact people where permitted.

## License

No license file is currently included. All rights remain with the repository owner unless an open-source license is added.

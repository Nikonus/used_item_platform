# Used Items Hub

A community marketplace for buying, selling, and renting pre-owned items. Built with React, TypeScript, Vite, and Supabase.

## Features

- Email/password authentication and Google OAuth
- User profiles and KYC document workflow
- Create, edit, browse, and manage item listings
- Item image storage, search, and category filters
- Cart, checkout, and order history
- Pickup and delivery OTP verification
- Order status timeline and tracking UI
- Google Maps address and distance helpers

> Payment handling is currently a mock transaction workflow. Configure and test Supabase policies before treating this as a live marketplace.

## Tech stack

| Area | Technology |
|---|---|
| Frontend | React 19, TypeScript |
| Build tooling | Vite 7 |
| Backend services | Supabase Auth, Postgres, Storage |
| Routing | React Router 7 |
| Maps | Google Maps APIs (optional) |

## Repository layout

```text
.
├── public/                 # Static assets
├── src/
│   ├── components/         # Shared UI components
│   ├── context/            # Authentication and cart providers
│   ├── lib/                # Supabase client and domain utilities
│   ├── pages/              # Route-level screens
│   ├── routes/             # Route guards
│   ├── assets/             # Imported frontend assets
│   ├── App.tsx
│   ├── main.tsx            # Application entry and route composition
│   └── index.css
├── docs/DEPLOYMENT.md      # Deployment runbook
├── supabase-schema.sql     # Database schema
├── package.json
├── vite.config.ts
└── vercel.json
```

## Requirements

- Node.js 20.19+ or 22.12+
- npm
- A Supabase project
- Google Maps API key only if map-dependent features are used

## Local setup

```bash
git clone https://github.com/Nikonus/used_item_platform.git
cd used_item_platform
npm ci
cp .env.example .env
```

Fill `.env` with your Supabase URL and anon key. The Google Maps key is optional. Then run:

```bash
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`).

## Database and storage setup

1. Create a Supabase project.
2. Run [`supabase-schema.sql`](./supabase-schema.sql) in the Supabase SQL editor.
3. Create the storage buckets required by the application (`kyc_documents` as private and `item_images` according to the policies in your deployment setup).
4. Review and test Row Level Security policies for every table and bucket. Never expose a Supabase `service_role` key in frontend environment variables.

## Scripts

| Command | Purpose |
|---|---|
| `npm run dev` | Start Vite development server |
| `npm run build` | Type-check and create production build |
| `npm run lint` | Run ESLint |
| `npm run preview` | Preview production build locally |

## Deployment

See [`docs/DEPLOYMENT.md`](./docs/DEPLOYMENT.md). Configure the Vercel project root as the repository root and add the required `VITE_` environment variables.

## Current limitations

- Payment integration is mocked; no real payment gateway is configured.
- External Supabase configuration, storage permissions, OAuth redirects, and RLS must be validated in the target project.
- Automated tests are not yet included.

## License

No license file is currently included. Add a license before granting others permission to reuse or distribute this project.

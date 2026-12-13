# RAILNOVA — Rail Travel Workspace

RAILNOVA is a responsive rail-travel web application concept that brings journey discovery, trip management, travel-day information, services and account support into one interface.

## Why RAILNOVA?

Rail journeys involve multiple steps and information areas. RAILNOVA explores a unified experience that helps travellers move between planning a journey and managing the trip. The application is deliberately transparent about data it cannot yet obtain from an authorised railway provider.

## Main application areas

- **Explore:** entry point for discovering rail journeys.
- **Trips:** space for a traveller's trip-related information.
- **Travel day:** journey-day experience and related information.
- **Services:** access to supporting travel services.
- **Account:** user account experience.
- **Help:** support and assistance entry points.

The availability of live train search, fares, seats, PNR and ticketing depends on authorised railway-provider integrations; these are not claimed as active.

## Technology stack

| Technology | Role |
|---|---|
| Next.js 15 | React application framework and server routes |
| React 19 | User interface |
| TypeScript | Type-safe application code |
| Supabase Auth | Authentication when configured |
| Supabase PostgreSQL | Application data layer with Row Level Security |
| Framer Motion | UI transitions |
| Lucide React | Interface icons |
| Vercel | Web deployment |

## Architecture and security

- Next.js Route Handlers are intended for server-side operations.
- Supabase access should be protected by Row Level Security.
- Secrets must remain server-side and must never be placed in `NEXT_PUBLIC_*` variables.
- Railway schedules, availability, bookings and payments must come from authorised provider APIs.
- Payment outcomes must be confirmed through trusted server-side verification and signed webhooks, not a browser-only success state.

## Run locally

Requirements: Node.js 20 or 22 and npm.

```bash
git clone https://github.com/Srujan3208/railnova.git
cd railnova
npm install
cp .env.example .env.local
```

Add the Supabase project URL and anon/publishable key to the local environment file, then run:

```bash
npm run dev
```

Open http://localhost:3000.

Apply the SQL migration in `supabase/migrations/` when using the database. Configure authentication providers and redirect URLs in Supabase before enabling sign-in.

## Live website

- **Application:** https://railnova-phi.vercel.app/
- **Portfolio overview:** https://srujan-portfolio-dun.vercel.app/projects/railnova/

## Current limitations

This deployment does not represent a live railway inventory or ticketing integration. Do not rely on it for actual train schedules, seat availability, fare quotes, bookings, PNR status or payment confirmation until authorised services are connected and verified.

## Roadmap

1. Integrate an authorised railway data provider.
2. Implement journey search and timestamped fare/availability responses.
3. Add booking holds, idempotent booking operations and PNR lifecycle.
4. Add secure payment checkout, webhook verification and reconciliation.
5. Add notifications, audit logs, monitoring and load tests.

## Author

**Srujan** · [GitHub](https://github.com/Srujan3208)

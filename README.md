# TechUrja 2K26

Website for TechUrja 2K26, a college tech festival, with a cyberpunk theme. Visitors browse the events and teams register online.

## What's on it

- Home page with the timeline, events, venue, FAQ and a registration section.
- A page for every event with rules, timing, venue and coordinators, plus special pages for Robowars and the school events.
- Registration for each event, with team members and a payment screenshot.
- Rulebook, team and 2025 archive pages.

## Stack

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, Framer Motion, Spline for 3D, and Zod to check the forms. Set up for Netlify.

## Run it

```bash
npm install
npm run dev      # http://localhost:3000
npm run build
npm run lint
```

To save registrations, set these in `.env`:

| Variable | What it is |
|---|---|
| `FTP_HOST` | File server address |
| `FTP_USER` | User name |
| `FTP_PASSWORD` | Password |

## How registration works

1. `POST /api/register` checks the form and that the event still has places.
2. The details and payment screenshot are saved to the file server over FTP. This app has no database.
3. The organisers work through them in [admin-techurja](https://github.com/atreyakamat/admin-techurja).

Events are in `src/lib/event-data.ts`, limits in `src/lib/registration-caps.ts` and organisers in `src/lib/team-data.ts`.

Some files in `docs/` describe an earlier plan that used MySQL and Prisma.

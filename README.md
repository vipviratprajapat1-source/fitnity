# Fitnity

Fitnity is a single-project Next.js fitness platform with authentication, analytics, workouts, nutrition tracking, AI tools, social features, progress tracking, PWA support, and seeded demo data. The app now uses Prisma with MongoDB Atlas so it deploys cleanly on Vercel with one `DATABASE_URL`.

## Stack

- Next.js 16 App Router
- TypeScript
- Tailwind CSS 4
- Framer Motion
- Prisma 6.19
- MongoDB Atlas
- NextAuth credentials auth with JWT sessions
- Zustand
- Recharts

## What's included

- Landing page with hero, stats, testimonials, pricing, FAQ, and CTAs
- Protected dashboard with calories, streaks, hydration, sleep, XP, charts, missions, and leaderboard
- Workout system with exercise library, filters, videos, drag-and-drop builder, favorites, and workout logging
- AI lab with workout generation, meal planning, chatbot guidance, and recommendation flows
- Nutrition tracking with macros, meal plans, water logging, sleep logging, barcode UI, and Indian food presets
- Social feed with posts, likes, comments, follows, and profile pages
- Challenges, XP, achievements, streaks, missions, and leaderboard rewards
- Progress charts, measurements, transformation gallery, and share-card generation
- Settings, onboarding, theme switching, browser notifications, install prompt, and offline page

## Quick start

1. Install dependencies:

```bash
npm install
```

2. Create `.env` from `.env.example` and set a real MongoDB Atlas connection string in `DATABASE_URL`.

3. Push the Prisma schema and seed the app:

```bash
npm run db:push
npm run db:seed
```

4. Start the app:

```bash
npm run dev
```

5. Open [http://localhost:3000](http://localhost:3000)

Demo account:

- Email: `demo@fitnity.app`
- Password: `demo12345`

## Environment

Required:

- `DATABASE_URL`
- `NEXTAUTH_SECRET`
- `NEXTAUTH_URL`

Optional:

- `OPENAI_API_KEY`
- `OPENAI_MODEL`

Important notes:

- `DATABASE_URL` should point to MongoDB Atlas. Prisma's MongoDB connector relies on replica-set support for transactions, and Atlas provides that by default.
- If `OPENAI_API_KEY` is missing, the AI features return local mock responses.
- The app keeps NextAuth sessions in JWTs, so production auth does not depend on a SQL session table.

## Useful scripts

```bash
npm run dev
npm run lint
npm run build
npm run db:push
npm run db:seed
npm run db:reset
```

`npm run db:reset` re-pushes the current Prisma schema and reseeds the collections.

## Vercel deployment

1. Push the repo to GitHub.
2. Import the repo into Vercel.
3. Add environment variables:

- `DATABASE_URL`
- `NEXTAUTH_SECRET`
- `NEXTAUTH_URL`
- `OPENAI_API_KEY` optional
- `OPENAI_MODEL` optional

4. Use `npm run build` as the build command.
5. Before first production traffic, run `npx prisma db push` against the production database.
6. If you want seeded demo content in production, run `npm run db:seed` intentionally after the schema is pushed.

## Netlify / Render / other hosts

- Use the same environment variables
- Point `DATABASE_URL` at MongoDB Atlas
- Run `npm run build` as the build command
- Run `npx prisma db push` before serving production traffic

## Project structure

```text
app/
  (marketing)/
  (auth)/
  (app)/
  api/
components/
  ai/
  auth/
  charts/
  dashboard/
  landing/
  layout/
  nutrition/
  onboarding/
  progress/
  social/
  ui/
  workouts/
lib/
  actions/
  ai/
  auth.ts
  db.ts
  gamification.ts
prisma/
  schema.prisma
  seed.ts
public/
```

## Notes

- The app is intentionally a single Next.js project with UI and server logic together.
- Social, nutrition, workout, challenge, and progress actions all mutate real Prisma-backed MongoDB data.
- Achievement share cards are generated at `/api/share/achievement/[slug]`.

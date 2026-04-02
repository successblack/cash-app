# Cash App

A modern cash transfer application built with Next.js 15, Tailwind CSS, Supabase.

## Quick Start (Local)

```bash
npm install
npm run dev
```

Open http://localhost:3000

## Production Deploy (Vercel - Recommended)

1. Setup Supabase: https://supabase.com/dashboard (new project) → SQL Editor → Run scripts/supabase.sql
2. `npm run build` (test)
3. Git push to GitHub
4. Vercel: `npm i -g vercel`, `vercel login`, `vercel --prod`
5. Add env vars in Vercel dashboard (from .env.example)

Live URL: From Vercel deployment.

## Scripts
- `npm run dev` - Development
- `npm run build` - Production build
- `npm run start` - Production server
- `npm run lint` - Lint code

## Backend
Uses Supabase (users/transactions). Falls back to local mocks if no env vars.


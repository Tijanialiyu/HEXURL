# HEXURL

HEXURL is a mobile-first link management and analytics workspace built with static GitHub Pages hosting and Supabase Auth + Postgres.

## Features
- Email/password account registration and sign-in
- Private per-user link inventory with Row Level Security
- Short-link creation with optional custom slugs
- Public redirect tracking through a database RPC
- QR code generation, copy, pause/reactivate and delete
- Click totals and founder-only overview RPC
- Dark/light display preference
- Responsive dashboard

## Deployment
GitHub Pages: publish the `main` branch from the root folder.

Supabase project: `cbcshdqyqjkcqmpqqixr`.

The browser uses a Supabase publishable key only. Never place a Supabase secret or service-role key in this repository.

## Founder setup
After creating your account, add your Auth user UUID to `public.hex_admins` from the Supabase SQL editor. The Admin Console is gated by a database function and the table has RLS enabled with no client policies.

## Redirects
Use `https://tijanialiyu.github.io/HEXURL/?go=YOUR_SLUG`. Direct `/YOUR_SLUG` paths are handled by the GitHub Pages 404 router.

## Footer
99% ___ by TIJANI ALIYU / HEXWHISPER X CYBERCODECLOWN / [ACCESS X GRANTED]

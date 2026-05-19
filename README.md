# Yug Mobile Surat — Website + Admin Panel

iPhone retail + repair shop in Hirabaugh, Surat. This bundle contains:

- **Public website** (`public/`) — static HTML/CSS/JS, no build step.
- **Admin panel** (`admin/`) — React + Vite. Manage products, services, inquiries, site content.
- **Database** (`db/`) — Supabase SQL: schema + seed data.
- **Docs** (`docs/`) — extra notes.

## Quick start (local)

You need [Node.js](https://nodejs.org/) (v18+) and any static file server.

```bash
# 1. Public site — serves at http://localhost:3000
npx serve public -p 3000

# 2. Admin panel — installs once, then serves at http://localhost:5173/admin/
cd admin
npm install
npm run dev
```

Open the admin at **http://localhost:5173/admin/**. Sign-in is in **demo mode**: any email/password works, the form pre-fills `admin@yugmobile.in` / `changeme123`. All admin changes persist in your browser's `localStorage` until you connect Supabase.

The public site reads the same sample data (5 iPhones, services, testimonials, business info) from `public/js/fixtures.js`. With no internet or Supabase setup, the site is fully browsable.

## Going live (Supabase + Vercel)

When the owner is ready to make this real:

1. **Supabase**
   - Create a project at https://app.supabase.com.
   - SQL editor → paste `db/setup.sql` → run. Then paste `db/seed.sql` → run.
   - Project Settings → API: copy `URL`, `anon key`, `service role key`.
   - Bootstrap the admin user (see `db/README.md` — Auth dashboard → Add user → then `insert into admin_users …`).

2. **Public site** — open `public/js/config.js` and paste the Supabase URL + anon key.
3. **Admin** — create `admin/.env` with `VITE_SUPABASE_URL=…` and `VITE_SUPABASE_ANON_KEY=…`, then `npm run build`.
4. **Vercel** — connect this repo as a project. Set the same env vars + `CALLMEBOT_API_KEY` / `CALLMEBOT_PHONE` in Vercel project settings. Deploy.
5. **GoDaddy domain** — point DNS A/AAAA records (or CNAME) to Vercel's targets.

A full DEPLOYMENT.md is on the to-do list; for now `db/README.md` covers the database side.

## What's included vs. not

✅ Included:
- All public site pages (home / shop / product / services / sell / about / contact / blog / 404 / thank-you)
- Full product detail page with grouped specs, trust strip, related products, mobile sticky action bar, SEO JSON-LD
- 5 sample iPhones with color-matched SVG placeholders (front / back / angle views)
- Admin app with full Products CRUD, Services CRUD, Inquiries inbox, Sell requests inbox, Site content editor, Settings (export / reset demo)
- Supabase schema (`db/setup.sql`) with RLS, rate-limit triggers, Storage buckets, indexes
- Seed data (`db/seed.sql`) matching the public-site fixtures
- WhatsApp deep-links throughout (configurable via admin)

⏳ To-do (separate sessions):
- Production Vercel build pipeline + `vercel.json` finalisation
- CallMeBot WhatsApp notification Edge Function (`api/notify-whatsapp.ts`)
- Quill rich-text editor in the admin (currently plain `<textarea>` with HTML)
- Banners / Testimonials / Blog admin pages (schema exists, UI not built)
- Image compression on upload (`browser-image-compression`)
- The real Gadgetize template — current visuals are original CSS, not the purchased template

## Folder map

```
public/              static public site (open public/index.html or `npx serve public`)
admin/               React + Vite admin app (cd admin && npm run dev)
db/                  Supabase SQL — paste into the SQL editor
docs/                extra docs
api/                 placeholder for Vercel Edge Functions
template-source/     drop Gadgetize files here once purchased
.env.example         environment variable template
vercel.json          Vercel config (placeholder)
.claude/launch.json  dev server config used by Claude Code
```

## Business info baked in

- **Name:** Yug Mobile Sales & Service · યુગ મોબાઇલ વેચાણ અને સેવા
- **Owner:** Shubham Kakadiya
- **WhatsApp / Phone:** +91 93751 92752
- **Instagram:** [@yug_mobile_surat](https://www.instagram.com/yug_mobile_surat) · 27.1K+ followers
- **Address:** Shop No 4, Shradha Restorant, Service Road, Vallabhacharya Rd, Purvi Society, Hirabaugh, Surat – 395006
- **Hours:** Mon–Sat 9:00 AM – 9:00 PM · Sun Closed

All of the above is editable from the admin's "Site content" page; nothing is hardcoded in the layout.

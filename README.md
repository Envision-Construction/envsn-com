# envsn.com

Self-managed marketing site for Envision Construction. Replaces the previous HSS-hosted WordPress + Divi build with a Vercel-deployed Next.js app backed by Sanity CMS.

**Live:** https://envsn.com redirects to https://www.envsn.com and serves this app from Vercel (checked 2027-01-01). Cutover is complete; the owner must confirm its exact date. See [Migration plan](#migration-plan).
**Stack:** Next.js 16 (App Router) · TypeScript · Tailwind CSS v4 · Sanity Studio (embedded at `/studio`) · Resend (contact form) · Cloudflare Turnstile (CAPTCHA)
**Hosting:** Vercel
**DNS:** GoDaddy (no Cloudflare in the path — see decision log)

---

## Quick start

```bash
git clone git@github.com:Envision-Construction/envsn-com.git
cd envsn-com
npm install
# create .env.local with the variables listed under "Environment variables"
npm run dev
```

- Site: http://localhost:3000
- Studio: http://localhost:3000/studio (Google Workspace sign-in via Sanity)

## Project structure

```
envsn-com/
├─ sanity.config.ts             # Studio config — schema list, plugins, /studio basePath
├─ src/
│  ├─ app/
│  │  ├─ layout.tsx             # Root layout — global metadata + viewport
│  │  ├─ icon.png, apple-icon.png, favicon.ico  # Site icons (Next file conventions)
│  │  ├─ (site)/                # Public pages, wrapped in the site Header and Footer
│  │  │  ├─ layout.tsx
│  │  │  ├─ page.tsx            # Home (data from Sanity homePage singleton)
│  │  │  └─ pre-construction/   # /pre-construction route
│  │  ├─ studio/[[...tool]]/    # Embedded Sanity Studio at /studio
│  │  └─ actions/
│  │     └─ contact.ts          # Contact form server action (Resend + Turnstile)
│  ├─ components/               # Header, Footer, ContactForm and the page sections
│  └─ sanity/
│     ├─ env.ts                 # Env var validation
│     ├─ client.ts              # Read-only Sanity client (CDN-cached)
│     ├─ queries.ts             # GROQ queries for the two pages and the footer
│     ├─ image.ts               # @sanity/image-url builder (no page calls it yet)
│     └─ schemas/
│        ├─ index.ts            # Schema barrel
│        ├─ siteSettings.ts     # Singleton — logo, address, email, etc.
│        ├─ homePage.ts         # Singleton: home page content model (partly rendered)
│        ├─ preConstructionPage.ts  # Singleton
│        ├─ teamMember.ts       # Repeatable — Avi, David, Zach, Adam, Donald
│        └─ sector.ts           # Repeatable — Multifamily, Hospitality, etc.
├─ public/                      # Static images (uploads/) and videos served as-is
└─ .env.local                   # Local secrets (gitignored)
```

## Environment variables

These are the variables you set. `src/app/actions/contact.ts` also reads `VERCEL_PROJECT_PRODUCTION_URL`, which Vercel provides for the inquiry email logo origin when `NEXT_PUBLIC_SITE_URL` is unset; if neither is set, it uses `https://envsn-com.vercel.app`. No `.env.example` is committed (`.gitignore` ignores every `.env*` file). Every build needs `NEXT_PUBLIC_SANITY_PROJECT_ID` and `NEXT_PUBLIC_SANITY_DATASET`: `src/sanity/env.ts` throws at import without them. The contact form also needs the two Turnstile keys, the Resend key and the two lead addresses: without the site key it shows "CAPTCHA not configured", without the secret every submission fails the CAPTCHA check, and without the Resend key or an address it answers "not yet configured".

| Variable | Required for | Where to get it |
|---|---|---|
| `NEXT_PUBLIC_SANITY_PROJECT_ID` | All site builds | Sanity → Manage → Project (`1p12t4ew`) |
| `NEXT_PUBLIC_SANITY_DATASET` | All site builds | `production` |
| `NEXT_PUBLIC_SANITY_API_VERSION` | Optional | Defaults to `2024-10-01` (`src/sanity/env.ts`) |
| `SANITY_API_TOKEN` | Nothing yet: no code reads it (draft mode is not built) | sanity.io/manage → API → Tokens |
| `RESEND_API_KEY` | Contact form | resend.com (verify envsn.com sending domain first) |
| `LEADS_EMAIL_TO` | Contact form | Currently `dtomic@envsn.com`; will move to `leads@envsn.com` |
| `LEADS_EMAIL_FROM` | Contact form | `noreply@envsn.com` (must be verified at Resend) |
| `NEXT_PUBLIC_TURNSTILE_SITE_KEY` | Contact form | Cloudflare → Turnstile → Add site |
| `TURNSTILE_SECRET_KEY` | Contact form | Same — server-side counterpart |
| `LEADS_EMAIL_TO_<SOURCE>`, `LEADS_EMAIL_FROM_<SOURCE>` | Optional per-form override | `<SOURCE>` is the form's `source` uppercased with non-alphanumerics removed: `CONSTRUCTION` (home), `PRECONSTRUCTION` (pre-construction). Unset falls back to the two defaults above |
| `NEXT_PUBLIC_SITE_URL` | Optional | Site origin. The root layout uses it for metadata (default `https://envsn.com`); the inquiry email uses it for its logo link (default: Vercel's production URL) |

## Content editing

Sanity holds the content model, but the site renders only some of its fields and also uses content defined in code. The model is defined in `src/sanity/schemas/`; edit content records at `https://envsn.com/studio` (production) or `http://localhost:3000/studio` (local). A field being available in Studio or fetched by a query does not mean it appears on the site.

Content model singletons (one of each, never delete):

- **Site Settings**: the schema includes logos, favicon, contact details and careers URL. Only `contactPhone` and `address` currently affect the site, through `src/components/Footer.tsx`. The fetched `contactEmail` is not rendered. Header and mobile logos are defined in `src/components/Header.tsx` and `src/components/MobileMenu.tsx`; the footer logo is defined in `src/components/Footer.tsx`. Site icons come from `src/app/icon.png`, `src/app/apple-icon.png` and `src/app/favicon.ico`. The careers URL is hard-coded in both `src/components/Header.tsx` (also passed to `MobileMenu`) and `src/components/SearchOverlay.tsx`; the schema also has an unused `careersUrl` initial value. Changing these unused Site Settings fields in Studio has no effect on the site.
- **Home Page**: the model organizes fields by Hero / About / Diversity / Technology / Expertise / People / Contact / SEO. The page reads selected fields in `src/app/(site)/page.tsx`. The hero heading lives in `src/components/HeroTagline.tsx`; the testimonial and contact paragraph live in `src/app/(site)/page.tsx`. The contact heading does read `contactHeading`, but the contact paragraph does not read `contactBody`.
- **Pre-Construction Page**: the model includes hero, service cards, closing CTA and SEO fields. `src/app/(site)/pre-construction/page.tsx` selects CMS services when present, otherwise its four fallback cards. `src/components/PreconSites.tsx` renders titles and video/poster URLs, but does not read the CMS card fields `eyebrow`, `headingLine1` or `body`. Expanded first-line headings and paragraphs use `headingBold`, `headingRest` and `bodyParagraphs`, supplied by the fallback cards rather than those CMS fields. Even `headingLine2` appears only when `headingBold` or `headingRest` is present, so the fetched CMS service fields alone do not produce the expanded heading or body.

Repeatable types:

- **Team Members** — name, role, photo, optional bio, display order
- **Sectors** — name, icon, short description, display order (Multifamily / Hospitality / Industrial / Site Development / Self Storage / Retail)

## Deployment

The site auto-deploys to Vercel on every push to `main`. These are production deployments on the company domain, which already serves this app. Each pull request gets its own preview URL.

Vercel team: [`envision-construction`](https://vercel.com/envision-construction)

### Original first-time setup (already completed for production)

1. In Vercel, **Import Project** → select this GitHub repo
2. Framework Preset: Next.js (auto-detected)
3. Add the env vars from [Environment variables](#environment-variables) to **Project Settings → Environment Variables**
4. Set custom domain `envsn.com` in **Project Settings → Domains** — Vercel will tell you what DNS record to add at GoDaddy

### Cutover from HSS to Vercel (complete)

Checked 2027-01-01: `envsn.com` resolves to `216.198.79.1` and returns a Vercel redirect to `https://www.envsn.com/`. The latter returns HTTP 200 from Vercel with the same ETag as `https://envsn-com.vercel.app`. The company domain already serves this app. The exact cutover date remains for the owner to confirm.

Historical cutover plan: Phase 4 called for changing the `envsn.com` A record at GoDaddy from HSS's IP (`205.174.26.54`) to the edge IP shown by Vercel during domain setup. The plan recorded that TTL had already been lowered. This is migration history, not an instruction to change DNS now.

## Migration plan

The original plan referenced these files under `~/Downloads/` on the migration author's machine. They are not in this repository and were absent on this verification host on 2027-01-01; obtain the original records from the owner if needed:

- `ENVSN_DOT_COM_MIGRATION_PLAN.md`: phase-by-phase plan
- `ENVSN_DOT_COM_PHASE_0_RECON.md`: DNS audit, site inventory, brand alignment gaps
- `envsn_site_mirror/MANIFEST.md`: captured HTML, CSS, media, and screenshots from the legacy site (~470 MB)

Historical phase outline, with observed deployment status updated on 2027-01-01:

1. **Phase 0 (recorded complete)**: Recon, asset mirror, vendor identification (HSS).
2. **Phase 1 (skipped)**: DNS migration to Cloudflare. We chose to keep DNS at GoDaddy.
3. **Phase 2 (site deployed)**: Build new site on Vercel + Sanity. Previously recorded as "in progress"; the app is now live, with the CMS rendering limitations described above.
4. **Phase 3 (owner confirmation needed)**: Content migration, originally scoped as light with only two pages of source content. Serving the app does not establish full content acceptance.
5. **Phase 4 (cutover complete)**: Originally planned as one A-record change at GoDaddy. Live routing is confirmed; the owner must confirm the cutover date.
6. **Phase 5-6 (owner confirmation needed)**: Stabilize and offboard HSS. Live routing does not establish vendor offboarding or stabilization completion.

## Decision log

- **2026-06-03** — Stack chosen: Next.js + Sanity + Resend, hosted on Vercel. DNS stays at GoDaddy.
- **2026-06-03** — Visual direction: 1:1 replica of legacy site. No brand refresh in this migration.
- **2026-06-03** — Form approach: single Vercel server action + Resend + Turnstile + honeypot. Drop both Gravity Forms and HubSpot embed.
- **2026-06-03** — GitHub repo created in `Envision-Construction` org.

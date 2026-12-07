# robfrew.com

Rob Frew's personal and freelance site. Next.js 16 App Router, React 19, TypeScript, Tailwind CSS 4,
Stripe. Hosted on Vercel; `main` is production, PRs get preview deployments. GitHub `rfrew/robfrew-website`.

## Layout
- `app/` pages: home, about, work, work/[slug], skills, resume, contact, pay, pay/success.
- `app/api/checkout` creates Stripe Checkout sessions (fixed packages from `data/services.ts`, plus a
  custom amount with memo). `app/api/stripe/webhook` verifies signatures; keep that intact.
- `app/api/contact` sends via Resend and blocks spam with a honeypot, a timing check, a no-spaces check and
  Cloudflare Turnstile. Real Turnstile keys exist only in Vercel Production; preview and local use
  Cloudflare's always-pass test keys from `.env.example`.
- `data/*.ts` (experience, projects, services, skills) are the single sources for site content and prices.
- `docs/` holds the original design system, content strategy and sitemap; follow them for new sections.
- `/traction/*` paths are permanent redirects to tractionforagents.com and are linked from the app stores.
  Never remove or rename them.

## Working here
- Check before committing: `npm run lint` and `npx tsc --noEmit`. `npm run build` may fail offline on the
  font download; that is not a code error.
- Next.js 16 differs from older versions. When unsure of an API, read `node_modules/next/dist/docs/`.
- Every page exports `metadata`. Server Components by default. No new dependencies without a clear need.
- Secrets live only in Vercel and `.env.local`; never commit keys.

## Unattended runs
Change requests may arrive by email and run without a human present. Keep to the request, commit on the
task branch, never push or deploy; a PR is opened for Rob to review.

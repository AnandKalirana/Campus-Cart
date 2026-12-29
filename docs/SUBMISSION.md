# Submission pack: Option A, Campus Cart

## 1. Did we build what was asked?
Checked against the code in this repository on 2026-12-04. "Evidence" is where to look and what verified it.

| Requirement | Status | Evidence |
|---|---|---|
| User accounts with registration and login | Done | `src/app/(auth)/*`, `src/services/auth-service.ts`, Auth.js credentials + scrypt passwords, email verification and password reset. Integration tests in `auth-service.integration.test.ts` |
| Post a listing with photos, price and description | Done | `/sell`, `src/services/listing-service.ts`, `src/lib/images.ts` (photos re-encoded to WebP, EXIF removed, private bucket). Real upload to Neon storage was tested by the owner |
| Browse, search and filter listings by category | Done | `/marketplace`, `searchListings` (text, category, campus, condition, price, sort, pagination) |
| A way for a buyer to contact the seller | Done | `/messages`, `src/services/messaging-service.ts`; purchase requests (`/api/purchase-requests`) |
| Wishlist or saved items | Done | `/wishlist`, `src/services/wishlist-service.ts` |
| Dashboard where users manage their own listings | Done | `/dashboard`, `/dashboard/listings`, `/sell/[id]/edit` (edit, pause, mark sold, remove) |
| **Skills: full-stack architecture, auth, database design, file uploads, deployment** | Code: done. **Deployment: not confirmed** | See section 3 |
| Live deployed link | https://campuscart-beta.vercel.app/ (reported live by the owner) | `docs/GO_LIVE.md` |
| Public code repository | Done (repository is public) | See the checklist below |

Beyond the brief: admin and moderation, reporting, account export and deletion, rate limiting, Turnstile bot protection, audit log, security headers, CI with secret scanning and dependency audit.

## 2. Honest limits (say these yourself; do not let a reviewer find them)
- **Email has not been tested end to end.** Drivers are unit-tested with a fake provider; the first real send is `npm run mail:test` (`docs/EMAIL_SETUP.md`).
- **Turnstile** has only been tested with a fake verifier, not the real Cloudflare widget.
- **No performance measurements** (Lighthouse, load) and **no monitoring or backup restore drill**.
- **No committed end-to-end browser suite.** 126 automated tests are unit and database-integration; browser runs were done by hand with throwaway scripts.
- **Legal pages are drafts** with placeholders, not reviewed.
- Nothing here is a security certification. The honest checklist is `docs/PRELAUNCH_REPORT.md`.

## 3. Submission checklist
- [ ] Merge open PRs #35, #36, #37 (and #39 once green) so `main` is the version you submit.
- [ ] Deploy with `docs/GO_LIVE.md`; run its section 5 checks on the live URL.
- [ ] **Live link works in a private/incognito window** (no login needed for browsing).
- [ ] Repository link opens while logged out of GitHub.
- [ ] `git ls-files` shows no `.env*` file except `.env.example` (checked; CI gitleaks also passes).
- [ ] README has the live link and a short "how to run it" (already has setup steps).
- [ ] Put the live URL in the repo's *About* box.
- [ ] Reflection written in your own words (draft below).
- [ ] Walkthrough: you can open each file in section 5 and explain it without notes.
- [ ] Optional: a demo account for the reviewer (a throwaway student account, never your real one; never an admin).

## 4. Reflection (draft: rewrite it in your own voice, keep only what is true for you)

**What I built.** Campus Cart, a marketplace where students at the same campus buy and sell used items. Students register and verify their email, post listings with photos, browse and filter by category and campus, save items, message sellers and send purchase requests (no payments). Sellers manage listings and offers from a dashboard. It runs on Next.js 16, React 19, TypeScript, Tailwind, Prisma 7 and PostgreSQL on Neon, with Auth.js for sessions, deployed on Vercel.

**What broke, and what I learned.**
- CI failed because I used a Prisma command-line flag that does not exist in Prisma 7. I learned to read the version's docs instead of assuming.
- The dependency audit blocked a merge over a high-severity advisory deep inside a Prisma dependency; I pinned a fixed version with an `overrides` entry.
- The secret scanner flagged a fake secret in a test. I generate it at runtime now. Scanners read every commit, so you cannot fix it with a later commit.
- A scheduled-cleanup route was being executed at build time. I learned how Next.js decides whether a route is dynamic.
- The campus switcher looked like it worked but only saved to the browser; the server never knew. I found it by using the app as a user, not from tests.
- Accept and Reject looked dead because the page ignored error responses. Now it shows the reason.
- Migrations failed to connect because I ran them through the pooled database host; they need the direct one.

**What I would do differently.** Write the browser tests into the repository from the first feature instead of throwaway scripts. Decide server-side versus browser-side state (like the campus choice) at design time. Set up the email provider and the deployment earlier, since they are the parts that fail in surprising ways. Measure performance before polishing the UI.

## 5. Walkthrough preparation
You will be asked to explain your own code. Open each file, read it once, and be able to say what it does and why. Do not memorise this table; understand it.

| Likely question | Where to look | The idea to explain |
|---|---|---|
| What happens when someone registers and logs in? | `src/app/(auth)/actions.ts`, `src/services/auth-service.ts`, `src/auth.ts` | Form to server action, Zod validates, service creates the user, password hashed with scrypt (`src/lib/auth/password.ts`), session is a signed JWT cookie that lasts 7 days; a `sessionVersion` number lets us sign someone out everywhere |
| How do you stop one user editing another's listing? | `src/services/listing-service.ts` (`getOwnedListing`, `changeListingStatus`) | The seller id comes from the session, never the request; queries include `sellerId`, and a stranger gets "not found" |
| How do photo uploads work? | `src/lib/images.ts`, `src/lib/storage.ts`, `/api/listings/[id]/images`, `/api/images/[id]` | Server decodes and re-encodes with sharp (WebP, 1600px max, metadata stripped), stores in a private bucket, and serves through a route that applies the listing's visibility rules |
| How do search and filters work? | `searchListings` in `listing-service.ts`, `src/lib/validation/listing.ts` | URL query params are validated with Zod, turned into one Prisma `where`, paginated; filters live in the URL so results are shareable |
| How does the campus picker work? | `src/lib/campus-store.tsx`, `campus-cookie.ts`, `marketplace/page.tsx` | Choice is a cookie so the server can filter; URL param overrides the cookie; unknown values are ignored |
| How do purchase requests work? | `src/services/purchase-request-service.ts`, `src/lib/offer-status.ts` | A small state machine (pending, accepted, declined, cancelled, completed); transitions checked on the server; "seen" is a timestamp; marking sold completes the accepted offer |
| Why a rate limiter in the database? | `src/lib/rate-limit/*`, `docs/RATE_LIMITING.md` | Serverless instances do not share memory, so counters live in Postgres with one atomic upsert; keys are hashed so no raw IPs or emails are stored |
| Why Turnstile, and why "fail closed"? | `src/lib/turnstile.ts` | Bots hit sign-up; if the check cannot run in production we refuse rather than let everyone through |
| How is the database designed? | `prisma/schema.prisma` (15 models) | Foreign keys with cascades, unique constraints (one offer per buyer per listing), indexes for the queries we run |
| How do you know it works? | `npm test`, `.github/workflows/ci.yml` | 126 tests (unit plus real Postgres), CI runs migrations from scratch, typecheck, lint, build, audit and secret scan. Say what is not tested (section 2) |
| How is it deployed? | `docs/GO_LIVE.md`, `vercel.json` | Vercel builds the app, Neon hosts the data, secrets are environment variables, migrations are a separate deliberate step |
| What would you improve next? | `docs/PRELAUNCH_REPORT.md` | Real email test, performance measurements, monitoring, committed browser tests, notifications for buyers |

A note on honesty: the programme allows AI as a helper, and the walkthrough is how understanding is confirmed. If a reviewer asks about something you did not write or do not follow, say so and explain how you would work it out. That is a much stronger answer than guessing.

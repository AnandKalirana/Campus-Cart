# Go-live runbook (Vercel + Neon)

Do the steps in order. Each has a check, so you know it worked before moving on. For the full variable reference see `docs/DEPLOYMENT.md`; for email see `docs/EMAIL_SETUP.md`.

## 0. Before you deploy
- [ ] Merge the open PRs that belong in the release (migration URL fix, docs, `mail:test`). CI must be green on `main`.
- [ ] Neon migrations are applied: `npm run db:deploy` prints "No pending migrations", and `npx prisma migrate status` is clean.
- [ ] Campuses have email domains, and one admin exists (already done).

## 1. Create the Vercel project
1. vercel.com, then *Add New, Project*, then import `AnandKalirana/Campus-Cart`.
2. Framework preset: **Next.js** (auto-detected). Leave build and install commands at their defaults (`npm install` runs `prisma generate`).
3. **Do not click Deploy yet.** Add the environment variables first (step 2). The Turnstile site key is baked in at *build* time.

## 2. Environment variables (Production)
| Name | Value |
|---|---|
| `DATABASE_URL` | Neon **pooled** connection string (rotated password) |
| `DIRECT_URL` | Neon direct connection string (used only for migrations; harmless to add) |
| `AUTH_SECRET` | New random value for production: `node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"`. Do not reuse the dev one |
| `APP_URL` | The final public URL, e.g. `https://campus-cart.vercel.app` (no trailing slash). **If this is missing, every email link points at localhost** |
| `AWS_ENDPOINT_URL_S3`, `AWS_REGION`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `STORAGE_BUCKET` | Same values you used for the real photo upload test (`neon env pull` writes them) |
| `NEXT_PUBLIC_TURNSTILE_SITE_KEY` | From Cloudflare, step 3 |
| `TURNSTILE_SECRET_KEY` | From Cloudflare, step 3 |
| `CRON_SECRET` | 16+ random characters (same `node -e` command) |
| `MAIL_DRIVER`, `MAIL_FROM`, `BREVO_API_KEY` | From `docs/EMAIL_SETUP.md` |

Never prefix a secret with `NEXT_PUBLIC_`. The only public one is the Turnstile **site** key.

## 3. Cloudflare Turnstile
1. Cloudflare dashboard, then *Turnstile*, then *Add widget*. Hostname: your Vercel domain (add `localhost` only if you want local testing against real keys).
2. Copy the **site key** and **secret** into Vercel.
3. Without these, login and sign-up **refuse in production by design** (fail closed). For a throwaway check only, Cloudflare publishes always-pass test keys (see `.env.example`); never ship those.

## 4. Deploy, then fix `APP_URL` if needed
1. Click *Deploy*. If the first URL differs from the `APP_URL` you guessed, edit `APP_URL`, then *Redeploy*.
2. Optional: add a custom domain later; update `APP_URL` and the Turnstile hostname when you do.

## 5. Verify the live site (copy the results into the submission)
Replace `$URL` with your site.
```bash
curl -s  $URL/api/health            # expect {"ok":true...}
curl -s  $URL/api/health/ready      # expect ok (checks the database)
curl -sI $URL | grep -iE "strict-transport|content-security|x-content-type|referrer-policy|permissions-policy"
curl -sI http://<your-domain>       # expect a redirect to https
```
Then in a browser, on the live site:
- [ ] Home and marketplace load; campus picker changes the listings.
- [ ] Register with a campus-domain email; **the verification email arrives** and its link opens the live site (not localhost).
- [ ] Log in; the Turnstile widget appears and passes.
- [ ] Post a listing **with a photo**; the photo shows on the listing and the marketplace.
- [ ] From a second account: message the seller, save to wishlist, send a purchase request.
- [ ] Seller dashboard: open the offer, accept it; the buyer's dashboard changes from Sent to Seen to Accepted.
- [ ] Forgot password email arrives and works.
- [ ] Vercel, *Cron Jobs*: `rate-limit-cleanup` is listed; after 03:00 UTC its log shows a 200.

## 6. After it is live
- Put the URL in the repository's *About* box (GitHub, the gear icon) and in `README.md`.
- Rotate anything that was ever pasted into chat or logs.
- Turn on Neon backups/point-in-time restore and do one restore into a scratch branch (`docs/DEPLOYMENT.md`, Backups).

## Troubleshooting
| Symptom | Likely cause |
|---|---|
| Build fails with a Prisma or env error | A variable is missing or wrong; names are in the error, values never are |
| Login or sign-up say verification failed | Turnstile keys missing, wrong hostname, or the site key was added after the build (rebuild) |
| 500 on every page | `DATABASE_URL` wrong, or Neon is asleep (retry) |
| Emails never arrive | `MAIL_*` not set (production refuses the `log` driver), or sender not verified at Brevo; check Vercel function logs for `mail_failed` |
| Email links go to localhost | `APP_URL` unset or stale; set it and redeploy |
| Photos fail with 503 | Storage variables missing in Vercel |
| Cron shows 503 | `CRON_SECRET` missing or shorter than 16 characters |

## Known limits of the Vercel free (Hobby) tier
Hobby is meant for non-commercial use, and cron jobs there run at most once a day (ours is daily). Check Vercel's current plan terms before relying on this for anything commercial.

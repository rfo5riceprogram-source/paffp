# Free-tier setup

A walkthrough for standing up the full stack at ₱0 to validate the architecture before committing budget. Roughly 45 minutes.

---

## Read this first

**Rule: no real beneficiary data touches any free-tier service. Synthetic data only.**

This is not caution, it is the terms of service plus RA 10173. Two specifics:

- **Vercel's terms, updated 1 June 2026, permit content on Hobby and trial Pro plans to be used for model training.** There is an opt-out in team settings, but paid Pro is the plan where this is off by default. Uploading citizens' names, birthdates, and photographs to a plan with that clause is a Data Privacy Act problem regardless of what the opt-out toggle says.
- **Vercel Hobby prohibits commercial use**, and Vercel defines that broadly — being paid to build the project makes the deployment commercial even if the site sells nothing. As a paid developer on a government contract, you are outside Hobby's terms from day one.

So: Hobby is fine for proving the architecture with fake data. It is not where this system launches. Budget the $20/month Pro seat before real data exists.

Supabase is different — it explicitly permits commercial use on the free tier, and needs no card. The constraints there are operational, not legal.

---

## What each free tier gives you

| Service                      | Free allowance                                                              | The limit that will actually bite                                                                                                                            |
| ---------------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Supabase Free**            | 500MB database, 1GB file storage, 5GB egress, 50k MAU, 2 projects           | **Projects pause after 7 days of inactivity.** Data survives, but the project goes offline until you resume it from the dashboard. Plan around a quiet week. |
| **Cloudflare R2**            | 10GB storage, 1M Class A ops, 10M Class B ops per month, egress always free | Ops are billed in rounded-up millions. Enabling R2 asks for a card even at zero spend.                                                                       |
| **Vercel Hobby**             | 100GB transfer, 1M function invocations, 1M edge requests                   | Hard caps with no overage — you hit the wall and the deployment pauses until the cycle resets. Plus the licence issues above.                                |
| **Cloudflare Workers/Pages** | 100k requests/day                                                           | A genuine alternative to Hobby: Cloudflare's free tier permits commercial use. Costs you some Next.js setup friction via `@opennextjs/cloudflare`.           |

**On the 500MB database:** your real dataset will not fit. 400k beneficiary rows plus claims, plus trigram indexes, plus the audit log lands somewhere north of 500MB. Seed 10,000 synthetic rows for the free-tier phase — enough to make query performance and pagination honest — and size for Pro when you load real data.

---

## Steps

### 1. Supabase

Sign up at supabase.com, create a project, and **choose Singapore (ap-southeast-1)** — it is the closest region to Bicol and the latency difference from us-east is noticeable in a data-entry UI.

Save the database password somewhere real; it is shown once. From Settings → API collect the project URL, the `anon` key, and the `service_role` key.

The `service_role` key bypasses RLS entirely. It goes in `SUPABASE_SERVICE_ROLE_KEY`, server-side only, never in a `NEXT_PUBLIC_` variable, never in the browser bundle.

Install the CLI and link:

```bash
npm i -g supabase
supabase login
supabase init
supabase link --project-ref <your-ref>
```

**Keep-alive:** add a GitHub Action on a 3-day cron that writes one row to a `heartbeat` table. Without it your project pauses over any quiet week, which is a bad look if a stakeholder opens the demo unannounced.

### 2. Cloudflare R2

From the Cloudflare dashboard, R2 → Create bucket. Name it `rsbsa-proofs-dev`, location Asia-Pacific. You will be asked for a payment method to enable R2 even though you stay inside the free allowance.

**Leave public access disabled.** Every read goes through a short-lived presigned URL generated server-side. A proof photo is a photograph of an identifiable citizen holding cash — it must never be reachable by URL guessing.

Create an API token scoped to Object Read & Write on that bucket only. Collect the account ID, access key id, secret, and the S3 endpoint `https://<account-id>.r2.cloudflarestorage.com`.

Set CORS to allow `PUT` from `http://localhost:3000` and your preview domain, and nothing else.

### 3. Hosting

Push to GitHub — **private repository**, and add `.env*` to `.gitignore` before the first commit.

Import to Vercel, add the environment variables, and in team settings check the model-training toggle now rather than discovering it later. Deploy.

If you would rather avoid the licence question entirely, Cloudflare Pages with `@opennextjs/cloudflare` permits commercial use on its free tier and keeps storage and hosting on one bill.

### 4. Environment

```bash
# Client-safe
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=

# Server only — never prefix these NEXT_PUBLIC_
SUPABASE_SERVICE_ROLE_KEY=
R2_ACCOUNT_ID=
R2_ACCESS_KEY_ID=
R2_SECRET_ACCESS_KEY=
R2_BUCKET=rsbsa-proofs-dev
CLAIM_SLIP_HMAC_SECRET=      # openssl rand -hex 32
```

### 5. Verify before building

Do not skip this. Each check catches a mistake that is painful to find later.

1. Search your deployed JS bundle for the service role key. Finding it means it is public — stop and fix.
2. Try to fetch an R2 object by direct URL. It must 403.
3. Sign in as a low-privilege test user and query a municipality you are not assigned to. Zero rows.
4. Confirm the audit trigger fires on a manual SQL update, and that the actor is recorded.

---

## When to leave the free tier

Move to paid when any of these become true — the first three arrive quickly:

- Real beneficiary data is about to be loaded (**hard stop** — this one is legal, not technical)
- The database passes ~400MB
- More than one person needs deployment access
- You need point-in-time recovery, which the free tier does not offer at all

Target production cost: roughly $70–165/month across Supabase Pro, Vercel Pro, R2, and Cloudflare Pro. Against ₱48,000/month currently.

---

## The one thing to settle in parallel

Ask the agency's Data Protection Officer to classify this data under **Executive Order 119** (signed July 2026), which replaced the old MC 78 framework with a risk-based residency model. Under it, Top Secret and Secret data must remain within Philippine territory; Confidential may be processed offshore with approval and safeguards; Restricted and Open Access data may sit on secure cloud platforms meeting cybersecurity and encryption standards.

Beneficiary payout records are most likely **Restricted**, which would permit Supabase Singapore and R2. But the Joint Oversight Committee co-chaired by DICT and the NSC has 120 days from signing to issue implementing guidelines, so the detail is still moving.

Get the classification in writing before Phase 1. It is the only decision here that is expensive to reverse — everything else is a config change, but a residency ruling against offshore hosting means a different database, and you want to know that before there is a schema to migrate.

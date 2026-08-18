# Build plan

Eight phases. Run one per Claude Code session. Each has a copy-paste prompt and an exit test — do not start the next phase until the exit test passes, because every later phase assumes the earlier guarantees hold.

Phases 1–3 build the parts that are expensive to retrofit: the schema, the audit trail, and the authorization model. Resist the urge to build screens first. The previous system had screens and no audit trail, which is why it is being replaced.

---

## Phase 0 — Repo skeleton

> Initialize a Next.js 15 App Router project with TypeScript strict mode, Tailwind, shadcn/ui, Zod, and Vitest. Set up ESLint and Prettier. Create the folder structure: `app/`, `lib/`, `lib/db/`, `lib/auth/`, `supabase/migrations/`, `tests/`. Add a `.env.example` documenting every variable with a comment on whether it is client-safe. Add a pre-commit hook that fails if any file matches `NEXT_PUBLIC_.*SERVICE_ROLE`. Do not add any application code yet.

**Exit test:** `npm run build` succeeds. `.env.example` exists and no secret is prefixed `NEXT_PUBLIC_`.

---

## Phase 1 — Schema and reference data

> Write the initial Supabase migration for the schema below. Use `numeric(12,2)` for money, `timestamptz` for all times, and Postgres enums for stage and role. Add `CHECK` constraints for every invariant listed. Then write a second migration seeding PSGC reference data for Region V (Bicol), and a third seeding commodities and one program with tranche rates.
>
> Tables: `psgc_regions`, `psgc_provinces`, `psgc_municipalities`, `psgc_barangays`, `commodities`, `programs`, `program_tranches`, `beneficiaries`, `claims`, `distributions`, `claim_slips`, `proofs`, `app_users`, `audit_log`, `export_log`.
>
> Constraints that must exist as database constraints, not application checks:
>
> - `beneficiaries.rsbsa_ref_no` unique, and matching `^\d{2}-\d{2}-\d{2}-\d{3}-\d{6}$`
> - the region/province/municipality/barangay segments of `rsbsa_ref_no` agree with the record's `barangay_psgc` foreign key
> - one active claim per beneficiary per program: partial unique index on `(beneficiary_id, program_id) WHERE stage <> 'voided'`
> - `stage = 'received'` requires `released_by`, `received_at`, and at least one row in `proofs`
> - `stage >= 'for_release'` requires `distribution_id IS NOT NULL`
> - `CHECK (validated_by IS DISTINCT FROM released_by)`
> - `contact_number` matches E.164
>
> Enable the `unaccent` and `pg_trgm` extensions.

**Exit test:** Try to insert a claim with `stage = 'received'` and a null `released_by`. The database must reject it. If the insert succeeds, the constraint is wrong — fix it before moving on.

---

## Phase 2 — Audit trail

> Create an `audit` schema with an append-only `audit_log` table capturing: table name, row id, operation, actor user id, actor role, before JSONB, after JSONB, timestamp, IP, user agent.
>
> Write a generic trigger function that captures the current user from a session-local setting (`app.current_user_id`, set by the server on every request) and attach it to `beneficiaries`, `claims`, `proofs`, `claim_slips`, and `distributions` for INSERT, UPDATE, and DELETE.
>
> Then make it tamper-evident: `REVOKE UPDATE, DELETE ON audit.audit_log FROM` the application role, and add a `BEFORE UPDATE OR DELETE` trigger that raises an exception unconditionally.
>
> The trigger must raise an exception if `app.current_user_id` is not set. An unattributed write fails rather than recording "Unknown".

**Exit test:** Update a claim from a SQL client without setting `app.current_user_id`. It must fail. Then set it, update again, and confirm the audit row has the correct actor and a populated before/after diff. Then try to `DELETE` from the audit log as the app role — it must fail.

This phase is the reason the rebuild exists. Do not accept a partial pass.

---

## Phase 3 — Auth, roles, RLS

> Configure Supabase Auth with email/password and mandatory TOTP MFA for every role. Create an `app_users` table linking `auth.users` to a role and an assigned municipality.
>
> Roles: `mao_encoder`, `site_validator`, `cashout_processor`, `supervisor`, `admin`, `auditor`. The `auditor` role is read-only across everything including the audit log — grant `SELECT` only, and verify it cannot write.
>
> Write RLS policies scoping `mao_encoder`, `site_validator`, and `cashout_processor` to their assigned municipality. Supervisors see their province. Admins and auditors see everything.
>
> Then build the server-side authorization layer: a `requireRole()` helper used by every route handler, and a `withAuditContext()` wrapper that opens a transaction and sets `app.current_user_id` before any query runs. No route handler touches the database except through this wrapper.

**Exit test:** Sign in as a `mao_encoder` assigned to Mobo and query beneficiaries. Only Mobo records return. Then sign in as `auditor` and attempt any write — it must fail at the database, not just in the UI.

---

## Phase 4 — Beneficiary list and search

Build the screen in screenshot 1.

> Build the beneficiary list at `/beneficiaries`: a full-width search input matching on RSBSA reference number, name, municipality, and barangay; cascading filter dropdowns for province → municipality → barangay; plus stage, sex, and commodity filters. Show active filters as removable chips with a count badge and a Clear action.
>
> Table columns: selection checkbox, RSBSA Ref. No. (monospace), Name (sortable), Province, Municipality, Commodity, Amount, Stage badge, Validated By, Cash-out Processor, Scheduled Distribution, and row actions for view and edit.
>
> Requirements:
>
> - All filter and sort state lives in the URL query string
> - Keyset pagination, not `OFFSET` — at 400k rows offset pagination degrades badly on deep pages
> - Search uses `unaccent` + `pg_trgm` GIN indexes so `montanez` matches `MONTAÑEZ`
> - Server-side rendering with streaming; the table must be usable before all filters hydrate
> - Stage badges: amber for `for_release`, green for `received`, neutral otherwise
>
> Generate 10,000 synthetic Masbate beneficiaries with `@faker-js/faker` for testing. Include names with ñ and with suffixes (Jr., III). Never use real data.

**Exit test:** With 10k rows seeded, search returns in under 300ms. Reload a filtered URL in a new tab and the exact same view appears. Searching `togni` finds `TOGÑI`.

---

## Phase 5 — Detail view and timeline

Build the screen in screenshot 3.

> Build `/beneficiaries/[id]`: a horizontal stage stepper, Personal Information and Status Details panels, Scheduled Distribution, Activity Timeline, and Proof of Intervention.
>
> The Activity Timeline reads directly from `audit.audit_log` for this beneficiary and its claims, rendering a human-readable line per entry — who, what changed from what to what, and when in Asia/Manila time. Field-level diffs, not "record updated".
>
> Derive every status shown from the single `stage` column. Do not add a second status field.
>
> Proof photos load through short-lived presigned R2 URLs generated per request. Never render a public bucket URL.

**Exit test:** Change a record, reload the page, and the change appears in the timeline attributed to you with the correct before and after values. The words "Unknown" and "No activity logged yet" must be impossible to produce for a record that has moved stages.

---

## Phase 6 — Claim slips and signed QR

> Build slip issuance and printing.
>
> The QR encodes a compact signed token, never a bare beneficiary ID: `claim_id`, `distribution_id`, a random nonce, and an expiry, signed HMAC-SHA256 with a server-side secret. Verification is server-side only.
>
> Redemption must be atomic and single-use:
>
> - Open a transaction, `SELECT ... FOR UPDATE` on the claim row
> - Verify the signature, the expiry, and that the nonce has not been consumed
> - Verify the current stage is exactly `for_release`
> - Transition to `received`, record the processor, consume the nonce
> - Commit
>
> Write a Vitest test that fires two concurrent redemptions of the same slip and asserts exactly one succeeds. This is the double-payout test — it is the most important test in the codebase.
>
> Reprints: allowed, but each increments a counter, voids the previous nonce, and writes an audit row with a required reason.
>
> The print layout is a thermal-printer-friendly page targeting 80mm roll and A5.

**Exit test:** The concurrency test passes. Scanning a slip twice fails the second time with a clear message naming when and by whom it was first redeemed.

---

## Phase 7 — Payout capture (offline-capable)

The hardest phase. Payout sites in Masbate lose connectivity, and this is a typhoon-prone region.

> Build the payout capture flow as an offline-first PWA route.
>
> Online: scan QR → confirm identity against the record → capture photo with the device camera → compress client-side (longest edge 1600px, JPEG q0.8) → presigned PUT to R2 → confirm receipt → transition to `received`.
>
> Offline: queue the transition and the compressed photo in IndexedDB. Show an unmistakable banner with the pending count. Sync via background sync on reconnect, in order, idempotently — a replayed sync must not create a second payout.
>
> Before a payout event, a processor can pre-download the manifest of claims for their assigned distribution so the site works fully offline from the start.
>
> Photo capture is `capture="environment"` only. Gallery upload is disabled. Record SHA-256, GPS if granted, device id, and both device and server timestamps.
>
> Add a reconciliation view: for a given distribution, cash allocated versus claims marked received versus proofs uploaded, with the discrepancies listed first.

**Exit test:** Put the device in airplane mode, complete three payouts, reconnect, and confirm all three sync exactly once. Run the sync twice deliberately and confirm no duplicates.

---

## Phase 8 — Hardening

> Add: rate limiting on auth and export routes; Cloudflare WAF rules; Sentry with PII scrubbing; structured request logging with a correlation id; Playwright coverage of the full endorse → validate → release → receive path; a `SECURITY.md`; and a documented, _tested_ restore from backup.
>
> Then write `docs/DPA-COMPLIANCE.md` mapping each RA 10173 obligation to where it is implemented: lawful basis, retention schedule, subject access, breach notification, and the record of processing activities.

**Exit test:** Restore the database from a backup into a scratch project and confirm the data is intact. An untested backup is not a backup.

---

## Working notes for Claude Code sessions

- Start each session with: `Read CLAUDE.md and docs/BUILD-PLAN.md, then implement Phase N. Ask me anything ambiguous before writing code.`
- Ask for the migration and the test in the same session as the feature. Do not defer tests.
- When Claude proposes a client-side Supabase mutation, reject it and point at rule 2 in CLAUDE.md. This pattern will keep resurfacing because it is the common Next.js + Supabase idiom, and it is wrong for this system.
- Commit at every phase boundary with the phase number in the message.

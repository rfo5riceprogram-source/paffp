# CLAUDE.md

Context for Claude Code. Read fully before writing code. Re-read `docs/BUILD-PLAN.md` at the start of each phase.

---

## What this is

A cash assistance disbursement system for RSBSA-registered farmers under a Philippine government agriculture program. Region V (Bicol), starting with Masbate province. It tracks a beneficiary from municipal endorsement through field validation to cash release, and records photographic proof that cash was received.

**This system moves public money.** Every design decision is subordinate to two questions: can a peso go missing without a trace, and can the Commission on Audit (COA) reconstruct exactly what happened from the database alone. If a feature makes the app nicer but weakens either answer, do not build it.

Scale: 200,000–400,000 beneficiary records. Roughly one proof photo per record.

## Non-negotiable rules

1. **Never expose the Supabase `service_role` key to the browser.** It goes in server-only environment variables, never in anything prefixed `NEXT_PUBLIC_`.
2. **The browser never writes to the database directly.** All mutations go through server-side route handlers that perform an explicit authorization check. RLS is defense-in-depth, not the primary control. (The previous system was built this way and it is the main thing we are correcting.)
3. **Every state change writes an audit row.** Enforced by database trigger, not application code. If a code path can change a claim's stage without producing an audit row, that code path is a bug.
4. **The audit log is append-only.** `UPDATE` and `DELETE` are revoked from the application role at the database level.
5. **Nothing is hard-deleted.** Voiding sets a status and a reason. Records are never removed.
6. **No real beneficiary data in any non-production environment.** Development and staging use generated synthetic data only. This is a legal requirement under RA 10173, not a preference. See `docs/SETUP-FREE-TIER.md`.
7. **Money amounts are `numeric(12,2)`.** Never float, never JavaScript `number` for arithmetic.
8. **All timestamps are `timestamptz`, stored UTC, displayed in Asia/Manila.**

## Defects in the system being replaced

These were observed in the live system. Each has a corresponding requirement. Do not reproduce them.

| Observed                                                                                  | Requirement                                                                                                                    |
| ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Detail page shows "Edited by Unknown"                                                     | Every mutation records an authenticated actor. An unattributed write must be impossible, not merely discouraged.               |
| "Activity Timeline: No activity logged yet" on a fully-processed record                   | The timeline reads from the audit table. It is populated by trigger, so it cannot be empty for a record that has moved stages. |
| Status "Received", `Date Received` populated, but `Received By` empty                     | The transition into `received` requires a releasing officer. Enforced by `CHECK` constraint, not form validation.              |
| Two parallel fields, "Validation Status" and "Assistance Status", both reading "Received" | One `stage` column. Any other status shown in the UI is derived from it at render time. Do not store the same fact twice.      |
| Record reached "Received" with "No distribution schedule assigned"                        | A claim cannot enter `for_release` without being attached to a scheduled distribution.                                         |
| Contact number stored as `9989980036`                                                     | Normalize to E.164 (`+639989980036`) on write.                                                                                 |

## Domain vocabulary

- **RSBSA** — Registry System for Basic Sectors in Agriculture. The farmer registry this system draws from.
- **RSBSA Reference No.** — format `RR-PP-MM-BBB-NNNNNN`, e.g. `05-41-09-005-000010`. Region, province, municipality, barangay, serial. Segments are PSGC-derived and must agree with the record's location fields. Validate this on write; a mismatch is a data integrity error, not a warning.
- **PSGC** — Philippine Standard Geographic Code. Locations are foreign keys to PSGC reference tables, never free text.
- **MAO** — Municipal Agriculture Office. Endorses farmers into the program.
- **Cash-out processor** — the officer who physically hands over cash.
- **Tranche** — a program payout round with a fixed rate per commodity.

## Claim lifecycle

```
mao_endorsed → for_site_validation → validated → for_release → received
                                                       ↓
                                                    voided
```

Rules:

- Transitions are forward-only. There is no path back from `received`.
- Each transition requires a distinct actor role, and the acting user is recorded on the claim.
- Reversal is not an edit. It is a `void` with a reason, followed by a new claim if appropriate.
- **Separation of duties:** the user who validated a claim may not be the user who releases it. Enforced by `CHECK (validated_by IS DISTINCT FROM released_by)`.

## Stack

- Next.js (App Router, TypeScript strict) — server route handlers hold all business logic
- Supabase Postgres — data, auth, RLS
- Cloudflare R2 — proof photos, private bucket, presigned URLs only
- Tailwind + shadcn/ui
- Zod for validation, shared between client and server. The server schema is authoritative.
- Vitest for unit tests, Playwright for the critical payout path

## Money and photos

**Amounts are never entered by hand.** They resolve from `program_tranches(program_id, commodity_id) → rate_php` and are snapshotted onto the claim at creation, so a later rate change cannot silently alter historical claims.

**Photos are compressed in the browser before upload** — longest edge 1600px, JPEG quality 0.8, target under 800KB. The raw file is never uploaded. This is a cost control and, more importantly, the difference between a working and a non-working payout site on rural mobile data.

**Photo capture is camera-only** (`capture="environment"`). Gallery selection is disabled. Store alongside each photo: SHA-256 of the bytes, server-side receipt timestamp, GPS if permitted, and the uploading user.

## UI conventions

This is a dense operational tool used by clerks under time pressure at payout sites, not a marketing site. Optimize for scanning speed, keyboard use, and unambiguous state. Restraint over personality.

- A control says what happens: "Release cash", not "Submit". The name stays the same through the whole flow — the button that says "Release cash" produces a toast that says "Cash released".
- Errors state what went wrong and what to do next. Never "An error occurred".
- Empty states say what to do, not just that nothing is there. "No distribution scheduled — assign one before release" beats "No data".
- Destructive and irreversible actions (void, release, bulk export) require typed confirmation, not just a modal.
- Every list view is keyboard-navigable and every filter state is reflected in the URL so a clerk can share or bookmark a working view.
- Search must be accent-insensitive: typing `montanez` finds `MONTAÑEZ`. Use the `unaccent` extension. Filipino names in this dataset contain `ñ` and it will break naive search.

## Bulk export is a security surface

The "Export Results" action can extract thousands of citizens' personal data in one click. Treat it as privileged:

- Role-gated to supervisors and above
- Every export writes to `export_log`: actor, filters applied, row count, timestamp, IP
- Rate-limited per user per day
- Exports carry the requesting user's name and a timestamp in the file, so a leaked spreadsheet is traceable

## What to ask instead of assume

Stop and ask when you hit any of these. Do not invent an answer:

- The correct behavior when a photo review fails _after_ cash was already handed over
- Whether claims by an authorized representative (SPA) are permitted, and what proof is required
- Retention period for proof photos before they must be purged
- Whether the agency has classified this data under EO 119, which determines whether offshore hosting is permitted at all

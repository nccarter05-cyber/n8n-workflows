# Front-Door Workflow — Setup & Dry Run (full: source + fan-out)

One weekly n8n workflow that: picks a rotation niche (round-robin across all 20 niches, least-recently-touched first) and its stalest locations → scrapes Tier-1 (Apify Google Maps + Firecrawl Yellow Pages) → normalizes + filters → merges into the canonical `sourcing.businesses` pool (dedupe/merge RPC) → logs runs + advances rotation → **fans out** new pool rows to **Cold Call Command** (`cold_call.leads`) and **Outreach** (`lead_gen.businesses` + Google Sheet).

File: `front-door-workflow.json` (import into n8n). 20 nodes.

```
Schedule → Pick Targets (round-robin niche, up to 85 candidate locations) → Loop ─┬─► Apify Maps   → Normalize Maps ─┐
                                                                                   └─► Firecrawl YP  → Normalize YP  ─┤
                                                                                                                     Merge → Get Running Inserted → Cap to Quota → Upsert(RPC)
                                                                                                                               → Tally → Log Runs
                                                                                                                               → Advance Target → Check Quota → Quota Met?
                                                                                                                                                    ├─ yes ─► Fan-out: Cold Call
                                                                                                                                                    └─ no ──► loop (next location)
   (loop "done", niche exhausted) → Fan-out: Cold Call → Fan-out: Outreach DB → Append to Call Sheet
```

**Rotation + quota, in plain terms:** each week picks the niche that's gone longest without a run, then keeps pulling that niche's stalest locations — one at a time — until ~120 net-new leads have landed for the week (or the niche runs out of locations, whichever comes first), then stops and fans out. Locations consumed per week varies with real yield instead of being fixed. See caveat below.

---

## What's already done (live in Supabase `oseiocamxbymbroboeav`)
- ✅ `sourcing` schema + `upsert_business_with_merge` RPC + 1,700 rotation targets (Phase 1).
- ✅ `cold_call.leads` receiver columns: `place_id, review_count, rating, lat, lng, sourcing_id` + partial unique index `leads_place_id_uniq` + `leads_sourcing_id_idx`.
- ✅ `lead_gen` schema: `businesses`, `business_sources`, `enrichments`, `call_activity` + `lead_gen.upsert_business_with_merge` RPC (matches on `sourcing_id` first).
- ✅ Outreach Google Sheet created: **KC Outreach — Call List**, ID `1jfwaT-IV1fQvnATxmaRBFrt1EWTC6RuWbCAHdHyOVfo` (header row in place).
- ✅ Both fan-out SQL statements EXPLAIN-validated against the live schema (no DML executed yet).

---

## 1. Credentials to create in n8n (FOUR)

Create each, then re-select on the nodes after import.

| Credential (n8n type) | Used by | What you supply |
|---|---|---|
| **Supabase KC (service role)** — *Postgres* | Pick Targets, Upsert (RPC), Log Runs, Advance Target, Fan-out: Cold Call, Fan-out: Outreach DB | Host/user/password from Supabase → **Connect → Session pooler**; DB `postgres`; SSL Require. The `postgres` DB user bypasses RLS (what the workflow needs). This is the **DB password**, not the service_role JWT. |
| **Apify token (query auth)** — *Query Auth* | Apify Google Maps | Name `token`, value = your Apify API token. |
| **Firecrawl (Bearer)** — *Header Auth* | Firecrawl Yellow Pages | Name `Authorization`, value `Bearer fc-...`. |
| **Google Sheets (KC)** — *Google Sheets OAuth2* | Append to Call Sheet | Connect the Google account that owns the sheet (n.c.carter05@gmail.com). |

---

## 2. Import + attach
1. n8n → **Import from File** → `front-door-workflow.json`. Save.
2. Open each node with a credential warning and pick the matching credential above.
3. **Append to Call Sheet** node — confirm the **sheet/tab**: it's set to gid `0`. If your tab isn't the first one, repick it from the dropdown.

---

## 3. Staged dry run (protects the live CRM)

The fan-out writes into your **live** `cold_call.leads` (263 real rows) and `lead_gen`. So first prove the pool, *then* enable fan-out.

**Pass 1 — sourcing only (cheap):**
1. Temporarily **disable** the three fan-out nodes (Fan-out: Cold Call, Fan-out: Outreach DB, Append to Call Sheet) — select each → Deactivate.
2. Set Pick Targets `limit 3 → 1`; Apify `maxCrawledPlacesPerSearch 40 → 10`.
3. **Execute Workflow** (manual). Verify in Supabase:
   ```sql
   select count(*) from sourcing.businesses;
   select run_at, niche, location, source, found, inserted, merged, status
   from sourcing.scrape_runs order by run_at desc limit 20;
   select name, phone, sources from sourcing.businesses where cardinality(sources) > 1 limit 20;  -- cross-source merge
   ```
   Re-run the same target → `inserted ≈ 0` proves global dedupe.

**Pass 2 — enable fan-out:**
4. Re-enable the three fan-out nodes. Execute again. Verify:
   ```sql
   -- cold call received dial-ready leads, tagged + back-referenced
   select count(*) from cold_call.leads where sourcing_id is not null;
   select name, company, phone, priority, tags, place_id from cold_call.leads where sourcing_id is not null limit 20;
   select name from cold_call.lead_lists where name like 'Front Door -%';

   -- outreach received rows
   select count(*) from lead_gen.businesses;
   select sourcing_id, name, phone, status, sources from lead_gen.businesses limit 20;
   ```
   And confirm new rows appended to the **KC Outreach — Call List** sheet.

**Go live:**
5. Restore Pick Targets `limit 3` and Apify `40`. Toggle the workflow **Active** (Mondays 6am).

---

## 4. How fan-out stays safe / idempotent
- **Cold Call:** only rows where `destinations` is empty/`cold_call`, with a phone, that aren't already in `cold_call.leads` by `sourcing_id` **and** whose normalized last-10-digit phone isn't already there (the legacy-Lovable pre-check). Inserts phone-only (`name=''`, `company=<biz>`), priority `high` if no website else `medium`, tag `doesn't have a website` to light the CRM badge, with `place_id/rating/review_count/lat/lng/sourcing_id`. Auto-creates one `lead_lists` row per run (owner set explicitly). `on conflict (place_id) do nothing` guards re-scrapes.
- **Outreach:** only rows where `destinations` is empty/`outreach` not already linked by `sourcing_id`; calls `lead_gen.upsert_business_with_merge` then appends the result to the Sheet.
- Both run **once per execution** (`executeOnce`) off the loop's "done" output, reading the pool via SQL — so a re-run never double-delivers.

## 5. Known caveats (confirm on first run)
- `queryReplacement` array form (Postgres params) and `splitInBatches` v3 loop/done outputs — both standard, but eyeball the first manual run.
- YP extraction quality depends on Firecrawl's JSON mode vs live YP markup; thin results = the gap-fill scenario (Phase 5), not a bug.
- `lead_lists.lead_count` isn't auto-incremented by the fan-out (left at default); the CRM can compute it. Wire it later if needed.
- `synced_to` / `last_contacted_*` reverse-sync is **Phase 4** (coordination) — not wired here.
- **Flex-to-120 quota cost risk:** if a niche is thin (low leads/location), the workflow will keep pulling additional locations from that niche — up to all 85 in a single run — to try to reach 120 net-new leads, burning more Apify/Firecrawl calls than the old fixed-3-locations design. Accepted tradeoff for now; watch `sourcing.scrape_runs` after the first few live weeks (`count(distinct location)` per niche per run) — if a niche is routinely consuming most/all of its 85 locations without hitting quota, that's the signal to drop the weekly target below 120 or fall back to a fixed-locations pace instead.

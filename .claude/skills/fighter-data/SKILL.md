---
name: fighter-data
description: Add, correct or refresh a fighter record in mma-performance-coach's comparison set (backend/app/data/fighters_wikimedia.json) with its exact Wikipedia revision, CC BY-SA attribution and docs, without scraping or copying protected content. Use when asked to add a fighter, fix a fighter's height/reach/weight/division, or update the fighter data.
---

# Add or update a fighter record

Rights come first. docs/SOURCES.md ("Rights and ingestion", "Fighter records from Wikipedia")
is the policy: a small, manually curated set adapted from English Wikipedia under CC BY-SA 4.0.
No scraping, no ufc.com or other official-profile data, no images, biographies or fight
statistics.

1. **Read the source yourself, or have the user do it.** Open the fighter's article, note the
   revision id (`oldid`) and take only infobox values: height, reach, listed weight as published;
   stance only if stated; background only from `style` / `rank`; division history from the MMA
   weight classes. Current division and career status stay unknown (null). Never fill a value
   from memory.
2. **Edit `backend/app/data/fighters_wikimedia.json`** following an existing record: same
   `schema_version` and `provider_id`, a stable `id` (keep it when updating), metric units as the
   other records store them (`height_cm`, `reach_cm`, `listed_weight_kg`, with the published
   values in `original_measurements`), `verified_at`, `sources` with the article URL at that
   revision, `field_sources` for each field, and any caveat in `note` / `issues`. Put the article
   title and revision in `external_ids` (`wikipedia-en`, `wikipedia-en-revision`).
3. **Docs:** add or update the row in docs/SOURCES.md's Wikipedia table (link to the exact
   revision, the values, notes on anything unusual), the fighter count wherever it is stated
   (README "What it does", docs/KNOWN_LIMITATIONS.md, user guide), and CHANGELOG.md.
4. **Existing local databases** keep old snapshots until a fighter data refresh; the refresh
   rejects provider changes other than the one documented. If a change needs a new provider
   transition, read `fighter_refresh.py` / `fighter_governance.py` first and add a test.
5. **Tests:** `tests/test_phase18.py` checks the bundled file; run the full backend suite, then
   the `verify` skill. Matching results in screenshots may change: see the `browser-qa` skill.

# BLOON GSV cross-area master indexes

This folder contains two spreadsheet-compatible CSV files:

- `master_source_index.csv`: repository source-document catalogue. It indexes paths and document classes, not the POIs inside every document. Existing source documents were not all re-parsed during this build.
- `recent_observation_register.csv`: frame-level register for the 2026-12-06 Cainta / Anaheim Hills / Cardiff intake, including 55 user-described frame observations and 12 user-reported duplicate file aliases.

## Counting and evidence rules

- A row in the observation register is a frame observation or a duplicate-file alias, not a verified unique business/POI.
- Repeated names remain separate frame observations until original-frame comparison and spatial evidence support a merge.
- Duplicate aliases count as zero new scene observations; this intake's duplicate claims were user-reported and not hash/pixel verified.
- Pin/listing labels, visible signs, addresses, categories, and physical scene descriptions remain separate evidence types.
- All new observations are `USER_DESCRIBED_NOT_VISUALLY_VERIFIED`.
- No coordinates, place IDs, stable POI IDs, ownership, tenancy, or current-operation claims are invented.
- The Taman Galaxy master CSV and survey_log.csv remain unchanged.

## Latest source note

[field note](../field-notes/international/2026-12-06_cainta-anaheim-cardiff-cross-area-incremental-intake.md)

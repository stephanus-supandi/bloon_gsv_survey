# BLOON GSV cross-area master indexes

This folder contains two spreadsheet-compatible CSV files:

- `master_source_index.csv`: repository source-document catalogue. It indexes paths and document classes, not the POIs inside every document. Existing source documents were not all re-parsed during this build.
- `recent_observation_register.csv`: frame-level register. The 2026-12-06 update appends 22 Cardiff / Grangetown frame observations and 8 user-reported duplicate aliases to the existing register. Aliases count as zero new scene observations.

## Counting and evidence rules

- A row in the observation register is a frame observation or a duplicate-file alias, not a verified unique business/POI.
- Repeated names remain separate frame observations until original-frame comparison and spatial evidence support a merge.
- Duplicate aliases count as zero new scene observations; duplicate claims are user-reported and not hash/pixel verified unless explicitly stated otherwise.
- Pin/listing labels, visible signs, addresses, categories, and physical scene descriptions remain separate evidence types.
- New observations are `USER_DESCRIBED_NOT_VISUALLY_VERIFIED`.
- No coordinates, place IDs, stable POI IDs, ownership, tenancy, or current-operation claims are invented.
- The Taman Galaxy master CSV and survey_log.csv remain unchanged.

## Latest source notes
- [Jakarta Selatan — Cipedak / Jl. Moch. Kahfi II, Gg. H. Suaib; Lenteng Agung and Bekasi map outlier intake (2026-12-09)](../field-notes/indonesia/2026-12-09_jakarta-cipedak-moch-kahfi-ii-lenteng-agung-bekasi-map-intake.md) — 42 user-described screenshot references; keeps the Cipedak and Lenteng Agung groups separate, isolates the Bekasi map-only screenshot, and records repeat-name candidates without coordinates or frame-level register rows.
- [Jakarta Timur — Jl. Kayu Manis Lama / Jl. Pisangan Baru Tengah / Gg. Waru follow-up (2026-12-09)](../field-notes/indonesia/2026-12-09_jakarta-pisangan-kayu-manis-gang-waru-followup-reobservation.md) — user-described mixed-epoch frame mentions plus nine reported same-viewpoint aliases; no original-image comparison, frame-level register rows, coordinates, or normalized POI records added.
- [Jakarta Timur / Jakarta — Gg. Waru / Gg. Kong H. Tahir / Jl. Pisangan Baru Tengah / Jl. Kayu Manis Lama GSV intake (2026-12-09)](../field-notes/indonesia/2026-12-09_jakarta-gang-waru-kong-h-tahir-pisangan-kayu-manis-gsv-intake.md) — 30 user-described frame mentions across reported 2018–2026 imagery epochs; repeat-view candidates and road-marking/pin-label distinctions are preserved. Catalogue entry only; no frame-level register rows or coordinates assigned.
- [Jakarta Selatan — Jl. Lenteng Agung Raya / Gg. H. Shibi GSV follow-up (2026-12-08)](../field-notes/indonesia/2026-12-08_jakarta-lenteng-agung-h-shibi-gsv-followup.md) — ten user-described August 2026 screenshot observations; WARUNG AKBAR and UD. MITRA JAYA KUSEN retained as repeat candidates pending original-frame comparison, and school pin labels are not treated as verified frontage identities. Catalogue entry only; no frame-level register rows or coordinates assigned.
- [Surabaya — Bratang Gede / Ngagel Gede, Ngagelrejo GSV follow-up (2026-12-08)](../field-notes/indonesia/2026-12-08_surabaya-bratang-gede-ngagelrejo-followup.md) — three user-described batches; repeated Sumber Alami and Muvia Cell views are retained as re-observations, spelling variants and the tanker scene remain explicitly unresolved, and no frame-level observation rows or coordinates are assigned.

- [Surabaya — Krukah / Bratang Binangun / Ngagel GSV screenshot intake (2026-12-08)](../field-notes/indonesia/2026-12-08_surabaya-krukah-bratang-ngagel-gsv-intake.md) — 40 user-described screenshot filename mentions across four batches and mixed epochs (2018–2026); repeat aliases, listing/scene mismatches and metadata conflicts retained; no frame-level register rows or coordinates assigned.
- [Cainta / Anaheim Hills / Cardiff cross-area intake](../field-notes/international/2026-12-06_cainta-anaheim-cardiff-cross-area-incremental-intake.md)
- [Grangetown, Cardiff — Clare Road / Stafford Road / Cornwall Street follow-up](../field-notes/international/2026-12-06_grangetown-cardiff-clare-stafford-cornwall-followup-intake.md)
- [Central Jakarta — Kebon Sirih / Sabang / Teuku Cik Ditiro incremental follow-up (2026-12-07)](../field-notes/indonesia/2026-12-07_central-jakarta-kebon-sirih-sabang-cik-ditiro-incremental-followup.md) — 50 user-described pin/photo mentions across ten groups; repeats and co-location candidates retained, no coordinates assigned.
- [Teuku Cik Ditiro — Group I repeat audit (2026-12-08)](../field-notes/indonesia/2026-12-08_teuku-cik-ditiro-group-i-repeat-audit.md) — five repeated labels already recorded as Group I; zero new observation rows; DPLK/OJK and co-location claims retained as unverified.
- [Pisangan Baru, Matraman — GSV screenshot intake (2026-12-08)](../field-notes/indonesia/2026-12-08_pisangan-baru-matraman-gsv-intake.md) — user-described screenshot inventory across Pisangan Baru Selatan, Timur, Timur III/IX, Gg. VIII/X and Tengah; reported epochs May 2021, January 2022 and April 2025. Intake snapshot only; no frame-level register rows appended pending normalization and original-image comparison.
- [Pisangan Baru, Matraman — April 2025 follow-up intake addendum 2 (2026-12-08)](../field-notes/indonesia/2026-12-08_pisangan-baru-matraman-followup-addendum-2.md) — additional user-described April 2025 screenshot mentions, repeat aliases and variant-pin controls; source-catalogue entry only, no frame-level register rows appended.
- [Pisangan Baru, Matraman — January 2022 / April 2025 follow-up intake addendum 3 (2026-12-08)](../field-notes/indonesia/2026-12-08_pisangan-baru-matraman-followup-addendum-3.md) — user-described Pisangan Baru Selatan and main-road/junction mentions; includes intra-group and cross-batch repeat controls, grey unnamed-pin caveat, and Jakarta Timur correction. Source-catalogue entry only; no frame-level register rows appended.
- [Jakarta Selatan — Smesco / Pasar Minggu and Sudirman Kav. 61 intake (2026-12-08)](../field-notes/indonesia/2026-12-08_jakarta-selatan-smesco-sudirman-intake.md) — two user-described May 2025 screenshot groups; same-gate and same-complex relationships retained as unverified, JNE spelling preserved as supplied, and Gardu PLN MP33 repeat angle counted once. Source-catalogue entry only; no frame-level register rows appended.

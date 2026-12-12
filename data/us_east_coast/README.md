# US East Coast GSV Intake — 2026-12-12

## Scope
This is a provisional intake of 50 observations summarized in the conversation, grouped into five batches of ten. It covers Mount Laurel Township, New Jersey and Providence, Rhode Island.

## Important limitations
- Source material for this commit is the user's written summaries of Google Street View screenshots, not the original screenshot files.
- No street addresses, coordinates, panorama IDs, screenshot filenames, or exact capture dates were supplied in the summaries.
- Street View capture periods and business metadata (ratings, review counts, hours, prices) are transcribed as reported, not independently verified.
- Hours are historical/reported display information, not current opening-hour claims.
- Truncated business names are retained with ellipses rather than guessed.
- Spatial relationships (adjacency, same strip, overlapping pins) are reported observations and remain unverified until checked against the original screenshots and/or coordinates.
- Repeated business names are retained as separate observations. They are not automatically deduplicated into unique places.

## Batch grouping
- Batch 1: Mount Laurel Township, NJ (10 observations).
- Batch 2: Mount Laurel Township, NJ (10 observations).
- Batch 3: Mount Laurel Township, NJ (10 observations).
- Batch 4: mixed continuation / geographic transition (10 observations). The supplied summary identifies Rapid Security as a repeat from the Mount Laurel sequence, while the other entries include locations associated with Providence / nearby urban streets; exact city assignment for every row needs screenshot-level review.
- Batch 5: Providence, RI (10 observations).

## Known review flags
- Rapid Security appears in Batch 3 and Batch 4.
- C&S Kitchen and Bath appears in Batch 2 (April 2026) and Batch 3 (October 2022): likely repeat observation, different Street View imagery dates.
- V Salon造型工作室 appears twice in Batch 5; supplied summary notes possible pin/frontage overlap with Little Sister.
- Arrow Salon appears twice in Batch 5 from different viewpoints.
- Do not merge Dr. David Kahan (orthopedic surgeon) with David Kahn Psychiatry; spelling and specialty differ.
- Some names are truncated in the source summary: Extended Stay America Suites - Philadelphia..., The Salvation Army Adult Rehabilitation Cente..., and The Parlour Pr...

## CSV schema
Each row is an observation, not a confirmed unique business. Empty fields mean not supplied. Every row is marked `UNVERIFIED_INTAKE_FROM_USER_SUMMARY`.

## Next verification pass
Add original screenshot filename, exact Street View capture date, street address, coordinates, panorama reference, and a screenshot-backed verification status. Keep NJ and RI as separate geographic groups in any map or downstream dataset.

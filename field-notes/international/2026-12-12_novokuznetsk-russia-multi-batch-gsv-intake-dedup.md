# Novokuznetsk, Russia — multi-batch Google Street View intake and deduplication (2026-12-12)

## Scope and provenance

This note consolidates the user's written summaries of multiple Google Maps / Street View screenshot batches discussed on 2026-12-12. The original screenshot files, Google Maps URLs, coordinates, panorama IDs, and full frame-level source set were not supplied as files in this upload task. Therefore every place and scene description below remains **USER_SUMMARY_ONLY** and is not independently visually verified.

Reported imagery periods include July 2012, October 2016, 2017 (including July 2017), July 2018, June 2021, and July 2021. The phone screenshot clock times reported in some summaries (for example, 04:18 and 04:22–04:28) are not Street View capture dates and are not consistently available for all batches; they are not used as chronology.

## Geographic scope

The summaries identify Novokuznetsk, Kemerovo Oblast, Russia, with reported corridors including:
- Ulitsa Vokzalnaya
- Ulitsa Proletarskaya
- Ulitsa Kuybysheva
- Ulitsa Glinki
- Pionerskiy Prospekt
- Prospekt Metallurgov
- Additional retail / tram corridors whose exact street names were not consistently supplied

These are user-reported geographic assignments. No address, coordinate, site ID, or verified POI ID is assigned.

## Deduplication rules applied to this intake

1. Repeated names and repeated screenshot references are consolidated as one **candidate place** where the supplied summaries explicitly describe the same commercial frontage or same place.
2. Repeated appearances remain documented in notes as re-observations; they are not counted as additional unique places.
3. Same-building or same-corridor proximity is not enough to merge different business names.
4. Different medical labels (Zdorov'ye and Medisan) remain separate candidates.
5. Ambiguous generic labels (Local, Varvara, Lastochka, Forum, Variant, Nika, Verkhaus) remain candidates with unresolved categories; no forced normalization.
6. The context-only parking court at 12 Ulitsa Glinki is not counted as a business POI.
7. Ratings, review counts, hours, and platform status are historical metadata reported from the screenshots, not current business facts.
8. No person, police officer, or vehicle registration is identified. The summaries say faces and number plates were blurred.

## Deduplicated candidate register

The companion CSV `data/russia_novokuznetsk/gsv_intake_2026-12-12.csv` contains the consolidated candidate-place register. It preserves reported names, broad categories, street/corridor, imagery period, historical listing metadata, and a conservative deduplication status.

The CSV is not a verified unique-POI master. Rows marked `CANDIDATE_UNIQUE` mean only that the supplied summaries did not explicitly identify a repeat; they do not prove uniqueness or current operation. Rows marked `REPEAT_CONFIRMED_IN_SUPPLIED_SUMMARIES` or `REOBSERVATION_CONFIRMED_IN_SUPPLIED_SUMMARIES` preserve known repeat/review relationships. No stable IDs, coordinates, addresses, or current operating statuses are inferred.

## Notable repeat groups

- **Kalipso, Local, Kuznetskbiznesbank, Apteka, GREENBET:** repeated in later screenshot summaries; preserve one candidate row each and multiple observation history.
- **Yedosha Sotsial'naya Stolovaya, Khoztovary, Veloremont, Kerama Marazzi, Medisan:** repeated or revisited in the Kuybysheva block summaries; preserve one candidate row each.
- **Letual' and Sportmaster:** appear in more than one batch summary; do not count repeated descriptions as additional branches without evidence.
- **Yedinyy Tsentr Reklamy, Profresurs, Geologicheskiy Muzey, A New Style, Kolos, Ideal Tabak, Etyud, Podium, Gratsiya:** the Pionerskiy / Metallurgov summary is repeated later; one candidate row per named entity.
- **Mezhdurechenskiy Razliv:** two viewpoints are described; this is a re-observation candidate, not two businesses.

## Out-of-area anomaly: Donetsk, Ukraine

A separate summary describes a map view of **Kuchumova St, Donetsk, Donets'ka oblast, Ukraine**. This is not Novokuznetsk and is not a Street View photograph. It is deliberately excluded from the Russia CSV and recorded separately in `field-notes/international/2026-12-12_donetsk-ukraine-map-only-outlier.md`.

The name similarity between **Kuchumova Shop** in the Novokuznetsk summary and **Kuchumova St** in Donetsk is not evidence of a spatial or business relationship.

## Limitations and next verification pass

- The CSV is based on user-written summaries, not direct frame-by-frame review.
- Some categories and names are generic, abbreviated, or transliterated; raw labels are retained.
- Exact addresses, coordinates, source filenames, panorama IDs, and all screenshot-clock values are unavailable.
- The reported total of approximately 175 points across four areas is not accepted as a verified unique-place count.
- Do not merge this intake into the legacy Taman Galaxy master CSV or any Indonesia-specific POI table.
- Before promoting any candidate to a normalized POI register, compare the original screenshots, confirm geography, and retain each distinct observation with its own source filename and imagery epoch.

**BLOON rule:** one business can have multiple observations; one building can contain multiple businesses; UNKNOWN stays UNKNOWN.

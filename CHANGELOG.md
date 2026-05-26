# CHANGELOG

All notable changes to BiomassBond are documented here.

---

## [2.4.1] - 2026-05-09

- Fixed a regression in the mortality-event threshold engine that was causing false positives when dissolved oxygen dipped below 6 mg/L during tidal shifts — underwriters were getting claim triggers on non-events (#1337)
- Patched the hydroacoustic density normalization step that broke after the sensor firmware update most customers pushed in April
- Minor fixes

---

## [2.4.0] - 2026-03-22

- Overhauled the real-time portfolio exposure dashboard so underwriters can filter by region, pen depth class, and species — the old view was basically unusable once you had more than 40 active pens (#892)
- Dynamic premium adjustment now incorporates a 72-hour rolling window of temperature variance instead of the previous 24-hour snapshot, which should reduce premium volatility during normal diurnal cycles
- Improved claim trigger latency; most mortality events now generate an initial claim packet within 90 seconds of the sensor anomaly window opening
- Performance improvements

---

## [2.3.2] - 2026-01-05

- Hardened the sensor telemetry ingestion pipeline against dropped UDP packets from net-pen gateways in high-chop conditions — this was causing silent data gaps that the mortality detector would occasionally misread as a biomass event (#441)
- Bumped the minimum hydroacoustic ping interval we accept from integrations; some third-party buoy hardware was flooding the ingest queue

---

## [2.2.0] - 2025-08-14

- Launched the underwriter API so carriers can pull per-pen dissolved oxygen and biomass density history directly into their own risk models — finally got the auth story sorted out after going back and forth on token scoping for longer than I'd like to admit
- Added support for multi-species pens; the mortality model was previously making bad assumptions when salmon and trout were co-stocked in the same enclosure (#608)
- Reworked internal alerting so ops gets paged on sensor dropout before the detection gap is long enough to matter
- Performance improvements
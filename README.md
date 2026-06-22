# Estimating The Social Gap With A Game Theory Model Of Lane Changing

## Contribution

This paper formulates discretionary lane changing as a game that trades travel-time gains against collision risk for interacting drivers. Calibrated with crash and trajectory data, it identifies a gap between individually preferred and socially desirable maneuvers and translates that gap into guidance for policy and autonomous-vehicle control.

## Bibliographic Information

- Row ID: `paper-2021-12`
- Year: 2021
- Authors: Ang Ji, David Levinson
- Venue: IEEE Transactions on Intelligent Transportation Systems 22(10):6320-6329
- DOI: [10.1109/TITS.2020.2991242](https://doi.org/10.1109/TITS.2020.2991242)
- Citation: Ji, A., and Levinson, D. (2021). Estimating the social gap with a game theory model of lane changing. IEEE Transactions on Intelligent Transportation Systems, 22(10), 6320-6329. https://doi.org/10.1109/TITS.2020.2991242

## Archive Status

- Pipeline target: `UPLOADED`
- Audit upload action: `upload_candidate`
- Rights status: `likely_clear_with_provenance`
- Controlled access status: `none`
- Human subjects status: `no`
- Asset match status: `partial_match`
- Audit timestamp: 2026-05-19 20:10:34

## Paper Evidence

The paper estimates the power-ratio parameter from two-vehicle crash injury data identified in the manuscript as CIREN, validates/calibrates the lane-changing game model using the NGSIM US-101 June 2005 trajectory data filtered to 744 lane-changing cases, and reports simulation case studies.

## Included Local Reference

- `paper/` contains the local paper PDF currently available in the package.
- `code/legacy/shared_sources/lane-changing-social-gap-game-theory-2021.md` points to the canonical shared source package.

This per-paper folder is a pointer package. The actual code/data payload is kept in the shared source archive noted below instead of being duplicated here.

## Shared Source Boundary

The canonical source package is stored once at:

`../../../_shared_sources/lane-changing-social-gap-game-theory-2021`

It contains Ang Ji's supplied MATLAB/R/workbook code/results plus the 2005 NASS/CDS public-source SAS data he identified as the formerly missing CIREN-labelled calibration dataset. The source package also includes CSV sidecars and table metadata for the NASS/CDS files.

The raw NGSIM US-101 trajectory files are public external source data; the package documents that dependency rather than duplicating the raw public trajectory files here.

## Upload Boundary Checklist

Use `PACKAGE_MANIFEST.csv` as the upload checklist.

- Include from this folder: `README.md`, manifest sidecars, and `code/legacy/shared_sources/lane-changing-social-gap-game-theory-2021.md`.
- Exclude from public upload unless rights are explicitly cleared: everything under `paper/` (publisher-controlled reference copy).
- Keep code/data provenance anchored to `../../../_shared_sources/lane-changing-social-gap-game-theory-2021` so this paper folder stays lightweight and non-duplicative.

## Remaining Upload Mechanics

No active data-hunt request remains for CIREN/NASS-CDS. Before GitHub upload, confirm repository-level license wording for author-created code/results and apply Git LFS patterns for binary workbook/SAS/catalog/image files if desired.

<!-- package-hardening-status:start -->
## Package Hardening Status

Generated: 2026-05-21 20:19:00 AEST

- Pipeline: `UPLOADED`
- Sidecars added/updated: `PACKAGE_STATUS.md`, `PACKAGE_MANIFEST.csv`, `LICENSE_STATUS.md`.
- Paper reference copies are for local audit convenience and are not public-upload assets without rights review.
- Final GitHub upload should use the manifest include statuses and the license-status note.
<!-- package-hardening-status:end -->

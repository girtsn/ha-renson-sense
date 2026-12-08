# Licence and source provenance

This project is distributed under the [Apache License 2.0](../LICENSE.md), with
attribution in [NOTICE](../NOTICE). This record was prepared on 2026-12-08 against
[master at 5aefda017501db908e409cca39a26fc3b17cbe97](https://github.com/girtsn/ha-renson-sense/tree/5aefda017501db908e409cca39a26fc3b17cbe97).
The [machine-readable record](source-provenance.json) pins the inspected sources.

## Integration origin

The maintainer reports that Renson support pointed directly to the devices'
local HTTP interfaces, against which this integration was developed. That is a
maintainer account of interface discovery, not a claim that Renson supplied or
licensed this implementation, guarantees the endpoints, or endorses the project.
No support correspondence, household addresses or device responses are published.

The repository is standalone, rather than a GitHub fork. Its
[initial commit, 1b58089e16cb4cac6c1b0ef5dbfd014965318a96](https://github.com/girtsn/ha-renson-sense/commit/1b58089e16cb4cac6c1b0ef5dbfd014965318a96),
dated 2025-11-23, contains a small Python integration using Home Assistant's
DataUpdateCoordinator, config flow and sensor APIs, and an aiohttp GET to
`/v1/constellation/sensor`. The reviewed default-branch history is attributed to
the maintainer. The current API client and typed sensor descriptions extend that
implementation; no separately identified upstream Renson implementation, vendored
SDK, firmware source or bundled third-party JavaScript library was found.
Using the same device endpoint or standard Home Assistant API is not evidence
that two projects share implementation code.

## Shared frontend code

The README already credits the maintainer's Tado X and Tylö dashboards. This
review distinguishes those shared widgets from the separate integrations'
inherited backends:

| Renson file | Pinned comparison and result |
| --- | --- |
| `www/chart-hover-tooltip.js` | Byte-identical to `www/x-chart-hover-tooltip.js` in [girtsn/tado-x at e31a9aa9ccc913b41ca633ebe299a059829471e5](https://github.com/girtsn/tado-x/tree/e31a9aa9ccc913b41ca633ebe299a059829471e5/custom_components/tado/www), blob `7b34e6d9789a9e7406995623d1f7502177101393`. The helper first appears in that repository's default history in maintainer commit `fc689d30e1bd62cf0c10633654e2b4a3850f1470`. |
| `www/renson-ventilation-date-range-picker.js` | Its entire calendar body matches Tado's `www/tado-x-date-range-picker.js` at the same pinned revision after changing the `rv`/`xh` function prefixes and component class names. The custom-element registration footer differs for release-scoped Renson tags. The Tado picker first appears in maintainer commit `4ce23441f447c718105fb666266ed37c84673578`; Renson's shared picker is recorded at `3a54b7cb64c576222d7e63d423f536117ef2b115`. |
| `www/renson-ventilation-loader.js` and `www/renson-ventilation-panel.js` | Maintainer-added integration-specific dashboard code, first present in Renson's default history at `5c7c67ca6fb8626c512bb724a03a2b6c36b6fc52`, with later history/cache/locale/export improvements. The managed-panel design also draws on the maintainer's Tado dashboard. |
| `brand/icon.svg`, `brand/icon.png`, `brand/icon@2x.png` | Maintainer-added integration artwork and rendered sizes, introduced in default history at `80cb8712d5c89710aca67333cbc49d61f26fc6cf`; the SVG source is blob `3e175110a87a32ec4b4a9bcd59d77339ff134a9a`. |

Paths in this table are relative to `custom_components/renson_sense`, or
`custom_components/tado` for the Tado comparisons. Tado's pinned root
`LICENSE.md` is Apache-2.0, blob `261eeb9e9f8b2b4b0d119366dda99c6fd7d35c64`;
this repository carries the same standard licence text. The common frontend
additions are the maintainer's ecosystem work and are covered by this grant.
No Tado inherited Python base or Tylö inherited backend is imported into Renson
as part of this licensing change. Tylö's separate upstream licence question is
not resolved or relicensed by this record.

## Other solutions using the same interfaces

This integration is not claimed to be the first use of Renson's local API:

- [PatHA / Philip Cooper's community discussion and REST YAML example](https://community.home-assistant.io/t/renson-sense/688005/17)
  describes `/v1/constellation/sensor` in January 2025, before this repository.
  That is prior community work on the interface; its YAML is not bundled here.
- [Pieter-Geerts/rensonwaves at 6e809f1a58883c5d1e5f2f029dcd540b3e602385](https://github.com/Pieter-Geerts/rensonwaves/tree/6e809f1a58883c5d1e5f2f029dcd540b3e602385)
  implements overlapping WAVES sensors and room boost/silent controls under the
  separate `renson_waves` domain. Its initial commit
  `e4ebba057a4f16997d562984691b454882b6159d` is dated 2026-02-09, after this
  repository's initial commit. It declares MIT. A comparison of both initial
  trees and both inspected current trees found no identical Python, JavaScript,
  JSON, YAML or Markdown blobs. Comparing every pair of current integration
  Python files found no contiguous matching block of six or more lines. The
  implementations also differ structurally: that project uses separate
  client/coordinator modules and per-sensor subclasses; this project uses the
  HA-managed session, a request lock and typed sensor descriptions. Endpoint and
  parameter-name overlap is expected. No code was imported from that project
  during this work, and no assertion is made about its source ancestry.
- Home Assistant's [built-in Renson integration](https://www.home-assistant.io/integrations/renson/)
  documents Endura Delta support; it is not the same Sense/Waves integration.

These are related-work references, not declarations that their code was copied
or grants to redistribute their source under this project's licence.

## Scope, contributions and distribution

This is a bounded repository/history comparison, supported by the maintainer's
account; commit authorship and source similarity cannot prove the origin of
every line. If a distinct copied work is identified, preserve its original
licence/notices and resolve its provenance before redistribution. Runtime
dependencies, vendor firmware and separately distributed projects retain their
own terms. Product names and interface knowledge are not a grant to vendor code.

[External sensor PR #12](https://github.com/girtsn/ha-renson-sense/pull/12) was
unmerged at this review and is excluded from this provenance finding. Its
contribution rights and compatibility must be established before a future merge;
adding a licence now does not retroactively establish permission for an earlier
unmerged submission. Future contributions are reviewed against this project's
Apache-2.0 terms with any applicable original notices retained.

This change adds licence/attribution/documentation only. The installable tree
`484b04173eb4990025609242d7d951006b578541`, `hacs.json` blob
`9c60f6e697245c76730c9f9cfecfe007a515349c`, application version 0.3.10, entity and
statistic IDs, measurement semantics, settings and historical data are unchanged.
Published tags and archives remain immutable. Root licence/notice files are
available in this repository and future source archives; they are not inserted
into existing release archives. A HACS installation may omit root documentation.
Retain the licence and applicable notices when redistributing the code. No Home
Assistant installation, restart or live device test is claimed by this review.

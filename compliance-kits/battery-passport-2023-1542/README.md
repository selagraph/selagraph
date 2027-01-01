# Battery passport / DPP kit — Regulation (EU) 2023/1542, Annex XIII

**Status: proposal and runnable artifacts for owner review.** Technical mapping
aid, not legal advice; the regulation text in force governs.

| | |
|---|---|
| Instrument | Regulation (EU) 2023/1542 (Batteries Regulation), Annex XIII; Art. 13, 14, 77, 78; Annex VI |
| First mandatory DPP | **18 February 2027** — LMT batteries, industrial batteries > 2 kWh, EV batteries (Art. 77(1)) |
| QR code | From 18 February 2027 all batteries bear a QR code (Art. 13(6), Annex VI Part C) |
| DPP registry | Central Registry and testing environment launched 20 July 2026 (Implementing Regulation (EU) 2026/1778) |
| Proposed model module | `dpp` — namespace `https://www.selagraph.org/ns/dpp#` (not yet in the registry) |
| Build priority | First kit built (roadmap §4.2 recommendation: deepest model/data fit, first mandatory DPP) |

## What is here

| File | Purpose |
|---|---|
| [model.selm](model.selm) | Canonical LML model: `BatteryPassport`, `BatteryModelData`, `DismantlingInformation`, `IndividualBatteryData`, enums `BatteryCategory`, `AccessLevel`, `BatteryStatus`, and the `dpp` profile declaring `html`, `pdf`, `json`, `jsonld` projections. |
| [example.sel](example.sel) | A filled industrial-battery passport with all Annex XIII point 1 data slots, point 2 dismantling information and point 4 individual data, plus assertions. Checks clean on engines 0.0.19 and 0.0.21. |
| [obligations.sel](obligations.sel) | Art. 77 requirements, a limit and a conformance-test as `primmel.*` profile instances: preserved and delegated (`SG-Profile-004`). |
| [assertions.md](assertions.md) | The assertion catalogue (model constraints and document assertions) and seeded errors. |
| [checklist.md](checklist.md) | Requirement → Annex XIII point → model slot/assertion → projection → proposed case → status. |
| [projections.md](projections.md) | Target status and the DPP / AAS / iiRDS mapping templates. |
| [templates/dpp-mapping.yaml](templates/dpp-mapping.yaml) | Annex XIII data point → model slot → access tier template. |
| [templates/aas-mapping.yaml](templates/aas-mapping.yaml) | IDTA 02099-1 `DppMetadata` and IDTA 02004 `HandoverDocumentation` templates. |
| [templates/iirds-mapping.yaml](templates/iirds-mapping.yaml) | iiRDS/H handover mapping template. |
| [cases.proposed.yaml](cases.proposed.yaml) | Proposed R8 cases for `selagraph/testsuite` (not yet in the suite). |

## Status

| Capability | Status |
|---|---|
| Model fill-in validation (`model.selm` + `example.sel`, assertions) | **Runs today** on engine 0.0.21 |
| JSON-LD / JSON / HTML / PDF projections | **Runs today** on engine 0.0.21 (deterministic across two runs; no emitted loss lines) |
| Primmel requirement/limit/conformance-test preservation | **Profile-preserved** (`SG-Profile-004` delegated; no verdict fabricated) |
| iiRDS/H, AAS and DPP payload projections | **Engine 0.0.21 generic adapter targets** (`iirds`, `aas-json`) run deterministically; kit mapping templates remain plans, content fidelity unmeasured; no `dpp` payload target |
| DPP registry / eIDAS credential integration | **Not implemented** — outside the engine today |
| Signed provenance manifest (NISO TRACE MPP / C2PA-style) | **Engine 0.0.21 `provenance create` / `verify`** available; unsigned smoke only (verified on this example: `valid: true`, `signature_verified: null`), no signed manifest claimed; Extension 7 chain anchor works today |
| Kit model in the registry | **Proposed** — not in the released suite registry at `1d69270`; imported by path |
| Conformance cases in the suite | **Proposed** — 29 kit cases pass in a scratch mini-suite on 0.0.21; not in the 527-case suite ([../shared/validation-plan.md](../shared/validation-plan.md)) |

## Alignment notes

- **Harmonised DPP standards:** EN 18216, EN 18219–18223, EN 18239 and EN
  18246 (six in the OJ at the roadmap research date). The kit does not guess
  their data field names; the templates record where each is to be pinned.
- **AAS:** IDTA 02099-1 `DppMetadata` (with `digitalProductPassportId`,
  `uniqueProductIdentifier`, `granularity`, `dppSchemaVersion`, `dppStatus`,
  `contentSpecificationIds`) and IDTA 02004 `HandoverDocumentation`
  (`Documents`). See `templates/aas-mapping.yaml`; semanticIds are
  placeholders to be read from the published IDTA packages.
- **iiRDS / iiRDS-H / IEC 63485:** `iirds:Package` / `iirds:Document` /
  `iirds:Topic`; the 2027 IEC 63485 edition is a moving target and the adapter
  must pin its version.
- **ISO/IEC 15459:** the unique identifier and QR code compliance (Art. 77(3))
  is external to the Selagraph model; the `identifier` and `qr-link` slots
  record it. No pattern validation of the identifier is claimed.
- **Access tiers:** Annex XIII points 1–4 map to the `AccessLevel` enum
  (`public`, `legitimate-interest`, `notified-body`, `commission`). Extension 7
  `security.protected` and capabilities enforce the protected view
  ([../shared/provenance.md](../shared/provenance.md)).

## Honest boundaries

- The kit is a **technical mapping**, not a conformity assessment and not
  legal advice. The carbon-footprint format is pending an implementing act;
  the Commission's 2026 guidance lists data points not filled/displayed as of
  18 February 2027 (e.g. the carbon-footprint label, and Annex XIII 1(l)
  optional for LMT).
- Annex XIII point 3 (test reports) and detailed point 2 composition/part
  numbers are not modelled yet; the checklist marks them proposed.
- The DPP registry protocol, resolver, eIDAS credentials and access
  enforcement are outside engine 0.0.21; there is no `dpp` payload target. The
  generic `iirds` / `aas-json` adapter targets run deterministically on the
  example, but kit-specific mapping fidelity is not measured.
- `selagraph check obligations.sel` reports `SG-Profile-004` by design; the
  model and example check clean.
- No external filing, liaison or publication. Owner approval is required for
  any external use.

## Owner decisions

- Legal review of the Annex XIII summaries and the "where applicable" data
  points per battery category.
- Whether to add point 3 (test reports) and detailed point 2 slots.
- Which IDTA submodel versions and harmonised DPP standards the adapter pins.
- Whether to publish the `dpp` model in the registry and its version.
- Any external use of the kit.

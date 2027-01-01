# Battery passport kit — requirement → clause/case checklist

Instrument: **Regulation (EU) 2023/1542** (Batteries Regulation), Annex XIII
(battery passport), Art. 13, Art. 77, Art. 78, Annex VI.
First mandatory DPP: **18 February 2027** for LMT batteries, industrial
batteries with capacity greater than 2 kWh and electric vehicle batteries
(Art. 77(1)). The DPP Central Registry and testing environment were launched
on 20 July 2026 (Implementing Regulation (EU) 2026/1778).

The clause references are summaries of the published instrument; the text in
force governs. Status vocabulary: [../README.md](../README.md#shared-status-vocabulary).

## Passport identity, QR code and access (Art. 13, Art. 77–78, Annex VI)

| ID | Clause | Requirement (summary) | Model / assertion | Projection / template | Case | Status |
|---|---|---|---|---|---|---|
| DPP-01 | Art. 77(1) | From 18 Feb 2027, LMT / industrial >2 kWh / EV batteries have an electronic record (battery passport) | `dpp.battery-passport` (`category` enum); `model-data`, `individual-data` | JSON-LD (runs today); DPP payload template | 001 | Runs today (model); registry integration pending |
| DPP-02 | Art. 77(2)–(3) | Unique identifier and QR code complying with the ISO/IEC 15459 parts | `identifier`, `qr-link`; A-DPP-01, A-DPP-03 | JSON-LD (runs today) | 002 | Runs today |
| DPP-03 | Art. 13(6)–(7), Annex VI Part C | QR code printed/engraved indelibly and linked to the passport | `qr-link`; A-DPP-03 | HTML/PDF/JSON-LD (runs today) | 002 | Runs today (recorded; physical marking is a process step) |
| DPP-04 | Art. 77(5), Art. 78 | Open standards, interoperability, machine-readable, structured, searchable, no vendor lock-in, tiered access | `access` enum on each data block; [projections.md](projections.md) | JSON-LD (runs today); AAS/iiRDS template | 005 | Runs today (tier recorded); cross-system interoperability pending |
| DPP-05 | Art. 77(9), Art. 78 | Access rights for public, legitimate-interest persons, notified bodies/market surveillance and the Commission | `access` enum `public`, `legitimate-interest`, `notified-body`, `commission` | JSON-LD (runs today) | 005 | Runs today |
| DPP-06 | Annex XIII point 1 | Publicly accessible battery-model data | `model-data` → `dpp.battery-model-data`; `access: public`; A-DPP-04 | JSON-LD (runs today) | 005 | Runs today |
| DPP-07 | Implementing Reg. (EU) 2026/1778 | DPP registry registration and testing environment | `registry` slot (URL of the passport record) | Template only — registry API is outside the engine | — | Proposed — DPP adapter |

## Annex XIII point 1 — publicly accessible battery-model data

| ID | Annex XIII | Data point (summary) | Model slot / assertion | Case | Status |
|---|---|---|---|---|---|
| DPP-10 | 1(a) | Information specified in Annex VI Part A | `manufacturer`, `model`, `category` (Annex VI Part A general battery information) | 001 | Runs today |
| DPP-11 | 1(b) | Material composition: chemistry, hazardous substances (other than Hg/Cd/Pb), critical raw materials | `material-composition`, `hazardous-substances`, `critical-raw-materials` | 001 | Runs today |
| DPP-12 | 1(c) | Carbon footprint declaration (Art. 7(1)–(2)) | `carbon-footprint`; A-DPP-05 | 001 | Runs today (value recorded; format pending implementing act) |
| DPP-13 | 1(d) | Responsible sourcing (Art. 52(3) report) | `responsible-sourcing`; A-DPP-15 | 001 | Runs today |
| DPP-14 | 1(e) | Recycled content (Art. 8(1)) | `recycled-content`; A-DPP-06 | 001 | Runs today |
| DPP-15 | 1(f) | Share of renewable content | `renewable-content` (optional slot) | 001 | Runs today |
| DPP-16 | 1(g) | Rated capacity (Ah) | `rated-capacity`; A-DPP-12 | 001 | Runs today |
| DPP-17 | 1(h) | Minimum, nominal and maximum voltage, with temperature ranges where relevant | `voltage` | 001 | Runs today |
| DPP-18 | 1(i) | Original power capability (W) and limits | `power-capability` | 001 | Runs today |
| DPP-19 | 1(j) | Expected lifetime in cycles and the reference test | `expected-lifetime`, `reference-test`; A-DPP-13, A-DPP-14 | 001 | Runs today |
| DPP-20 | 1(k) | Capacity threshold for exhaustion (EV batteries) | `capacity-threshold` (optional slot, EV only) | — | Runs today (optional) |
| DPP-21 | 1(l) | Temperature range the battery can withstand when not in use | `temperature-range` | 001 | Runs today |
| DPP-22 | 1(m) | Commercial warranty period for calendar life | `warranty`; A-DPP-09 | 001 | Runs today |
| DPP-23 | 1(n) | Initial round-trip energy efficiency and at 50 % cycle life | `round-trip-efficiency` | 001 | Runs today |
| DPP-24 | 1(o) | Internal cell and pack resistance | `internal-resistance` | 001 | Runs today |
| DPP-25 | 1(p) | c-rate of the relevant cycle-life test | `c-rate` | 001 | Runs today |
| DPP-26 | 1(q) | Marking requirements (Art. 13(4)–(5)) | `marking` | 001 | Runs today |
| DPP-27 | 1(r) | EU declaration of conformity | `declaration-of-conformity`; A-DPP-16 | 001 | Runs today |
| DPP-28 | 1(s) | Waste-battery information (Art. 74(1)(a)–(f)) | `waste-information` | 001 | Runs today |

## Annex XIII points 2–4 and the handover alignment

| ID | Clause | Requirement (summary) | Model / assertion | Projection / template | Case | Status |
|---|---|---|---|---|---|---|
| DPP-40 | Annex XIII point 2 | Model data for legitimate-interest persons and the Commission: detailed cathode/anode/electrolyte composition, part numbers/spare sources, dismantling information, cell count/layout, safety measures | `dismantling` → `dpp.dismantling-information` (`exploded-diagram`, `disassembly-sequence`, `fasteners`, `tools`, `cell-count`, `safety-measures`, `access: legitimate-interest`); A-DPP-07, A-DPP-08 | JSON-LD (runs today); iiRDS/AAS template | 001 | Runs today for dismantling; detailed composition/part numbers not modelled yet |
| DPP-41 | Annex XIII point 3 | Test reports for notified bodies, market surveillance and the Commission | not modelled as a data point | — | — | Proposed — add a `dpp.test-report` class with owner/spec review |
| DPP-42 | Annex XIII point 4 | Individual-battery data: performance/durability (Art. 10(1)), state of health (Art. 14), status, use data, state of charge | `individual-data` → `dpp.individual-battery-data`; `performance-durability`, `state-of-health`, `status`, `use-data`, `access`; A-DPP-10, A-DPP-11 | JSON-LD (runs today) | 001, 006 | Runs today |
| DPP-43 | Annex XIII point 4 | Battery status: original, repurposed, re-used, remanufactured, waste | `status` enum `BatteryStatus`; C-DPP-04 | JSON-LD (runs today) | 006 | Runs today |
| DPP-44 | IDTA 02099-1, IDTA 02004 | AAS handover / DPP metadata alignment (`DppMetadata` fields: `digitalProductPassportId`, `uniqueProductIdentifier`, `granularity`, `dppSchemaVersion`, `dppStatus`, `contentSpecificationIds`; `HandoverDocumentation` documents) | [projections.md](projections.md), `templates/aas-mapping.yaml` | Engine 0.0.21 `aas-json` target runs; template remains a plan, fidelity unmeasured | — | Adapter target; fidelity unmeasured |
| DPP-45 | IEC 63485 / iiRDS-H | Handover content package (iiRDS `iirds:Document` / `Topic`) | `templates/iirds-mapping.yaml` | Engine 0.0.21 `iirds` target runs; template remains a plan, fidelity unmeasured | — | Adapter target; fidelity unmeasured |
| DPP-46 | EN 18216, 18219–18223, 18239, 18246 | Harmonised DPP standards (data model, registry, identifiers, interoperability) | Mapping references in [projections.md](projections.md) | Template only | — | Proposed — pin the standards in the DPP adapter |

## Cross-cutting

| Requirement | Artifact | Status |
|---|---|---|
| Executable obligations delegated to Primmel | `obligations.sel`; `SG-Profile-004` | Profile-preserved |
| Provenance / authenticity | Extension 7 `security.chain-anchor`; access tiers via `security.protected` and capabilities; [../shared/provenance.md](../shared/provenance.md) | Runs today (anchor, protect, verify-chain); engine 0.0.21 `provenance create`/`verify` available (unsigned smoke only); eIDAS/registry credential pending |
| AAS / iiRDS / DPP payload | [projections.md](projections.md), `templates/*.yaml` | Engine 0.0.21 generic `aas-json` and `iirds` targets run; templates remain plans, fidelity unmeasured; no `dpp` payload target |
| Conformance cases | `cases.proposed.yaml`; [../shared/validation-plan.md](../shared/validation-plan.md) | Proposed — 29 cases pass in a scratch mini-suite on 0.0.21; not in the 527-case suite |
| Kit model in the registry | proposed module `dpp` | Proposed — not in the released suite registry at `1d69270` |

## Owner decisions

- Legal review and the "where applicable" data-point treatment per battery
  category (the Commission guidance lists points that are not filled or
  displayed as of 18 February 2027).
- Whether to add the point 3 test-report class and detailed composition
  (point 2) slots.
- Which harmonised standards and IDTA submodel versions the DPP adapter pins.
- Whether the kit model is published in the registry and under which version.
- Any external use of the kit.

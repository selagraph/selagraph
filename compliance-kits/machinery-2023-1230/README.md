# EU Machinery digital-instructions kit — Regulation (EU) 2023/1230

**Status: proposal and runnable artifacts for owner review.** Technical mapping
aid, not legal advice; the regulation text in force governs.

| | |
|---|---|
| Instrument | Regulation (EU) 2023/1230 (Machinery Regulation), Art. 10(7)–(8), Annex III point 1.7.4, Annex IV Part A |
| Application | **20 January 2027** (Art. 5 and Annex IV from 20 Jan 2027) |
| Proposed model module | `machinery` — namespace `https://www.selagraph.org/ns/machinery#` (not yet in the registry) |
| Build priority | Second kit built; calendar first (20 Jan 2027) |

## What is here

| File | Purpose |
|---|---|
| [model.selm](model.selm) | Canonical LML model: `InstructionSet`, `InstructionItem`, `TechnicalDocumentation`, the 20-value `ItemCode` enum and the `machinery` profile declaring `html`, `pdf`, `json`, `jsonld` projections. |
| [example.sel](example.sel) | A complete digital instruction set: the 20 Annex III 1.7.4.2 content items, the Art. 10(7)–(8) fields, a technical-documentation block and assertions. Checks clean on engines 0.0.19 and 0.0.21. |
| [obligations.sel](obligations.sel) | Art. 10(7)–(8) requirements, a limit and a conformance-test as `primmel.*` profile instances: preserved and delegated (`SG-Profile-004`). |
| [assertions.md](assertions.md) | The assertion catalogue (model constraints C-MACH and document assertions A-MACH-01 to A-MACH-26) and seeded errors. |
| [checklist.md](checklist.md) | Requirement → clause → model slot/assertion → projection → proposed case → status. |
| [projections.md](projections.md) | Target status and the iiRDS/H and AAS Handover Documentation templates. |
| [templates/iirds-mapping.yaml](templates/iirds-mapping.yaml) | iiRDS/H mapping template (template only). |
| [templates/aas-mapping.yaml](templates/aas-mapping.yaml) | IDTA 02004 Handover Documentation mapping template (template only). |
| [cases.proposed.yaml](cases.proposed.yaml) | Proposed R8 cases for `selagraph/testsuite` (not yet in the suite). |

## Status

| Capability | Status |
|---|---|
| Model fill-in validation (`model.selm` + `example.sel`, assertions) | **Runs today** on engine 0.0.21 |
| JSON-LD / JSON / HTML / PDF projections | **Runs today** on engine 0.0.21 (deterministic across two runs; no emitted loss lines) |
| Primmel requirement/limit/conformance-test preservation | **Profile-preserved** (`SG-Profile-004` delegated; no verdict fabricated) |
| iiRDS/H and AAS Handover Documentation projections | **Engine 0.0.21 generic adapter targets** (`iirds`, `aas-json`) run deterministically on the example; the kit mapping templates remain plans and content fidelity is not measured |
| Signed provenance manifest (NISO TRACE MPP / C2PA-style) | **Engine 0.0.21 `provenance create` / `verify`** available; unsigned smoke only, no signed manifest claimed; Extension 7 chain anchor works today |
| Kit model in the registry | **Proposed** — not in the released suite registry at `1d69270`; imported by path |
| Conformance cases in the suite | **Proposed** — 29 kit cases pass in a scratch mini-suite on 0.0.21; not in the 527-case suite ([../shared/validation-plan.md](../shared/validation-plan.md)) |

## Honest boundaries

- The kit is a **technical mapping**, not legal advice and not a conformity
  assessment. The Annex III 1.7.4.2 list is qualified "where applicable" in
  the instrument; the kit's presence assertions apply the full list as a
  policy for a complete instruction set, with an `applicable` slot for
  production profiles.
- **Digital instructions conditions:** the model records access marking,
  online availability, retention years, paper copy on request and the
  non-professional user safety-information rule; retention and delivery
  timing are process commitments, not model-enforced.
- **Language quality** ("easily understood by users") is a review
  obligation; `language` is recorded in the model.
- Software, connectivity and cybersecurity instruction content (MACH-35) has
  no dedicated item code yet; it is proposed.
- `selagraph check obligations.sel` reports `SG-Profile-004` by design; the
  model and example check clean.
- No external filing, liaison or publication. Owner approval is required for
  any external use.

## Owner decisions

- Legal review of the Art. 10(7), Annex III 1.7.4 and Annex IV summaries.
- Whether to add a dedicated software/connectivity/cybersecurity instruction
  item code.
- Whether the kit model is published in the registry and under which version.
- Any external use of the kit.

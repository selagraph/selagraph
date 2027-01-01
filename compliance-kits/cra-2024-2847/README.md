# CRA Annex II kit — Regulation (EU) 2024/2847

**Status: proposal and runnable artifacts for owner review.** Technical mapping
aid, not legal advice; the regulation text in force governs.

| | |
|---|---|
| Instrument | Regulation (EU) 2024/2847 (Cyber Resilience Act), Annex II (information and instructions to the user), Art. 13 |
| Main obligations | **11 December 2027** (vulnerability reporting applied from 11 September 2026) |
| Proposed model module | `cra` — namespace `https://www.selagraph.org/ns/cra#` (not yet in the registry) |
| Build priority | Third kit built; the CRA kits' Q2–Q3 2027 slot in the roadmap (§4.7) |

## What is here

| File | Purpose |
|---|---|
| [model.selm](model.selm) | Canonical LML model: `UserInformation`, `Instruction`, `InstructionTopic` enum and the `cra` profile declaring `html`, `pdf`, `json`, `jsonld` projections. |
| [example.sel](example.sel) | A filled Annex II user-information document with all six instruction topics and assertions. Checks clean on engines 0.0.19 and 0.0.21. |
| [obligations.sel](obligations.sel) | Annex II and Article 13 requirements, a limit and a conformance-test as `primmel.*` profile instances: preserved and delegated (`SG-Profile-004`). |
| [assertions.md](assertions.md) | The assertion catalogue (model constraints and document assertions) and seeded errors. |
| [checklist.md](checklist.md) | Requirement → Annex II point → model slot/assertion → projection → proposed case → status. |
| [projections.md](projections.md) | Target status and the Annex II mapping template. |
| [templates/cra-user-info-mapping.yaml](templates/cra-user-info-mapping.yaml) | Annex II point → field → assertion → delivery target mapping. |
| [cases.proposed.yaml](cases.proposed.yaml) | Proposed R8 cases for `selagraph/testsuite` (not yet in the suite). |

## Status

| Capability | Status |
|---|---|
| Model fill-in validation (`model.selm` + `example.sel`, assertions) | **Runs today** on engine 0.0.21 |
| JSON-LD / JSON / HTML / PDF projections | **Runs today** on engine 0.0.21 (deterministic across two runs; no emitted loss lines) |
| Primmel requirement/limit/conformance-test preservation | **Profile-preserved** (`SG-Profile-004` delegated; no verdict fabricated) |
| SBOM generation | **Out of scope** — `sbom-location` records a URL; the SBOM is CycloneDX 1.7 / SPDX 3.0.1 |
| Signed provenance manifest (NISO TRACE MPP / C2PA-style) | **Engine 0.0.21 `provenance create` / `verify`** available; unsigned smoke only, no signed manifest claimed; Extension 7 chain anchor works today |
| Kit model in the registry | **Proposed** — not in the released suite registry at `1d69270`; imported by path |
| Conformance cases in the suite | **Proposed** — 29 kit cases pass in a scratch mini-suite on 0.0.21; not in the 527-case suite ([../shared/validation-plan.md](../shared/validation-plan.md)) |

## Honest boundaries

- The kit covers **Annex II user information**; it does not cover Annex I
  essential cybersecurity requirements, Annex VII technical documentation, or
  the vulnerability-reporting duties (11 September 2026).
- Annex II points 6, 9 and 8(f) are qualified ("where applicable", "where the
  manufacturer makes the SBOM available", "where the product is intended for
  integration"): the fields are optional in the model where the legal text
  says so, and the checklist states the qualification.
- The SBOM is not generated; `sbom-location` is a link to the manufacturer's
  CycloneDX 1.7 or SPDX 3.0.1 artefact.
- The availability period and the "language easily understood" quality are
  process/review obligations; the model records `availability-years` and the
  document locale.
- `selagraph check obligations.sel` reports `SG-Profile-004` by design; the
  model and example check clean.
- No external filing, liaison or publication. Owner approval is required for
  any external use.

## Owner decisions

- Legal review of the Annex II summaries and the "where applicable" items.
- Whether to add a `cra.technical-documentation` class mirroring Annex VII
  content.
- Whether to publish the `cra` model in the registry and its version.
- Any external use of the kit.

# 2027 compliance kits

**Status: proposals and runnable artifacts for owner review.** This directory
implements the artifact side of
[selagraph/selagraph#33](https://github.com/selagraph/selagraph/issues/33),
a child of the [2027 roadmap](../ROADMAP-2027.md). It is a technical mapping
aid, not legal advice: the regulation text governs, and every clause reference
is a summary that must be verified against the text in force before reliance.
Nothing here is a filing, liaison, public claim or external action; any
external use is owner-approved ([ROADMAP-2027 §4.4](../ROADMAP-2027.md#44-standards-governance-and-owner-approved-outreach)).

Each kit maps one EU 2027 obligation onto Selagraph models, assertions,
projections and a proposed conformance-case set. It was re-verified on engine
0.0.21 on 2027-01-01 where the capability exists and marks explicitly what is
not implemented or not measured yet; see
[../programs/readiness-evidence.md](../programs/readiness-evidence.md) and the
raw artefact
[../showcase/measurements/2027-01-01-engine-0.0.21-internal-readiness](../showcase/measurements/2027-01-01-engine-0.0.21-internal-readiness/README.md).

| Kit | Instrument | First application | Directory |
|---|---|---|---|
| EU Machinery — digital instructions | Regulation (EU) 2023/1230, Art. 10(7)–(8), Annex III 1.7.4, Annex IV Part A | **20 Jan 2027** | [machinery-2023-1230](machinery-2023-1230/README.md) |
| EU Battery passport / DPP | Regulation (EU) 2023/1542, Art. 13, Art. 77, Annex XIII, Annex VI | **18 Feb 2027** | [battery-passport-2023-1542](battery-passport-2023-1542/README.md) |
| EU Cyber Resilience Act — user information | Regulation (EU) 2024/2847, Annex II, Art. 13 | **11 Dec 2027** | [cra-2024-2847](cra-2024-2847/README.md) |

The build order in the kit directories follows the research recommendation in
the roadmap (§4.2): Battery/DPP first for model depth (it is the first mandatory
DPP), then Machinery, then CRA. The calendar order is Machinery (20 Jan),
Battery/DPP (18 Feb), CRA (11 Dec).

## What a kit contains

| File | Purpose |
|---|---|
| `model.selm` | The kit's canonical LML model: namespace, classes, slots, cardinalities, enums and a `profile` block declaring the projections (`html`, `pdf`, `json`, `jsonld`). |
| `example.sel` | A working fill-in of the model with document assertions. Runs `selagraph check` clean on engine 0.0.19 and 0.0.21. |
| `obligations.sel` | The executable obligations as `primmel.*` profile instances (`requirement`, `limit`, `conformance-test`): preserved and delegated to the Primmel evaluator, never reimplemented. `selagraph check` reports `SG-Profile-004` by design. |
| `assertions.md` | The assertion catalogue: model constraints and document assertions, each mapped to a regulatory requirement, expected diagnostic and proposed case. |
| `checklist.md` | Requirement → regulation clause → model element / assertion → projection target → proposed case → status. |
| `projections.md` | Projection templates and per-target status (HTML/PDF/JSON-LD/JSON run today; engine 0.0.21 also has generic adapter targets; kit-specific iiRDS/AAS/DPP mappings remain template-only plans). |
| `templates/` | Mapping templates for targets without a kit-specific verified mapping; clearly marked `template-only`. |
| `cases.proposed.yaml` | Proposed R8 conformance/validation cases for `selagraph/testsuite`, in the suite's case format. Not yet in the suite (29 pass in a scratch mini-suite on 0.0.21). |
| `README.md` | Kit overview, status boundaries, owner decisions and cross-repo changes needed. |

## Shared status vocabulary

- **Runs today** — exercised in this repository on engine 0.0.21 with
  `selagraph check`, `selagraph project` or `selagraph matrix` (see
  [shared/architecture.md](shared/architecture.md) and
  [../programs/readiness-evidence.md](../programs/readiness-evidence.md)).
- **Profile-preserved** — uses the merged canonical LML profile / Primmel
  embedding: the data is preserved losslessly, the executable semantics are
  delegated (`SG-Profile-004`), and no external evaluator is configured here;
  `selagraph evaluator` reports the same delegation without an evaluator.
- **Adapter target (generic)** — engine 0.0.21 accepts the target
  (`niso-sts`, `jats`, `dita`, `s1000d`, `iirds`, `aas-json`, `linkml`,
  `shacl`, `owl`, `xliff`) and runs deterministically on the kit examples, but
  the kit-specific mapping fidelity is not measured; this is not a compliance
  claim.
- **Template only** — a mapping or checklist whose target has no verified
  kit-specific mapping. There is no `dpp` payload target in engine 0.0.21.
- **Proposed** — a cross-repo change (registry publication, conformance cases,
  specification guide, website page) that this design-repo PR does not make.

## Shared documents

- [shared/architecture.md](shared/architecture.md) — the kit anatomy, the
  model/assertion/Primmel/projection split, the merged-capability ledger and
  the commands to run the artifacts today.
- [shared/provenance.md](shared/provenance.md) — the Extension 7
  security/provenance overlay: classification, protected content, chain
  anchors, `protect` and `verify-chain`, and the engine 0.0.21
  `provenance create` / `verify` capability.
- [shared/validation-plan.md](shared/validation-plan.md) — the conformance and
  validation cases plan: R8 case shapes, the proposed `compliance` suite
  document, clause naming, gate checks and the cross-repo changes needed in
  `selagraph/testsuite` and `selagraph/docs`.
- [../programs/readiness-evidence.md](../programs/readiness-evidence.md) —
  the internal engine 0.0.21 readiness checks, projections and seeded-error
  smoke (not a benchmark or partner result).

## Honest status boundaries

- **The kit models are proposals.** `machinery`, `dpp` and `cra` are not in
  the standard model registry; each `example.sel` imports its model by path
  (`use machinery from "model.selm"`). The released suite registry at
  `1d69270` carries the standard models, not the kit modules; publication in
  `selagraph-models` (namespace, version, checksum, registry index) is a
  cross-repo owner decision, not done here.
- **The regulatory mapping is a technical summary, not legal advice.** Clause
  and annex numbers follow the published instruments as cited in the roadmap;
  an "applicable"/"where applicable" qualification in the legal text stays a
  qualification in the kit (the checklist says where the kit asserts
  presence as a policy choice).
- **Kit-specific iiRDS/H, AAS and DPP payload mappings are not verified.**
  Engine 0.0.21 has generic adapter targets (`niso-sts`, `jats`, `dita`,
  `s1000d`, `iirds`, `aas-json`, `linkml`, `shacl`, `owl`, `xliff`) that run
  deterministically on the kit examples (no emitted `loss:` lines), but the
  templates in each kit's `templates/` directory remain mapping plans and
  content fidelity to them is not measured. There is no `dpp` payload target.
  See [../programs/readiness-evidence.md](../programs/readiness-evidence.md)
  §3 for the boundary.
- **Primmel semantics are not executed here.** `obligations.sel` fills
  Primmel profile classes; `selagraph check` reports `SG-Profile-004`
  (preserved, delegated) and no verdict is fabricated. Engine 0.0.21 has the
  `evaluator` delegation verb; without a configured external evaluator it
  reports the same `SG-Profile-004`, and no evaluator is configured here.
  The Primmel model attribute shapes used here follow the published
  `registry/primmel/1.0/model.selm`; a few examples in the specification prose
  use earlier attribute names (`value`/`unit`, `outcome`/`subject`) that are
  not in the published model — see [shared/architecture.md](shared/architecture.md#known-model-and-prose-drift).
- **The conformance cases are proposed, not in the suite.** The 527-case
  suite at `selagraph/testsuite` `1d69270` (25 samples, 12 interchange
  fixtures) is unchanged and passes on engine 0.0.21 (527/527). The proposed
  29 compliance cases pass in a scratch mini-suite on 0.0.21 (0 failed, 29
  passed); the suite validator was not run on the mini-suite because the
  clause/SHALL traceability gate needs the compliance clauses, so adding them
  needs a testsuite PR and a clause in the specification series (see
  [shared/validation-plan.md](shared/validation-plan.md)).
- **No external filing, liaison or publication.** Owner approval is required
  for any external use or standards-body contact
  ([ROADMAP-2027 §4.4](../ROADMAP-2027.md#44-standards-governance-and-owner-approved-outreach)).
  No third-party repository is contacted or filed against.

## Owner decisions

The following are the owner's decision and are not inferred here:

1. Whether and when to publish the kit models (`machinery`, `dpp`, `cra`) in
   `selagraph-models`, and their namespaces, versions and deprecation windows.
2. Whether to add a `compliance` document to the specification series and
   conformance suite, and the edition/version that carries it.
3. Priority and acceptance of the interoperability targets / kit-specific
   adapter fidelity (iiRDS/H, AAS, DPP payload, standards XML); engine 0.0.21
   provides generic targets, fidelity is unmeasured.
4. Legal review of the requirement summaries and the checklist before any
   public claim of compliance or publication.
5. Any external use of the kits (site, talks, briefings, partner engagement):
   owner-approved only.

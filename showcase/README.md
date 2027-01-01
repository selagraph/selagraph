# Standards-as-code showcase

**Status: proposals and measurement plans for owner review.** This directory
implements the artifact side of
[selagraph/selagraph#34](https://github.com/selagraph/selagraph/issues/34), the
standards-as-code showcase of the [2027 roadmap](../ROADMAP-2027.md). It
records alignment analysis and a case-study plan; it does not claim a
published case study, a measurement that has not been run, or an external
liaison. Any publication, talk, briefing or standards-body contact is a
proposal requiring the owner's prior approval
([ROADMAP-2027 §4.4](../ROADMAP-2027.md#44-standards-governance-and-owner-approved-outreach)).
No third-party repository is contacted or filed against.

## Contents

| File | Purpose |
|---|---|
| [standards-alignment.md](standards-alignment.md) | ISO SMART and NISO STS alignment statement, the construct/element mapping tables, and the required adapters with linked issues. |
| [rice-case-study.md](rice-case-study.md) | The flagship `rice.sel` case study narrative, the workflow, and the measurements and loss/equivalence notes plan. |
| [measurement-protocol.md](measurement-protocol.md) | The reproducible measurement protocol (environment, commands, hashes, record format). |
| [case-study-template.md](case-study-template.md) | The owner-gated case-study / anonymized results report template and publication checklist. |
| [measurements/2027-01-01-engine-0.0.21-internal-readiness](measurements/2027-01-01-engine-0.0.21-internal-readiness/README.md) | Internal readiness smoke on engine 0.0.21 (kit examples, suite, seeded codes); not a benchmark or partner result. |

Programme-level readiness, owner gates and status:
[../programs/readiness-evidence.md](../programs/readiness-evidence.md),
[../programs/owner-approval-checklist.md](../programs/owner-approval-checklist.md),
[../programs/status-tracker.md](../programs/status-tracker.md). No case study
has been published; every external use is owner-gated.

## Position in one paragraph

Selagraph is positioned as the **model layer above NISO STS and ISO OSD**, not
a rival to them: the NISO STS / JATS XML is the publishing backbone, and
Selagraph supplies the typed model graph, assertions and multi-projection
above it. ISO/IEC SMART is the maturity frame (level 0 paper → 1 PDF →
2 machine-readable XML → 3 machine-readable content → 4 machine-interpretable);
the showcase argues for Selagraph at levels 3–4 with NISO STS export as the
level-2 publishing format. Engine 0.0.21 provides adapter targets
(`niso-sts`, `jats`, `dita`, `s1000d`, `iirds`, `aas-json`, `linkml`,
`shacl`, `owl`, `xliff`) and they run deterministically on the kit examples
([readiness evidence](../programs/readiness-evidence.md)); the mapping tables
below remain the design contract and their fidelity on `rice.sel` is not yet
measured.

## The flagship `rice.sel`

- Canonical copy: `selagraph/docs` `samples/rice.sel` (the G4 reference
  document, rewritten as an edition-5 model fill-in).
- It exercises the preamble and imports, the document metadata as the
  `bibdata` slot, typed sections with delegated titles, terms as glossarist
  `Concept` fill-ins, a Relaton bibliography, formulas, references and
  assertions.
- It is in the conformance sample corpus:
  `selagraph/selagraph-rs#158` (sample corpus), `selagraph/testsuite#16`
  (corrected reference document in the corpus), `selagraph/docs#61` (rice
  reference document and worked commands) and `selagraph/docs#66` (aligned
  profile model and examples). `selagraph/docs#55` is closed.
- The copy in this design repository (`../rice.sel`) is the edition-5
  rewrite from `selagraph/selagraph#23`; the docs copy is the canonical one
  and carries the later G4/spec alignment fixes. The case study uses the docs
  copy.

## Honest status boundaries

| Item | Status |
|---|---|
| `rice.sel` in the sample/conformance corpus | **Merged** (docs; testsuite#16; selagraph-rs#158) |
| `selagraph check` / `evaluate` / `project` on a `rice.sel` copy | `rice.sel` smoke recorded on engine 0.0.19 ([rice-case-study.md](rice-case-study.md#smoke-measurement-0)); on engine 0.0.21 the released suite registry at `1d69270` lacks the `math` model, so the suite `samples/rice.sel` reports `SG-Model-001`; no 0.0.21 `rice.sel` measurement exists yet. Kit examples were checked on 0.0.21 ([readiness evidence](../programs/readiness-evidence.md)). |
| NISO STS / JATS export | **Adapter targets in engine 0.0.21** (`niso-sts`, `jats`); run deterministically on the kit examples; fidelity on `rice.sel` and against the mapping tables is not yet measured. The `xml` target remains generic node XML. |
| NISO STS / JATS mapping tables | **Written here** as alignment analysis; element names follow the JATS-based NISO STS family and must be verified against ANSI/NISO Z39.102-2022 before implementation. |
| Benchmark comparison vs AsciiDoc/Metanorma/DITA-OT/Typst | **No partner/baseline comparison run in this repository**; engine 0.0.21 includes benchmark tooling/report (selagraph-rs#153 closed) and the internal readiness smoke records no timings. |
| Published case study / public proof page | **Not done** — proposal; partner consent + owner approval required |
| ISO SMART / CEN OSD / NISO STS liaison | **Not done** — proposal; owner approval required. No filing. |
| Signed provenance manifest (NISO TRACE MPP / C2PA) | **Engine 0.0.21 has `provenance create` / `verify`** (verified unsigned on the battery kit example: `valid: true`, `signature_verified: null`; [readiness evidence](../programs/readiness-evidence.md)); signed manifests / registry credentials are not claimed. |

## Owner decisions

1. Whether and where to publish the case study (site page, blog, conference).
2. Any standards-body liaison (ISO SMART / CEN OSD / NISO STS, LinkML, DITA,
   S1000D, iiRDS) — approval first, draft text shown before posting.
3. Acceptance of the engine 0.0.21 adapter outputs and the plan to measure
   NISO STS / JATS fidelity on `rice.sel`
   ([selagraph-rs#149](https://github.com/selagraph/selagraph-rs/issues/149)
   merged in 0.0.21).
4. Which baseline workflow the benchmark compares against and the measurement
   hardware/method
   ([selagraph-rs#153](https://github.com/selagraph/selagraph-rs/issues/153)
   merged in 0.0.21; no partner baseline measured here).
5. The Edition 1.0 freeze and standards-alignment statement submission
   ([selagraph/docs#56](https://github.com/selagraph/docs/issues/56),
   [selagraph/docs#59](https://github.com/selagraph/docs/issues/59)).
6. Publication, partner use and any external claim — recorded as owner
   decisions under [../programs/decisions/](../programs/decisions/README.md).

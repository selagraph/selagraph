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

## Position in one paragraph

Selagraph is positioned as the **model layer above NISO STS and ISO OSD**, not
a rival to them: the NISO STS / JATS XML is the publishing backbone, and
Selagraph supplies the typed model graph, assertions and multi-projection
above it. ISO/IEC SMART is the maturity frame (level 0 paper → 1 PDF →
2 machine-readable XML → 3 machine-readable content → 4 machine-interpretable);
the showcase argues for Selagraph at levels 3–4 with NISO STS export as the
level-2 publishing format. The claim is a design position with linked adapters,
not yet a demonstrated export: there is no NISO STS / JATS target in engine
0.0.19 ([selagraph-rs#149](https://github.com/selagraph/selagraph-rs/issues/149)).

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
| `selagraph check` / `evaluate` / `project` on a `rice.sel` copy | **Runs today** on engine 0.0.19 (smoke measurements in [rice-case-study.md](rice-case-study.md#smoke-measurement-0)) |
| NISO STS / JATS export | **Not implemented** — [selagraph-rs#149](https://github.com/selagraph/selagraph-rs/issues/149). The `xml` target is the generic node XML, not NISO STS. |
| NISO STS / JATS mapping tables | **Written here** as alignment analysis; element names follow the JATS-based NISO STS family and must be verified against ANSI/NISO Z39.102-2022 before implementation. |
| Benchmark comparison vs AsciiDoc/Metanorma/DITA-OT/Typst | **Not run** — [selagraph-rs#153](https://github.com/selagraph/selagraph-rs/issues/153) |
| Published case study / public proof page | **Not done** — proposal; owner approval required |
| ISO SMART / CEN OSD / NISO STS liaison | **Not done** — proposal; owner approval required. No filing. |
| Signed provenance manifest (NISO TRACE MPP / C2PA) | **Not implemented** — [selagraph-rs#151](https://github.com/selagraph/selagraph-rs/issues/151); Extension 7 chain anchor works today |

## Owner decisions

1. Whether and where to publish the case study (site page, blog, conference).
2. Any standards-body liaison (ISO SMART / CEN OSD / NISO STS, LinkML, DITA,
   S1000D, iiRDS) — approval first, draft text shown before posting.
3. Priority and scope of the NISO STS / JATS adapter
   ([selagraph-rs#149](https://github.com/selagraph/selagraph-rs/issues/149)).
4. Which baseline workflow the benchmark compares against and the measurement
   hardware/method ([selagraph-rs#153](https://github.com/selagraph/selagraph-rs/issues/153)).
5. The Edition 1.0 freeze and standards-alignment statement submission
   ([selagraph/docs#56](https://github.com/selagraph/docs/issues/56),
   [selagraph/docs#59](https://github.com/selagraph/docs/issues/59)).

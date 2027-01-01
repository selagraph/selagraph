# Flagship case study: `rice.sel` → validation → projections

**Status: case-study narrative and measurement plan; not yet published.**
This file is the story and the method for a reproducible standards-as-code
case study of `rice.sel`, the reference document of the language (Selagraph
G4). It reports only measurements that have a recorded run artefact; the
smoke run at the end was made on engine 0.0.19 and records its method. Any
publication (site page, blog, conference) requires the owner's prior
approval; no external claim or liaison is made here.

The engine 0.0.21 internal readiness smoke (kit examples, 527-case suite,
seeded diagnostics) is in
[measurements/2027-01-01-engine-0.0.21-internal-readiness](measurements/2027-01-01-engine-0.0.21-internal-readiness/README.md)
and [../programs/readiness-evidence.md](../programs/readiness-evidence.md). It
is not a `rice.sel` measurement and not a published case study. The report
template is [case-study-template.md](case-study-template.md); publication is
owner-gated ([../programs/owner-approval-checklist.md](../programs/owner-approval-checklist.md)).

Implements the flagship case-study part of
[selagraph/selagraph#34](https://github.com/selagraph/selagraph/issues/34).

## 1. The document and its provenance

| Item | Detail |
|---|---|
| Canonical source | `selagraph/docs` `samples/rice.sel` — a complete international standard converted from its AsciiDoc source in 2018 and rewritten as an edition-5 model fill-in |
| Docs history | `selagraph/docs#61` (rice reference document and worked commands), `selagraph/docs#66` (aligned profile model and examples); `selagraph/docs#55` closed |
| Conformance corpus | `selagraph/testsuite#16` (corrected rice reference document in the sample corpus) |
| Engine sample corpus | `selagraph/selagraph-rs#158` (add the rice reference document to the sample corpus) |
| Design-repo copy | `../rice.sel`, the edition-5 rewrite from `selagraph/selagraph#23`; the docs copy is canonical and carries later alignment fixes (math shorthand, image alternative text, terminology, assertions) |
| Spec reference | Selagraph G4, *Sample corpus*, §"The reference document: rice.sel" |

The published case study uses the **docs** copy, not the design-repo copy.

## 2. What `rice.sel` exercises

- the preamble, model imports (`iso-standard`, `glossarist`, `relaton`,
  `pubid`, `math`, `units`) and module configuration;
- the document metadata as the `bibdata` slot of the document model, with a
  `pubid.iso` identifier and a Relaton bibliographic item;
- typed sections, clauses and annexes, with titles delegated to the document
  model's regions (`iso-standard.foreword`, `.scope`, `.terms`, `.normref`,
  `.annex`);
- terms and definitions as fill-ins of the terminology model (glossarist
  `Concept`: designations, definitions, notes, sources);
- the bibliography and normative references as Relaton bibliographic items;
- formulas (`math.formula`) and quantities (`units.quantity`, expression
  values);
- references and cross-references (`#id`, `xref(...)`);
- assertions (`assert`): scope is unique, terms section unique and non-empty,
  one normative-references section.

## 3. The workflow

Prerequisites: engine 0.0.21 (the smoke measurement 0 below was recorded on
0.0.19 and kept as historical), a checkout of `selagraph/docs` and of
`selagraph/selagraph-models` (registry). Record the commit of each. On the
released 527-case suite registry the `math` model is missing, so `use math`
reports `SG-Model-001`; re-run these commands on `rice.sel` only once that
registry gap is closed and record the result per
[measurement-protocol.md](measurement-protocol.md).

```sh
# Check the reference document against its imported models
selagraph check samples/rice.sel

# Show the projection matrix the loaded models declare
selagraph matrix samples/rice.sel

# Evaluate and print the graph
selagraph evaluate samples/rice.sel

# Projections that run on engine 0.0.21 (smoke measurement 0 below was 0.0.19;
# engine 0.0.21 also has niso-sts, jats, dita, s1000d, iirds, aas-json,
# linkml, shacl, owl and xliff targets -- fidelity unmeasured)
selagraph project samples/rice.sel --target html  > out/rice.html
selagraph project samples/rice.sel --target pdf   > out/rice.pdf
selagraph project samples/rice.sel --target jsonld > out/rice.jsonld
selagraph project samples/rice.sel --target json  > out/rice.json
selagraph project samples/rice.sel --target rxl   > out/rice.rxl

# Render with a source map (positions map back to graph nodes)
selagraph render samples/rice.sel --target html --out out/site --source-map

# Canonical LML 1.0 export / import and the fixed point
selagraph export samples/rice.sel > out/rice.lml
selagraph import out/rice.lml > out/rice.roundtrip.sel

# The conformance suite
selagraph test --conformance testsuite/
```

Notes:

- The `xml` target in the engine is the generic node XML, **not** NISO STS or
  JATS. Engine 0.0.21 provides separate `niso-sts` and `jats` adapter targets
  (merged with selagraph-rs#149); they run on the kit examples but their
  fidelity on `rice.sel` is not measured; the mapping design is in
  [standards-alignment.md](standards-alignment.md).
- `project --target pdf` is the deterministic paged projection; `render
  --target pdf` writes the file and source map. Use the command recorded in
  the measurement artefact.

## 4. Validation

`rice.sel` carries assertions and validates against its imported models. A
seeded-error demonstration (for the case study and the measurement protocol)
inserts, one at a time:

| Seeded error | Expected diagnostic |
|---|---|
| Remove a required slot (e.g. a term's `id` or a required slot of the document model) | `SG-Type-002` |
| Put a value outside an enum (e.g. a `pubid.iso` stage or a glossarist status) | `SG-Type-004` |
| Break an assertion (e.g. duplicate the scope section or empty the terms) | `SG-Eval-002` |
| Break a reference (`#no-such-anchor`) | `SG-Ref-001` |
| A value violating a declared pattern | `SG-Type-005` (checked at materialization) |

The exact expected code for each seed is recorded with the seeded input in
the artefact; the measurement records caught/missed/false positives and
first-diagnostic latency.

## 5. Projection and loss/equivalence notes

| Target | What it demonstrates | Status | Loss/equivalence notes (to fill per run from stderr `loss:` lines) |
|---|---|---|---|
| `jsonld` | typed graph with `@context`, `@type`, `@id`, slots and content | **Runs today** | record every `loss:` line (e.g. context written once on root) |
| `html` | prose + typed sections rendered for the screen | **Runs today** | record losses (if any) from the projection |
| `pdf` | deterministic paged output with outline and page numbers | **Runs today** | record losses (if any) |
| `json` | wire shape of the graph | **Runs today** | record losses (if any) |
| `rxl` | resolution / cross-reference list target | **Runs today** | record losses (if any) |
| `lml` | wire-form LML target (not the canonical export) | **Runs today** | record losses; canonical LML export is `selagraph export` |
| NISO STS / JATS | standards XML publication | **Engine 0.0.21 target runs** on kit examples ([readiness evidence](../programs/readiness-evidence.md)); `rice.sel` run pending the `math` registry gap; no output/loss claim for rice | alignment table only; fidelity not measured |
| iiRDS/H | handover package | **Engine 0.0.21 `iirds` target runs** on kit examples; kit mapping template remains a plan and fidelity is not measured | template only; no rice claim |
| AAS | handover / DPP submodel | **Engine 0.0.21 `aas-json` target runs** on kit examples; kit mapping template remains a plan, fidelity not measured; no DPP payload target | template only; no rice claim |

Whatever loss report the engine prints is recorded verbatim in the artefact
(`loss-report.txt`). "Zero unexplained loss" is the pass condition (roadmap
§2.3); a loss reported with a spec-stated reason is explained, an unexplained
one is a finding.

## 6. Measurements plan

Using [measurement-protocol.md](measurement-protocol.md):

1. **Timings and memory** for `check`, `evaluate`, `project` (each target) and
   `test --conformance` on the documented hardware: warm-up discard, five runs,
   median/min/max, peak memory (`/usr/bin/time -lp`).
2. **Determinism**: sha256 of each target output identical across the five
   runs; print the hashes.
3. **Loss/equivalence**: stderr `loss:` lines captured; equivalence criteria
   stated for cross-target checks (same node ids and text in document order).
4. **Seeded errors**: the seeded error set above; caught/missed/false
   positives; first-diagnostic latency.
5. **Baseline comparison** (when the owner chooses one;
   [selagraph-rs#153](https://github.com/selagraph/selagraph-rs/issues/153)
   merged the engine benchmark tooling/report in 0.0.21):
   the same scope in the incumbent workflow (e.g. AsciiDoc/Metanorma build,
   DITA-OT, Typst), same hardware and units, or explicitly labelled as
   partner-reported. Not run yet in this repository; no baseline numbers are
   claimed.

### Smoke measurement 0

Recorded to show the workflow runs end to end; it is not the benchmark and
not a comparison.

| Field | Value |
|---|---|
| Date | 2027-01-01 |
| Engine | selagraph 0.0.19 (debug build, workspace commit of the validation clone) |
| Input | `samples/rice.sel` from the `selagraph/docs` main branch at 2027-01-01 (`1e79ef7`) |
| Registry | `selagraph-models` main at 2027-01-01 (`245d859`) |
| Platform | macOS (Darwin 23.1.0), Apple Silicon |
| Command | `selagraph check samples/rice.sel` |
| Result | see the table below |

| Check | Result |
|---|---|
| `selagraph check` exit code | **0** — exit 0, no diagnostics |
| `selagraph check` time (single run, loaded machine) | wall 25.87 s; user 0.64 s; sys 0.03 s; max RSS 48,627,712 bytes |
| `selagraph project --target jsonld` | exit 0; 52,626 bytes; wall 24.68 s / user 0.64 s; sha256 `c8756ffa068cfc9c…` |
| `selagraph project --target html` | exit 0; 97,565 bytes; wall 30.94 s / user 0.67 s; sha256 `6933bd2d03f2937e…` |
| `selagraph project --target pdf` | exit 0; 52,712 bytes; wall 21.95 s / user 0.61 s; sha256 `a3d549b2b13fca58…` |
| `selagraph project --target json` | exit 0; 51,918 bytes; wall 7.55 s / user 0.60 s; sha256 `583510a62bd4d9ff…` |
| `selagraph project --target rxl` | exit 0; 1,149 bytes; wall 20.68 s / user 0.61 s; sha256 `9a5c1567d1c634d5…` |
| Output sha256 determinism | second run confirmed identical for `jsonld`, `html` and `pdf` (same sha256 as the first run); the remaining targets follow the protocol |
| `selagraph matrix` rows | **0** rows (`[]`): with no registry the imported models contribute no projection declarations; with `SELAGRAPH_REGISTRY` set to the model registry, `use math` does not resolve (`SG-Model-001`) because the registry has no `math` model — recorded as a gap, not hidden |
| Loss lines | none printed on stderr for the targets above |
| `lml` target | exit 0; 58,603 bytes |
| Canonical LML export (`selagraph export samples/rice.sel`) | exit 0; 59,338 bytes, begins `lml "1.0"` |

**Caveats.** The engine binary was a debug build and the machine was under
heavy concurrent build load (user CPU about 0.6 s per command; wall times
inflated by scheduling). The wall times are not a benchmark; the user-CPU and
output figures demonstrate the workflow end to end. The `matrix` finding
(empty with the default load; `math` unresolved with the registry set) is a
reported gap to fix, not a result.

**Engine 0.0.21 note (2027-01-01).** Engine 0.0.21 adds the interoperability
adapter targets and provenance create/verify; the internal readiness smoke on
the compliance-kit examples is recorded in
[measurements/2027-01-01-engine-0.0.21-internal-readiness](measurements/2027-01-01-engine-0.0.21-internal-readiness/README.md).
No `rice.sel` measurement on 0.0.21 exists yet: the released suite registry at
`1d69270` has no `math` model, so the suite `samples/rice.sel` reports
`SG-Model-001` for `math`. Re-run the workflow above once that gap is closed;
publication remains owner-gated ([case-study-template.md](case-study-template.md),
[../programs/decisions/](../programs/decisions/README.md)).

## 7. The published narrative (outline)

1. **Problem.** A standards document is authored once and published to many
   surfaces (screen HTML, paged PDF, XML/JATS/STS, linked data, agent
   context). Validation happens at publish time, by people; each output
   re-authors or re-processes the content.
2. **Approach.** Write the standard as a fill-in of imported models
   (`rice.sel`), assert the properties that must hold, and project the same
   graph. Types come from the model library (ISO document, Relaton, pubid,
   glossarist, units, math) as data, not parser keywords.
3. **Evidence.** The workflows in §3 run on the reference document; the
   measurements in §6 report timings, determinism, loss and seeded-error
   detection; the conformance suite run is recorded.
4. **Limits.** NISO STS/JATS, iiRDS/H and AAS are engine 0.0.21 adapter
   targets but their fidelity on `rice.sel` is not measured and there is no
   DPP payload target; the benchmark baseline is pending (#153 merged in
   0.0.21; no partner baseline measured); the case study is a single
   document, not a field study.
5. **Next.** The fidelity measurement on `rice.sel`, the design-partner
   results ([../programs/design-partners.md](../programs/design-partners.md)),
   and the Edition 1.0 freeze ([selagraph/docs#56](https://github.com/selagraph/docs/issues/56)).

## 8. What still has to happen

- Re-run and record the measurements on engine 0.0.21 once the `math` model
  is in the registry (the 0.0.19 smoke above stays historical; the 0.0.21
  internal readiness smoke covers the kit examples only).
- Measure the engine 0.0.21 NISO STS / JATS adapter fidelity on `rice.sel` and
  add the loss/equivalence notes; adapter targets now exist, fidelity is not
  yet measured.
- Publish the case study page only after owner approval; the page cites this
  file, the measurement artefact and a completed
  [case-study-template.md](case-study-template.md). No publication is approved.

## 9. Owner decisions

1. Whether the case study is published, where, and when.
2. The baseline workflow to compare against and the reference hardware.
3. Whether to commission the NISO STS/JATS adapter first.
4. Any external use (talk, post, liaison) — owner-approved only.

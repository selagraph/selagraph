# Flagship case study: `rice.sel` → validation → projections

**Status: case-study narrative and measurement plan; not yet published.**
This file is the story and the method for a reproducible standards-as-code
case study of `rice.sel`, the reference document of the language (Selagraph
G4). It reports only measurements that have a recorded run artefact; the
smoke run at the end was made on engine 0.0.19 and records its method. Any
publication (site page, blog, conference) requires the owner's prior
approval; no external claim or liaison is made here.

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

Prerequisites: engine 0.0.19, a checkout of `selagraph/docs` and of
`selagraph/selagraph-models` (registry). Record the commit of each.

```sh
# Check the reference document against its imported models
selagraph check samples/rice.sel

# Show the projection matrix the loaded models declare
selagraph matrix samples/rice.sel

# Evaluate and print the graph
selagraph evaluate samples/rice.sel

# Projections that run on engine 0.0.19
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
  JATS. Those are pending adapters
  ([selagraph-rs#149](https://github.com/selagraph/selagraph-rs/issues/149));
  the mapping design is in [standards-alignment.md](standards-alignment.md).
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
| NISO STS / JATS | standards XML publication | **Not implemented** — #149 | alignment table only; no output claimed |
| iiRDS/H | handover package | **Not implemented** — #149 | kit templates only |
| AAS | handover / DPP submodel | **Not implemented** — #149 | kit templates only |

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
5. **Baseline comparison** (when the owner chooses one,
   [selagraph-rs#153](https://github.com/selagraph/selagraph-rs/issues/153)):
   the same scope in the incumbent workflow (e.g. AsciiDoc/Metanorma build,
   DITA-OT, Typst), same hardware and units, or explicitly labelled as
   partner-reported. Not run yet; no baseline numbers are claimed.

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
| Output sha256 determinism | first-run hashes recorded above; second-run comparison was still running under heavy machine load when this file was committed — re-run per the protocol to confirm byte-identical output |
| `selagraph matrix` rows | **0** rows (`[]`): with no registry the imported models contribute no projection declarations; with `SELAGRAPH_REGISTRY` set to the model registry, `use math` does not resolve (`SG-Model-001`) because the registry has no `math` model — recorded as a gap, not hidden |
| Loss lines | none printed on stderr for the targets above |
| Canonical LML export | `selagraph export samples/rice.sel` run per the workflow; the recorded artefact is in the run log (not quoted here) |

**Caveats.** The engine binary was a debug build and the machine was under
heavy concurrent build load (user CPU about 0.6 s per command; wall times
inflated by scheduling). The wall times are not a benchmark; the user-CPU and
output figures demonstrate the workflow end to end. The `matrix` finding
(empty with the default load; `math` unresolved with the registry set) is a
reported gap to fix, not a result.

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
4. **Limits.** NISO STS/JATS, iiRDS/H and AAS adaptations are pending (#149);
   the benchmark baseline is pending (#153); the case study is a single
   document, not a field study.
5. **Next.** The adapters, the benchmark, design-partner results
   ([../programs/design-partners.md](../programs/design-partners.md)),
   and the Edition 1.0 freeze ([selagraph/docs#56](https://github.com/selagraph/docs/issues/56)).

## 8. What still has to happen

- Run and record the measurements (benchmark #1, selagraph-rs#153).
- Implement the NISO STS/JATS adapter (#149) to add the standards XML column
  to the projections table with its loss report.
- Publish the case study page only after owner approval; the page cites this
  file and the measurement artefact.

## 9. Owner decisions

1. Whether the case study is published, where, and when.
2. The baseline workflow to compare against and the reference hardware.
3. Whether to commission the NISO STS/JATS adapter first.
4. Any external use (talk, post, liaison) — owner-approved only.

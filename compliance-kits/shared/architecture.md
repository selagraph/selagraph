# Compliance-kit architecture and capability ledger

A compliance kit is not a new document format and not a fork of the language.
It is a model package plus assertions and projection mappings that a regulated
manufacturer imports into an ordinary Selagraph document. The document is the
authoritative graph; the kit supplies the vocabulary and the checks.

## Anatomy of a kit

| Artifact | Role |
|---|---|
| `model.selm` | A canonical LML model (Extension 1): namespace and prefix, classes, attributes with cardinalities and enums, and a `profile` block that declares the projection targets. |
| `example.sel` | A working model fill-in using the import by path (`use <kit> from "model.selm"`), with document assertions. Checks clean on engines 0.0.19 and 0.0.21. |
| `obligations.sel` | The executable obligations as `primmel.*` profile instances (`primmel.requirement`, `primmel.limit`, `primmel.conformance-test`). Preserved and delegated; `selagraph check` reports `SG-Profile-004` by design. |
| `assertions.md` | The assertion catalogue: each model constraint or document assertion, its regulatory reference, the failure diagnostic and the proposed case. |
| `checklist.md` | Requirement → clause → model element/assertion → projection → case → status. |
| `projections.md`, `templates/` | Per-target projection templates. HTML/PDF/JSON-LD/JSON and the generic adapter targets run on engine 0.0.21; kit-specific iiRDS/H, AAS, DPP payload and standards-XML mappings remain template plans (fidelity unmeasured; no `dpp` target). |
| `cases.proposed.yaml` | Proposed R8 conformance cases (`diagnose`, `evaluate`, `project`) in the suite's case format. |

## The model / assertion / Primmel / projection split

The kit follows the asymmetry of the canonical LML interchange programme
(Extension 12; [selagraph/selagraph#38](https://github.com/selagraph/selagraph/issues/38)):

- **Selagraph owns** the model graph, the document and prose, localization,
  assertions, projections and the agent/runtime surfaces. A kit's `model.selm`,
  `example.sel` and `assertions.md` are Selagraph artifacts.
- **Primmel owns** executable smart-standards semantics: subjects, requirements
  and limits, OCL constraints, conformance tests, verdicts, evidence, processes
  and state machines, forms and passports. A kit does not declare a class in
  the `primmel` namespace and does not reimplement a Primmel semantic.
- **Delegation is explicit.** Filling a `primmel.*` class preserves it as typed
  graph data and reports `SG-Profile-004` ("preserved and delegated to the
  external evaluator"); with no evaluator adapter the outcome is degraded
  (`SG-Evaluator-001`) and no verdict is fabricated. A verdict appears only
  from an external or adapter evaluator result.
- **Assertions are Selagraph's own checks.** They state properties of the
  document graph (aggregate facts such as retention years, mandatory item
  codes, required instructions). Model constraints (`cardinality 1`, enums)
  are enforced by validation whether or not a document asserts them.

Propagation follows the engine: a false assertion is `SG-Eval-002`; a missing
required slot is `SG-Type-002`; a value outside an enum is `SG-Type-004`; an
unresolved projection target is `SG-Unresolved-006`.

## Merged-capability ledger (coordinated with the merged repositories)

Workspace facts as of 2027-01-01 (engine `selagraph 0.0.21`; 527 conformance
cases across 16 documents: the 15 specification documents plus the interchange
class; 25 samples and 12 interchange fixtures; standard model library with
`iso-standard`, `relaton`, `glossarist`, `pubid`, `units`/`unitsml`,
`edoxen`, `cham`, `selm`, `primmel`). Internal 0.0.21 checks on the kit
examples: [../../programs/readiness-evidence.md](../../programs/readiness-evidence.md).

| Capability | Status | Evidence | How the kits use it |
|---|---|---|---|
| Canonical LML model files (`.selm`) and model import by path (`use <module> from "<path>"`) | **runs today** | Extension 1; engine 0.0.21; sample `fill-in.sel` | Every `model.selm` and `example.sel`; the kits are self-contained, no registry required |
| Selagraph model extension (`profile`, `projection`, regions, model assertions) | **runs today** | Extension 1, Extension 3; engine model parser; `selagraph matrix` | Each `model.selm` declares `html`, `pdf`, `json`, `jsonld` projections; `selagraph matrix example.sel` reports them (12 / 16 / 8 rows) |
| Canonical LML 1.0 profiles, `selm` and `primmel` profile models | **merged** | Extension 12; `selagraph/selagraph-rs#166`, `#168`, `#169`; `selagraph/docs#64`–`#66`; `selagraph/testsuite#18`–`#20`; `selagraph/selagraph-models#6`–`#9` | `obligations.sel` fills `primmel` classes; canonical LML export/import is available (`selagraph export` / `selagraph import`) |
| Primmel profile embedding and delegation | **merged; preservation and delegation only** | Extension 12; `selagraph/selagraph-rs#166`–`#169`; `SG-Profile-004`, `SG-Evaluator-001`; `selagraph evaluator` verb | `obligations.sel`; no verdict is computed by Selagraph; no external evaluator configured here |
| Projections `json`, `jsonld`, `html`, `pdf`, `yaml`, `xml`, `csv`, `text`, `toml`, `lml`, `urn`, `rdf` and formula/domain targets | **merged; runs today** | Extension 3; R4 projection matrix; engine 0.0.21 target table | `example.sel` → HTML, PDF, JSON-LD, JSON; `selagraph project` / `render` |
| Extension 7 security and provenance: classification, protected/stored content, chain anchors, `protect`, `verify-chain`, pure-Rust crypto for WebAssembly | **merged** | Extension 7; `selagraph/selagraph-rs#113`, `#139` | [provenance.md](provenance.md): a `security.chain-anchor` for an issued instruction set / DPP snapshot |
| Interoperability targets: `niso-sts`, `jats`, `dita`, `s1000d`, `iirds`, `aas-json`, `linkml`, `shacl`, `owl`, `xliff` | **engine 0.0.21 targets; generic adapters run** | `selagraph/selagraph-rs#149` merged in 0.0.21; kit evidence: 48 projection runs, deterministic, no `loss:` lines | Generic adapter targets run on the kit examples; the kit-specific `templates/` remain mapping plans and content fidelity is not measured; there is no `dpp` payload target |
| Provenance manifests (NISO TRACE MPP / C2PA-style credentials) | **engine 0.0.21 `provenance create` / `verify`** | `selagraph/selagraph-rs#151` merged in 0.0.21; unsigned smoke on the battery kit example (`valid: true`, `signature_verified: null`) | Not yet integrated into the kit checklists; no signing key or registry credential is claimed |
| Kit models in the standard model registry | **proposed** | released suite registry at `1d69270` has no `machinery`/`dpp`/`cra` module | `use` by path today; registry publication is a cross-repo change |
| Kit conformance cases in `selagraph/testsuite` | **proposed** | 527-case suite unchanged; 29 proposed cases pass in a scratch mini-suite on 0.0.21; clause traceability gate still needs compliance clauses | `cases.proposed.yaml`; plan in [validation-plan.md](validation-plan.md) |

The roadmap issue links for remaining engine capability gaps:
[selagraph-rs#149](https://github.com/selagraph/selagraph-rs/issues/149)
(interoperability adapters; merged in 0.0.21, fidelity work remains),
[selagraph-rs#151](https://github.com/selagraph/selagraph-rs/issues/151)
(provenance manifests; merged in 0.0.21).

## Running the artifacts today

From a kit directory (engine 0.0.21; no registry is needed because the model is
imported by path and `primmel` is embedded):

```sh
selagraph check example.sel                 # exit 0: the model fill-in and assertions hold
selagraph matrix example.sel                # the model's projection declarations
selagraph project example.sel --target html
selagraph project example.sel --target pdf
selagraph project example.sel --target jsonld
selagraph project example.sel --target json
# engine 0.0.21 generic adapter targets (fidelity to the kit template unmeasured):
selagraph project example.sel --target niso-sts
selagraph project example.sel --target iirds
selagraph project example.sel --target aas-json
selagraph check obligations.sel             # reports SG-Profile-004 (preserved, delegated)
```

`selagraph check obligations.sel` exits non-zero because the delegation
diagnostics `SG-Profile-004` are reported; that is the specified behaviour for
a Primmel construct when no evaluator is configured, not a defect in the
document. `selagraph export example.sel` emits canonical LML 1.0.

Validation status (2027-01-01, engine 0.0.21): all three `example.sel` files
check clean (exit 0); all three `obligations.sel` files report `SG-Profile-004`
only (machinery 6, battery 6, CRA 7); the 29 proposed cases pass in a scratch
mini-suite (0 failed, 29 passed); the 527-case suite at testsuite `1d69270`
passes (0 failed, 527 passed; validator 527 cases, 25 samples, 12 interchange
fixtures, 0 problems); 48 kit projection runs across 8 targets exit 0 with
identical hash pairs and 0 `loss:` lines. Earlier 0.0.19 validation remains
historical.

## Known model and prose drift

The published Primmel profile model (`selagraph-models registry/primmel/1.0/model.selm`)
declares:

- `Requirement`: `id`, `statement`, `obligation`
- `Limit`: `id`, `expression`
- `ConformanceTest`: `id`, `requirement`, `method`
- `Verdict`: `id`, `test`, `result`
- `Evidence`: `id`, `verdict`, `artifact`
- `Passport`: `id`, `subject`

The kit examples use those names. Some prose examples in the specification
series use earlier, undeclared attribute names — for example
`limit { value: 15, unit: "%" }` (G6 step 2 and Extension 12) and
`verdict { subject: …, outcome: … }` (G6 step 4 and Extension 12) — where the
published model has `Limit.expression` and `Verdict.test`/`Verdict.result`.
That is a documentation drift to fix in `selagraph/docs`, not in this repo
(reported in the PR summary; no other repo is edited).

## Cross-repo changes needed (not made here)

| Repository | Change | Tracking |
|---|---|---|
| `selagraph/selagraph-models` | Publish `machinery`, `dpp` and `cra` model packages under `registry/<module>/1.0.0/model.selm` with `index.yaml` entries, checksums and descriptions; decide namespace URIs and versions | [selagraph-models#4](https://github.com/selagraph/selagraph-models/issues/4) |
| `selagraph/testsuite` | Add the proposed cases under `cases/compliance/` (new suite document `compliance`), mirror the kit models under `fixtures/compliance/<kit>/`, add `compliance` to `manifest.yaml`, run `tools/validate.py` | [testsuite#15](https://github.com/selagraph/testsuite/issues/15) |
| `selagraph/docs` | Specify the kit vocabulary and the clause the cases test (a new guide or extension clause, e.g. `compliance#machinery`, `compliance#battery-passport`, `compliance#cra`); fix the Primmel prose drift above | [docs#59](https://github.com/selagraph/docs/issues/59), [docs#60](https://github.com/selagraph/docs/issues/60) |
| `selagraph/selagraph-rs` | Engine 0.0.21 merged the interoperability adapter targets (iiRDS/H, AAS JSON, standards XML, LinkML/SHACL/OWL, XLIFF) and provenance create/verify; remaining: kit-specific mapping fidelity measurement and a `dpp` payload target | [selagraph-rs#149](https://github.com/selagraph/selagraph-rs/issues/149), [#151](https://github.com/selagraph/selagraph-rs/issues/151) |
| `selagraph/selagraph.github.io` | Link the kits from the use-case pages when the owner approves publication | Owner decision; no issue filed |

## Owner decisions

The kit artifacts make no external claim and take no external action. The
owner decides:

- whether the kit models are published in the registry and their versioning;
- whether the specification series and suite gain a `compliance` document;
- adapter fidelity measurement and acceptance (iiRDS/H, AAS, DPP payload,
  standards XML); engine 0.0.21 generic targets exist, fidelity unmeasured;
- legal review and any public claim of compliance;
- any external use (site, talk, briefing, partner engagement).

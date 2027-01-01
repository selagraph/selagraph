# Conformance and validation cases plan

The kits' conformance cases are **proposed**, not in the suite. The 527-case
suite in `selagraph/testsuite` at `1d69270` (16 documents: the 15
specification documents plus the interchange class; 25 samples, 12
interchange fixtures) is unchanged. This file records the case plan, the
case format, the gate rules and the cross-repo changes needed to land it.

## 1. Proposed suite document

| Item | Proposal |
|---|---|
| Suite document (directory under `cases/`) | `compliance` |
| Clause files | `cases/compliance/machinery.yaml`, `battery-passport.yaml`, `cra.yaml` |
| Clause names (R8 `clause` field) | `compliance#machinery`, `compliance#battery-passport`, `compliance#cra` |
| Manifest | add `compliance` to `documents` in `selagraph/testsuite` `manifest.yaml` |
| Model fixtures | copy `model.selm` to `fixtures/compliance/machinery/model.selm` (and `dpp`, `cra`) |
| Specification clause | a new guide/extension clause in `selagraph/docs` (proposal: Guide G7, *2027 compliance kits*) that the three clause names reference |
| Class | `diagnose` and `evaluate` cases are validator/evaluator; `project` cases are projector; `engine` runs all. The suite classes are cumulative. |

Case files use the R8 shape: a YAML document with a top-level `cases:` list;
each case has `id`, `clause`, `kind`, `input` (or `input_file`) and `expect`.
The `id` must start with `<document>/<file-stem>/` (the gate rule). Within the
kit repository the proposal files are named `cases.proposed.yaml`; on landing
in the suite they become the three files above.

## 2. Case plan

### Machinery — `compliance#machinery`

| Case | Kind | What it tests | Expect |
|---|---|---|---|
| `compliance/machinery/001` | diagnose | the complete `example.sel` document (imports the fixture model) | `codes: []` |
| `compliance/machinery/002` | diagnose | missing required slot `designation` | `codes: [SG-Type-002]` |
| `compliance/machinery/003` | diagnose | `code` outside the `ItemCode` enum | `codes: [SG-Type-004]` |
| `compliance/machinery/004` | diagnose | A-MACH-01: digital instructions without `online-url` | `codes: [SG-Eval-002]` |
| `compliance/machinery/005` | diagnose | A-MACH-02: `retention-years: 9` | `codes: [SG-Eval-002]` |
| `compliance/machinery/006` | diagnose | A-MACH-03: digital without `access-marking` | `codes: [SG-Eval-002]` |
| `compliance/machinery/007` | diagnose | A-MACH-04: `paper-on-request: false` | `codes: [SG-Eval-002]` |
| `compliance/machinery/008` | diagnose | A-MACH-05: non-professional user, `safety-paper: false` | `codes: [SG-Eval-002]` |
| `compliance/machinery/009` | diagnose | A-MACH-06: instruction list shorter than the 20-item checklist | `codes: [SG-Eval-002]` |
| `compliance/machinery/010` | evaluate | `model.describe("machinery.instruction-set").slots \|> count` | `value: 13` |
| `compliance/machinery/011` | project | `jsonld` output of a minimal valid instruction set | `text` (the exact JSON-LD bytes) |
| `compliance/machinery/012` | diagnose | a `primmel.requirement` construct with no evaluator adapter | `codes: [SG-Profile-004]` |

### Battery passport — `compliance#battery-passport`

| Case | Kind | What it tests | Expect |
|---|---|---|---|
| `compliance/battery-passport/001` | diagnose | the complete `example.sel` document | `codes: []` |
| `compliance/battery-passport/002` | diagnose | missing required slot `identifier` | `codes: [SG-Type-002]` |
| `compliance/battery-passport/003` | diagnose | `category: gadget` outside the enum | `codes: [SG-Type-004]` |
| `compliance/battery-passport/004` | diagnose | A-DPP-02: category `ev` fails the example's industrial scope assertion | `codes: [SG-Eval-002]` |
| `compliance/battery-passport/005` | diagnose | A-DPP-04: model data declared `legitimate-interest` | `codes: [SG-Eval-002]` |
| `compliance/battery-passport/006` | diagnose | A-DPP-10: individual status `waste` | `codes: [SG-Eval-002]` |
| `compliance/battery-passport/007` | evaluate | `model.describe("dpp.battery-passport").slots \|> count` | `value: 8` |
| `compliance/battery-passport/008` | diagnose | a `primmel.requirement` construct with no evaluator adapter | `codes: [SG-Profile-004]` |
| `compliance/battery-passport/009` | project | `jsonld` output of a minimal valid passport | `text` (the exact JSON-LD bytes) |

### CRA — `compliance#cra`

| Case | Kind | What it tests | Expect |
|---|---|---|---|
| `compliance/cra/001` | diagnose | the complete `example.sel` document | `codes: []` |
| `compliance/cra/002` | diagnose | missing required slot `single-point-of-contact` | `codes: [SG-Type-002]` |
| `compliance/cra/003` | diagnose | an instruction topic outside the enum | `codes: [SG-Type-004]` |
| `compliance/cra/004` | diagnose | A-CRA-06: `availability-years: 9` | `codes: [SG-Eval-002]` |
| `compliance/cra/005` | diagnose | A-CRA-07: instruction list missing `secure-decommissioning` | `codes: [SG-Eval-002]` |
| `compliance/cra/006` | evaluate | `model.describe("cra.user-information").slots \|> count` | `value: 21` |
| `compliance/cra/007` | project | `jsonld` output of a minimal valid user-information document | `text` (the exact JSON-LD bytes) |
| `compliance/cra/008` | diagnose | a `primmel.requirement` construct with no evaluator adapter | `codes: [SG-Profile-004]` |

The exact expected bytes for the `project` cases are generated from the
engine output when the case is assembled, not written by hand.

## 3. Gate rules the cases must satisfy (from `testsuite/tools/validate.py`)

- `id` matches `^[a-z0-9-]+/[a-z0-9-]+/[0-9]{3}$` and starts with
  `compliance/<file-stem>/`.
- `clause` matches `^[a-z0-9-]+#[a-z0-9-]+$` and starts with `compliance#`.
- Every case passes `schema/case.schema.json`.
- A `diagnose` case has `expect.codes`.
- A `project` case has `target` and `expect.text` or `expect.value`.
- Every quoted `fixtures/...` path in `input` exists under the suite root.
- The model library index checksums match; the suite manifest lists the
  document.

## 4. Cross-repo landing steps (not done here)

1. `selagraph/docs`: add the clause the cases cite (proposal: Guide G7
   *2027 compliance kits*, clauses `machinery`, `battery-passport`, `cra`) —
   see [selagraph/docs#60](https://github.com/selagraph/docs/issues/60).
2. `selagraph/testsuite`: add `compliance` to `manifest.yaml`; copy the three
   case files to `cases/compliance/`; copy the kit models to
   `fixtures/compliance/<kit>/model.selm`; add the compliance clauses/SHALL
   entries the traceability gate requires; run `tools/validate.py`; the suite
   count becomes 527 + N (25 samples and 12 interchange fixtures unchanged).
3. `selagraph/selagraph-models` (optional, independent): publish the models in
   the registry (the released suite registry at `1d69270` has the standard
   models, not the kit modules); the fixtures remain the suite's copy either
   way.
4. `selagraph/selagraph-rs` / runtimes: nothing needed for the `diagnose` and
   `evaluate` cases; the `project` cases expect engine 0.0.21's JSON-LD shape
   (the kit expected bytes in `cases.proposed.yaml` were generated on
   0.0.19; re-confirm on the landing engine). The iiRDS/AAS/DPP projection
   cases wait for kit-specific fidelity measurement and a `dpp` payload
   target.

## 5. Validation performed for this proposal

- On 2027-01-01, engine 0.0.21 (binary sha256 `0aa30b55…`): the 29 proposed
  cases pass in a scratch mini-suite (`selagraph test --conformance .`:
  **0 failed, 29 passed**); the released 527-case suite passes (0 failed, 527
  passed; `tools/validate.py`: 527 cases, 25 samples, 12 interchange fixtures,
  0 problems). The suite validator was not run on the mini-suite because the
  traceability gate requires compliance clauses in `traceability/clauses.yaml`
  and `shall.yaml` — a testsuite change (see §4).
- Model and example checks with engine 0.0.21: `selagraph check example.sel`
  exits 0 for all three kits; `selagraph check obligations.sel` exits 1 and
  reports `SG-Profile-004` only (machinery 6, battery 6, CRA 7 delegated
  constructs), as specified.
- The project cases' expected JSON-LD bytes were generated from the 0.0.19
  engine output (not hand-written); re-confirm them on the landing engine.
- Raw evidence and commands:
  [../../showcase/measurements/2027-01-01-engine-0.0.21-internal-readiness](../../showcase/measurements/2027-01-01-engine-0.0.21-internal-readiness/README.md)
  and [../../programs/readiness-evidence.md](../../programs/readiness-evidence.md).

## 6. What is not covered yet

- Kit-specific iiRDS/H, AAS and DPP payload projection fidelity: engine 0.0.21
  has generic `iirds` and `aas-json` targets (they run deterministically on
  the kit examples) but no `dpp` target, and content fidelity to the kit
  templates is not measured.
- Primmel verdict/evidence semantics: no evaluator adapter; the delegation
  boundary is tested by the `SG-Profile-004` cases only.
- Canonical LML interchange cases for the kit models (canonical export /
  fixed point): could be added like the `interchange` cases once the kit
  models are registry-published.
- Legal/compliance conformance of the requirement summaries: a review
  question for the owner, not a test case.

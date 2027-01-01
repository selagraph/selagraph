# Internal readiness evidence — compliance kits and engine 0.0.21

**Status: internal repository evidence, prepared 2027-01-01 for owner review.**
This is not a benchmark, not a partner result and not a published case study.
No partner has been identified, contacted or onboarded; no external action has
been taken. Publication or partner use of any part of this evidence requires
the owner's prior approval recorded under
[decisions/](decisions/README.md); see
[owner-approval-checklist.md](owner-approval-checklist.md) and
[status-tracker.md](status-tracker.md).

Raw artefact:
[showcase/measurements/2027-01-01-engine-0.0.21-internal-readiness](../showcase/measurements/2027-01-01-engine-0.0.21-internal-readiness/README.md)
(following [measurement-protocol.md](../showcase/measurement-protocol.md)).
This file summarises it for the GTM programme.

## 1. Environment

| Field | Value |
|---|---|
| Date (UTC) | 2027-01-01 |
| Repository checkout | `selagraph/selagraph` `49c87613973b3f559e178612311d6ad03c6a1950` |
| Engine | `selagraph 0.0.21`, binary sha256 `0aa30b5550a1d512a3d2904a3fd5f70f9c634ccd4006f025c086186580a9b508`; release tag `selagraph-v0.0.21` (`65a222d`) |
| Suite | `selagraph/testsuite` `1d69270dc4437fdc180a4d8fcee6c7911d780741` (the commit the release pins; 527 cases) |
| Platform | macOS 14.1.1 (Darwin 23.1.0, arm64), Apple M1 Max, 64 GiB RAM |
| Protocol | [showcase/measurement-protocol.md](../showcase/measurement-protocol.md) |

## 2. Checks on the three compliance kits

Every kit was checked on engine 0.0.21 with its model imported by path
(`use <kit> from "model.selm"`); no registry is needed.

| Kit | `example.sel` check | `obligations.sel` check | Matrix rows (declared targets) |
|---|---|---|---|
| [machinery-2023-1230](../compliance-kits/machinery-2023-1230/README.md) | exit 0, no diagnostics | exit 1, 6 x `SG-Profile-004` only (preserved and delegated) | 12 (html, pdf, json, jsonld) |
| [battery-passport-2023-1542](../compliance-kits/battery-passport-2023-1542/README.md) | exit 0, no diagnostics | exit 1, 6 x `SG-Profile-004` only (preserved and delegated) | 16 (html, pdf, json, jsonld) |
| [cra-2024-2847](../compliance-kits/cra-2024-2847/README.md) | exit 0, no diagnostics | exit 1, 7 x `SG-Profile-004` only (preserved and delegated) | 8 (html, pdf, json, jsonld) |

The `SG-Profile-004` diagnostics are the specified behaviour for a Primmel
construct with no external evaluator configured: the construct is preserved
and delegated, and no verdict is fabricated. `selagraph evaluator check` on
`obligations.sel` reports the same diagnostics without a configured evaluator
(`SELAGRAPH_PRIMMEL_EVALUATOR` / `SELAGRAPH_EVALUATOR`).

## 3. Projection smoke on the three kit examples

Eight targets per kit, two runs each: 48 runs, 0 failures, 24/24 hash pairs
identical, 0 stderr bytes, 0 `loss:` lines. Full rows and hashes are in
[runs.csv](../showcase/measurements/2027-01-01-engine-0.0.21-internal-readiness/runs.csv)
and
[results.json](../showcase/measurements/2027-01-01-engine-0.0.21-internal-readiness/results.json).

| Kit | Target | Bytes | SHA-256 (first 16 hex) | Deterministic |
|---|---|---:|---|---|
| machinery | html | 12017 | `a3a87fbb89d51c0c` | yes |
| machinery | pdf | 9111 | `971fa1ef8a92b8fa` | yes |
| machinery | json | 6960 | `c9ba9253f4e5d61e` | yes |
| machinery | jsonld | 7079 | `a601031e9475aaf2` | yes |
| machinery | niso-sts | 2143 | `ae21bc35b15a86f7` | yes |
| machinery | jats | 2252 | `5cecff33a5807536` | yes |
| machinery | iirds | 635 | `9d8d2d131398a262` | yes |
| machinery | aas-json | 10455 | `1f9c3dea2a3e868e` | yes |
| battery | html | 6324 | `55fd2a2a28e8b831` | yes |
| battery | pdf | 6301 | `675b016f60d55f38` | yes |
| battery | json | 3568 | `00176424500c24cf` | yes |
| battery | jsonld | 3646 | `bd247de6a230f6ae` | yes |
| battery | niso-sts | 1258 | `a19b9f42502ea326` | yes |
| battery | jats | 1367 | `bad3ed1710a6c848` | yes |
| battery | iirds | 635 | `9d8d2d131398a262` | yes |
| battery | aas-json | 6474 | `b90c4b50493b72f8` | yes |
| cra | html | 8238 | `37831c762b0449aa` | yes |
| cra | pdf | 8640 | `5144657e654f41e8` | yes |
| cra | json | 4956 | `2fa3275168685df7` | yes |
| cra | jsonld | 5046 | `88fd0110be684a83` | yes |
| cra | niso-sts | 1894 | `dd731709b977cc0a` | yes |
| cra | jats | 2003 | `e29e640e1700c5a2` | yes |
| cra | iirds | 635 | `9d8d2d131398a262` | yes |
| cra | aas-json | 9747 | `7b84c6b459817c1e` | yes |

**Boundary on the adapter targets.** Engine 0.0.21 provides the
interoperability targets (`niso-sts`, `jats`, `dita`, `s1000d`, `iirds`,
`aas-json`, `linkml`, `shacl`, `owl`, `xliff`) and they run deterministically
on the kit examples. The kit-specific mapping templates in
`compliance-kits/*/templates/` remain mapping plans: their content fidelity
was not measured, there is no `dpp` payload target, and the `iirds` output
here is a 635-byte generic package shell that is byte-identical across the
three kits. Do not present these outputs as compliant iiRDS/AAS/DPP payloads.

## 4. Conformance suite and proposed compliance cases

| Check | Result |
|---|---|
| `python3 tools/validate.py` on suite commit `1d69270` | 527 cases, 25 samples, 12 interchange fixtures, 0 problems |
| `selagraph test --conformance . --class reader` | 0 failed, 25 passed |
| `selagraph test --conformance . --class evaluator` | 0 failed, 49 passed |
| `selagraph test --conformance . --class validator` | 0 failed, 114 passed |
| `selagraph test --conformance . --class projector` | 0 failed, 151 passed |
| `selagraph test --conformance . --class engine` | 0 failed, 527 passed |
| 29 proposed compliance cases in a scratch mini-suite (engine 0.0.21) | 0 failed, 29 passed |
| Suite validator on the scratch mini-suite | not run: the clause/SHALL traceability gate needs `compliance` clauses in `traceability/clauses.yaml` and `shall.yaml`, which is a `selagraph/testsuite` change |

The three `cases.proposed.yaml` files are unchanged from the kit proposal; the
scratch mini-suite copied them under `cases/compliance/` and the kit models
under `fixtures/compliance/{machinery,dpp,cra}/model.selm` (see
[proposed-cases.txt](../showcase/measurements/2027-01-01-engine-0.0.21-internal-readiness/proposed-cases.txt)).
They are not in the 527-case suite.

## 5. Seeded-error smoke

On a scratch copy of the machinery `example.sel`, four single-error seeds
produced the expected diagnostics on engine 0.0.21:

| Seed | Mutation | Expected | Observed |
|---|---|---|---|
| missing required slot | deleted the `designation` line | `SG-Type-002` | `SG-Type-002` (1) |
| enum value | `code: manufacturer-details` changed to `code: not-a-code` | `SG-Type-004` | `SG-Type-004` (1) |
| false assertion | `retention-years: 10` changed to `9` | `SG-Eval-002` | `SG-Eval-002` (1) |
| unresolved reference | appended `assert #no-such-anchor != nil` | `SG-Ref-001` | `SG-Ref-001` (1) |

Details: [seeded-errors.csv](../showcase/measurements/2027-01-01-engine-0.0.21-internal-readiness/seeded-errors.csv).
This is a diagnostic-code smoke, not a seeded-error rate measurement (no
false-positive rate or latency is claimed).

## 6. Other 0.0.21 capability smoke relevant to partners

- **Provenance:** `selagraph provenance create` / `verify` on the battery kit
  `example.sel` (`--target jsonld`) exits 0 and verifies `valid: true`,
  `signature_verified: null` (unsigned; no signing key supplied). See
  [provenance.txt](../showcase/measurements/2027-01-01-engine-0.0.21-internal-readiness/provenance.txt).
  A signature or a DPP-registry credential is not claimed.
- **Evaluator delegation:** `selagraph evaluator check obligations.sel`
  reports `SG-Profile-004` without a configured external evaluator; no Primmel
  verdict is produced.

## 7. Sample kit documents available for an approved pilot

These are the sample documents a P1/P2/P3 partner engagement can be built
around once the owner approves the contact and scope note. They are described
in [partner-kit/sample-kit-documents.md](partner-kit/sample-kit-documents.md).

| Kit | Model / example | Assertions / checklist | Obligations / projections | Proposed cases |
|---|---|---|---|---|
| Machinery (EU 2023/1230) | [model.selm](../compliance-kits/machinery-2023-1230/model.selm), [example.sel](../compliance-kits/machinery-2023-1230/example.sel) | [assertions.md](../compliance-kits/machinery-2023-1230/assertions.md), [checklist.md](../compliance-kits/machinery-2023-1230/checklist.md) | [obligations.sel](../compliance-kits/machinery-2023-1230/obligations.sel), [projections.md](../compliance-kits/machinery-2023-1230/projections.md) | [cases.proposed.yaml](../compliance-kits/machinery-2023-1230/cases.proposed.yaml) |
| Battery / DPP (EU 2023/1542) | [model.selm](../compliance-kits/battery-passport-2023-1542/model.selm), [example.sel](../compliance-kits/battery-passport-2023-1542/example.sel) | [assertions.md](../compliance-kits/battery-passport-2023-1542/assertions.md), [checklist.md](../compliance-kits/battery-passport-2023-1542/checklist.md) | [obligations.sel](../compliance-kits/battery-passport-2023-1542/obligations.sel), [projections.md](../compliance-kits/battery-passport-2023-1542/projections.md) | [cases.proposed.yaml](../compliance-kits/battery-passport-2023-1542/cases.proposed.yaml) |
| CRA (EU 2024/2847) | [model.selm](../compliance-kits/cra-2024-2847/model.selm), [example.sel](../compliance-kits/cra-2024-2847/example.sel) | [assertions.md](../compliance-kits/cra-2024-2847/assertions.md), [checklist.md](../compliance-kits/cra-2024-2847/checklist.md) | [obligations.sel](../compliance-kits/cra-2024-2847/obligations.sel), [projections.md](../compliance-kits/cra-2024-2847/projections.md) | [cases.proposed.yaml](../compliance-kits/cra-2024-2847/cases.proposed.yaml) |

## 8. Internal readiness gaps (not partner results)

| Gap | Status | Where it is tracked |
|---|---|---|
| Kit models in the standard model registry | Not published; examples import by path; the released suite registry at `1d69270` has no `machinery`, `dpp` or `cra` module | Kit READMEs; owner decision |
| Compliance cases in the conformance suite | Proposed (29 pass in a scratch mini-suite); not in `selagraph/testsuite`; clause traceability entries needed | [compliance-kits/shared/validation-plan.md](../compliance-kits/shared/validation-plan.md) |
| `rice.sel` on engine 0.0.21 | `selagraph check samples/rice.sel` with the released suite registry reports `SG-Model-001` for the `math` model; no 0.0.21 rice measurement recorded | [showcase/rice-case-study.md](../showcase/rice-case-study.md); registry gap |
| Kit-specific adapter fidelity (iiRDS/H, AAS, DPP payload, standards XML) | Generic adapter targets run deterministically; template fidelity not measured; no `dpp` target | [compliance-kits/shared/architecture.md](../compliance-kits/shared/architecture.md) |
| Legal review of kit regulatory mappings | Not performed | Owner decision (kit READMEs) |
| Partner corpus, baseline, consent/NDA, scope note | None; no partner identified or contacted | [partner-kit/](partner-kit/README.md), [status-tracker.md](status-tracker.md) |

## 9. Owner-gated boundaries

Everything below requires the owner's prior approval recorded in a decision
record in [decisions/](decisions/README.md); no approval exists today:

- approving a target list and any candidate partner;
- contacting a prospective partner or sharing any kit/onboarding document;
- signing a scope note or collecting a baseline / partner corpus;
- publishing any case study, results report, proof page or benchmark claim;
- any standards-body liaison, conference submission, analyst briefing or
  community post;
- publication of the kit models in the model registry, or any legal review /
  public compliance claim.

No external email, post, comment, issue, PR, briefing, liaison or contact was
made in preparing this evidence. No partner commitment or result is claimed.

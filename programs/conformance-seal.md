# Conformance seal (proposal)

**Status: proposal requiring owner approval.** No seal, badge, registry entry
or external claim has been created. The name, terms, trademark position and
whether to issue a seal at all are the owner's decisions. This document
designs the evidence model behind a seal from the merged conformance
infrastructure (R8, the conformance suite, the per-runtime matrix issue).

Part of [selagraph/selagraph#36](https://github.com/selagraph/selagraph/issues/36).

## 1. What the seal would attest

A **conformance seal** (working name: "Selagraph-compatible"; final name an
owner decision) would attest that an implementation passes a declared
**conformance class** of the conformance suite at a pinned specification
edition and engine/suite version. It is evidence of test conformance, not a
quality audit, not a certification of compliance with any other standard, and
not a warranty.

Existing infrastructure it builds on:

- **R8 conformance classes** (cumulative): `reader`, `evaluator`,
  `validator`, `projector`, `engine`.
- **The suite** (`selagraph/testsuite`): 527 cases at suite commit `1d69270`
  (16 documents, 25 samples, 12 interchange fixtures); cumulative class counts
  on engine 0.0.21: reader 25, evaluator 49, validator 114, projector 151,
  engine 527 (the earlier 0.0.19 edition was 508 cases: reader 18, evaluator
  38, validator 101, projector 137, engine 508).
- **The runner**: `selagraph test --conformance <dir> --class <class>`; the
  gate `testsuite/tools/validate.py` runs before the runner.
- **The class mapping** is defined by R8; the `canonical` kind belongs to the
  `engine` class alone.

## 2. Proposed seal levels

| Seal level | Requires | Evidence |
|---|---|---|
| **Reader** | passes every read and diagnose case of Core I and R7 | suite run report for the class |
| **Evaluator** | Reader + evaluate cases of Core I and Core II | suite run report |
| **Validator** | Evaluator + validation cases of Core II and Extension 5 | suite run report |
| **Projector** | Validator + project cases of Extension 3 | suite run report |
| **Engine** | all four classes together; every case of the suite (including canonical LML and profile interchange cases) | full suite report |

A runtime binding (`selagraph-py`, `selagraph-ruby`, `selagraph-ts`) claims a
level for its pinned engine tag and records the binding version and commit.
An independent implementation claims the same levels by running the same
suite, unmodified.

## 3. Evidence requirements

A seal claim is published only with all of:

1. **Specification edition and suite version**: the edition (e.g. edition 5)
   and the suite version/commit the claim ran against.
2. **Implementation identity**: engine tag/commit (or independent
   implementation name and version), binding version, platform and compiler
   toolchain.
3. **Runner output**: the command line, the pass/fail counts per class and
   per document, and the list of any failing case identifiers.
4. **Gate result**: `tools/validate.py` exited 0 on that suite checkout.
5. **Reproducibility**: a second run on the same environment produces the
   same result; cross-runtime output is byte-identical where the class
   requires it.
6. **Date and contact**: publication date and a maintainer/owner contact.

A provisional "self-declared" stage can publish a run report without the
owner's review; a **verified seal** requires the owner's (or a delegated
maintainer's) review of the evidence. Whether a third-party audit is ever
offered is an owner decision.

## 4. Proposed badge artefact

A small JSON record plus a badge image, stored in the implementing repo and
(optionally) listed in a registry:

```json
{
  "seal": "selagraph-compatible",
  "level": "engine",
  "implementation": "selagraph-rs",
  "engine_version": "0.0.21",
  "commit": "<sha>",
  "spec_edition": 5,
  "suite": { "version": "<suite version>", "cases": 527, "interchange_cases": 23 },
  "classes": { "reader": 25, "evaluator": 49, "validator": 114, "projector": 151, "engine": 527 },
  "result": { "passed": 527, "failed": 0 },
  "platform": "<os/arch>",
  "date": "YYYY-MM-DD",
  "verified_by": "self | maintainer | owner"
}
```

The badge text and the record fields are proposals; the JSON must be
generated from the run, never hand-written.

## 5. Process

1. **Run** the gate and suite at the pinned versions; save the report.
2. **Publish** the report in the implementation's repository (or the
   registry).
3. **Request verification** from a maintainer/owner: review the evidence,
   link the report, confirm the class.
4. **Record** the seal entry with the implementation, versions, date and
   class.
5. **Maintain**: re-run and refresh the report on every release and on every
   suite/edition change; an outdated claim is marked with the suite version it
   was valid for.
6. **Revoke**: a claim whose evidence is invalid, or that fails a re-run for
   its class, is removed or downgraded and the record notes the reason.

## 6. What exists today vs what does not

| Item | Status |
|---|---|
| Conformance suite and R8 classes | **Exists** (`selagraph/testsuite`, R8) |
| Per-case runner by class | **Exists** (`selagraph test --conformance <dir> --class <class>`) |
| Engine acceptance of the suite | **Run in the engine CI**; suite counts are published in the docs/testsuite |
| Published per-runtime matrix and clause/SHALL coverage gate | **Not yet** — [selagraph/testsuite#15](https://github.com/selagraph/testsuite/issues/15) |
| Seal name, badge artwork, JSON record schema | **Not created** — proposal here |
| Seal registry / listing page | **Not created** — owner decision |
| Legal terms, trademark, usage policy | **Not decided** — owner decision |
| External implementer tested | **None** — no external conformance report exists |

## 7. Owner decisions

1. Whether to create a conformance seal at all, and its name.
2. The levels (the R8 classes) and whether provisional self-declaration is
   allowed.
3. Badge artwork, JSON record schema and where the registry/list lives.
4. Legal terms, trademark checks and usage policy.
5. Whether verification is owner/maintainer-reviewed or (later) third-party
   audited.
6. Any external announcement — approval required; no filing.

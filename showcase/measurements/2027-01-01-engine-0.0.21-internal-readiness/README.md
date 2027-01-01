# Internal readiness smoke — engine 0.0.21 — compliance kits

**Status: internal repository evidence, prepared 2027-01-01; not a benchmark,
not a partner result, not a published case study.** No external action has
been taken. Publication or use in a partner engagement requires the owner's
prior approval recorded under
[`programs/decisions/`](../../../programs/decisions/README.md); the summary
for the owner is
[`programs/readiness-evidence.md`](../../../programs/readiness-evidence.md).

This artefact records what runs today on engine `0.0.21` for the three
compliance-kit example documents and the released 527-case conformance suite.
It follows [showcase/measurement-protocol.md](../../measurement-protocol.md)
without making a benchmark claim: no timings are quoted and no baseline
comparison was run.

## Environment

| Field | Value |
|---|---|
| Date (UTC) | 2027-01-01 |
| Repository checkout | `selagraph/selagraph` `49c87613973b3f559e178612311d6ad03c6a1950` |
| Engine | `selagraph 0.0.21`; binary sha256 `0aa30b5550a1d512a3d2904a3fd5f70f9c634ccd4006f025c086186580a9b508`; release tag `selagraph-v0.0.21` (`65a222d`) |
| Suite | `selagraph/testsuite` at `1d69270dc4437fdc180a4d8fcee6c7911d780741` (the commit `selagraph-v0.0.21` pins; 527 cases) |
| Platform | macOS 14.1.1 (Darwin 23.1.0, arm64), Apple M1 Max, 64 GiB RAM |

## Results at a glance

| Check | Result |
|---|---|
| `selagraph check` on the three `example.sel` | exit 0, no diagnostics |
| `selagraph check` on the three `obligations.sel` | exit 1, only `SG-Profile-004` (machinery 6, battery 6, CRA 7) — preserved and delegated by design |
| `selagraph matrix` on the three `example.sel` | 12 / 16 / 8 projection rows |
| `selagraph project` on the three `example.sel`, 8 targets each, twice | 48 runs, 0 failures, 24/24 identical hash pairs, 0 `loss:` lines |
| Conformance suite validator (`tools/validate.py`) | 527 cases, 25 samples, 12 interchange fixtures, 0 problems |
| Conformance runner, class `engine` | 0 failed, 527 passed (classes: reader 25, evaluator 49, validator 114, projector 151) |
| Proposed compliance cases (29) in a scratch mini-suite | 0 failed, 29 passed |
| Seeded-error smoke (4 seeds on the machinery example) | 4/4 expected diagnostic codes observed |
| Provenance create/verify on the battery example (unsigned) | exit 0; `valid: true`, `signature_verified: null` |

## Files

| File | Contents |
|---|---|
| [environment.json](environment.json) | Engine binary/version/hash, platform, suite commit. |
| [inputs.sha256](inputs.sha256) | SHA-256 of every kit input document (`model.selm`, `example.sel`, `obligations.sel`, `cases.proposed.yaml`). |
| [commands.txt](commands.txt) | Exact commands run and their results. |
| [runs.csv](runs.csv) | One row per projection run (48 rows): kit, target, run, exit, bytes, sha256, stderr bytes, loss count. |
| [checks.csv](checks.csv) | Check, diagnostic count and matrix row count per kit document. |
| [seeded-errors.csv](seeded-errors.csv) | The four seeded mutations and the observed diagnostic codes. |
| [conformance.txt](conformance.txt) | Validator output and per-class suite results. |
| [proposed-cases.txt](proposed-cases.txt) | The scratch mini-suite run of the 29 proposed compliance cases. |
| [loss-report.txt](loss-report.txt) | Statement that no `loss:` line was emitted (and what that does not claim). |
| [provenance.txt](provenance.txt) | Unsigned provenance create/verify smoke. |
| [results.json](results.json) | Machine-readable summary, including the hash of every target output. |

## Limitations

- This is a **readiness smoke**, not a benchmark: no timings, no baseline, no
  partner corpus, no claim of comparative performance.
- The kit models are imported by path (`use <kit> from "model.selm"`); they
  are not in the released suite registry at commit `1d69270`.
- The 29 proposed compliance cases passed in a scratch mini-suite only; they
  are not in `selagraph/testsuite`, and the suite validator was not run on the
  mini-suite because the clause/SHALL traceability gate needs the compliance
  clauses added to the suite.
- The released suite registry at `1d69270` has no `math` model, so
  `selagraph check samples/rice.sel` against it reports `SG-Model-001` for
  `math`; no `rice.sel` run on 0.0.21 is claimed here.
- Generic adapter targets (`niso-sts`, `jats`, `iirds`, `aas-json`) run
  deterministically on the kit examples, but the kit-specific mapping
  templates remain plans; output fidelity is not measured. The `iirds` target
  produced a 635-byte generic package shell, byte-identical across the three
  kits.
- No partner, baseline, consent, NDA, legal review or owner approval exists.

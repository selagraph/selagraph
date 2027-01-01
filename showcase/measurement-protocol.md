# Measurement protocol

This protocol makes a Selagraph measurement reproducible from the repository.
It is used by the `rice.sel` case study
([rice-case-study.md](rice-case-study.md)) and by the design-partner
programme ([../programs/design-partners.md](../programs/design-partners.md)).
A number without its run artefact is not reportable.

The internal readiness smoke run on engine 0.0.21 (3 kits, 8 targets, 527-case
suite, 29 proposed cases, 4 seeded errors) is recorded in
[measurements/2027-01-01-engine-0.0.21-internal-readiness](measurements/2027-01-01-engine-0.0.21-internal-readiness/README.md)
and summarised in [../programs/readiness-evidence.md](../programs/readiness-evidence.md).
It is **not** a benchmark, partner result or published case study (§9).

## 1. Record the environment

- Engine version and commit (`selagraph --version`; git `rev-parse HEAD` of
  the engine and of `testsuite/`).
- Runtime binding and version, if one is used.
- OS and version, CPU model, RAM, filesystem type (and whether the repo is on
  a network or local volume).
- Shell locale and `TZ`; `SELAGRAPH_REGISTRY` path.
- Warm or cold OS caches; report both if they differ materially.

## 2. Fix the inputs

- Record the sha256 of every input file (`sha256sum` / `shasum -a 256`).
- For `rice.sel`, the canonical input is `selagraph/docs` `samples/rice.sel`
  at a recorded commit, with the `selagraph-models` registry at a recorded
  commit.
- Do not edit the corpus between runs.

## 3. Commands to time

From the recorded working directory, per target (engine 0.0.21; check the
target list with `selagraph help project` for the exact targets of the
recorded engine version):

```sh
selagraph check <input>
selagraph evaluate <input>
selagraph project <input> --target jsonld
selagraph project <input> --target html
selagraph project <input> --target pdf
selagraph project <input> --target json
selagraph project <input> --target niso-sts   # adapter target; record fidelity status
selagraph project <input> --target jats       # adapter target; record fidelity status
selagraph project <input> --target iirds      # adapter target; record fidelity status
selagraph project <input> --target aas-json   # adapter target; record fidelity status
selagraph test --conformance testsuite/
```

For the kit examples the input is imported by path (`use <kit> from
"model.selm"`), so no registry is needed; the three kits are machinery,
battery passport and CRA. A target that is an interoperability adapter is
recorded as such: running without error is not a fidelity or compliance claim
unless the loss/equivalence criteria and the kit mapping are checked. Use
`render --target pdf` for the PDF source-map flow (the PDF target has no
stream). Record any extra flags and target names exactly.

## 4. Runs and timing

1. Run once as warm-up; discard it.
2. Run the command five times; record each run.
3. Time wall clock with the smallest available resolution (`/usr/bin/time -lp`
   on macOS, `/usr/bin/time -v` on Linux); record peak RSS where available.
4. Record the output byte size and sha256 for every run.
5. Compute the median, minimum and maximum; publish all three, not only the
   median. If a run is an outlier, report it and say why.
6. Compare stdout bytes across the five runs: any difference immediately fails
   the determinism check.

## 5. Determinism and equivalence

- Two runs with the same input, target, engine and options must produce
  identical bytes; record the hash equality.
- For targets that report losses, capture standard error and record every
  `loss: <path>: <reason>` line (the Extension 3 loss report). Classify each
  loss as expected (stated in the spec) or unexplained; an unexplained loss
  is a finding.
- For a cross-target equivalence check, state what "equivalent" means
  (e.g. same node ids, same text content in document order) and record the
  tool that compared the two outputs.

## 6. Seeded-error measurement

1. Start from a clean corpus; insert one error per run from a fixed seeded
   error list (missing required slot, out-of-enum value, false assertion,
   unresolved reference, etc.), each with an expected diagnostic code.
2. Run `selagraph check`.
3. Record: seeded errors, caught (expected code present), missed, and
   unexpected diagnostics (false positives), plus the first-diagnostic
   latency in seconds.
4. Keep the seeded inputs and outputs in the artefact directory.

Codes verified on engine 0.0.21 in the internal readiness smoke (machinery
kit example; see [../programs/readiness-evidence.md](../programs/readiness-evidence.md) §5):

| Seed | Expected and observed code |
|---|---|
| Missing required slot (deleted `designation`) | `SG-Type-002` |
| Enum value outside the permitted list | `SG-Type-004` |
| False document assertion (`retention-years: 9`) | `SG-Eval-002` |
| Unresolved reference in an assertion | `SG-Ref-001` |

The code-check is a smoke; a seeded-error **rate** still requires the full
seeded set, false-positive count and first-diagnostic latency.

## 7. Retrieval measurement (P3 partners)

For a knowledge/agent partner, the comparison is two arms on the same fixed
question set and the same model: (a) plain Markdown/PDF chunks, (b) the typed
Selagraph graph context. Record per question: ground truth, answer correctness
(yes/no, with the grading rule), citation correctness, answer latency, context
tokens. Publish the question set, grading rule and per-question results (or an
anonymized equivalent). Do not pool results across models or partners.

## 8. Artefact layout

```text
showcase/measurements/<date>-<engine>-<corpus>/
  README.md                 what was run, environment, limits, not-a-claim statement
  environment.json          engine, binary sha256, commit, OS, CPU, RAM, suite commit
  inputs.sha256             sha256 of every input file
  commands.txt              commands exactly as run
  runs.csv                  one row per run (target, run, exit, seconds, bytes, sha256, ...)
  checks.csv                check / matrix results (when applicable)
  seeded-errors.csv         when applicable
  loss-report.txt           every `loss:` line, or the statement that none was emitted
  provenance.txt            when a provenance smoke is run
  outputs/                  output files or their hashes (runs.csv / results.json)
  results.json              the summary that a page quotes; kind = internal-readiness-smoke
                            or partner-result; names the runs.csv rows it summarises
```

Every quoted number appears in `results.json` and names the `runs.csv` rows
it summarises. An artefact that is not a partner result or benchmark sets
`"kind": "internal-readiness-smoke"`, `"not_a_benchmark": true`,
`"not_a_partner_result": true`, `"not_published": true`.

## 9. Internal readiness smoke vs reported result

- An **internal readiness smoke** (for example
  [measurements/2027-01-01-engine-0.0.21-internal-readiness](measurements/2027-01-01-engine-0.0.21-internal-readiness/README.md))
  shows that checks, projections, the conformance suite or seeded diagnostics
  run on the repository's own sample documents. It is not a benchmark, not a
  partner result, not a published case study, and must not be quoted as
  "measured performance".
- A **partner result** requires a signed scope note, baseline, corpus and
  consent, the protocol runs (§4–§7), a complete artefact and the owner's
  approval of the exact public text recorded under
  [../programs/decisions/](../programs/decisions/README.md).
- A **benchmark** additionally requires the owner-selected baseline workflow
  and reference hardware (§10), same-scope comparison and the published
  report.

## 10. Reporting rules

- State engine version, commit, hardware and method with every number.
- Report the comparison baseline with the same care as Selagraph results
  (same hardware, same scope, same units, or explicitly labelled
  partner-reported).
- No cherry-picking; report ranges and outliers; no invented numbers.
- A result is valid only if a reader can re-run the documented commands on the
  recorded inputs and compare the hash.
- Device/OS builds differ; the report records the environment so the reader
  knows the scope.
- Publication, partner names, quotes and logos require partner written consent
  and the owner's approval of the exact text.

## 11. Owner decisions

Which baseline to compare, what hardware is the reference, and whether/when a
result is published are the owner's decisions (publication requires owner
approval recorded under
[../programs/decisions/](../programs/decisions/README.md)). No case study,
partner result or benchmark is published merely because an internal smoke
artefact exists.

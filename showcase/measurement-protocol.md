# Measurement protocol

This protocol makes a Selagraph measurement reproducible from the repository.
It is used by the `rice.sel` case study
([rice-case-study.md](rice-case-study.md)) and by the design-partner
programme ([../programs/design-partners.md](../programs/design-partners.md)).
A number without its run artefact is not reportable.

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

From the recorded working directory, per target:

```sh
selagraph check <input>
selagraph evaluate <input>
selagraph project <input> --target jsonld
selagraph project <input> --target html
selagraph project <input> --target pdf
selagraph project <input> --target json
selagraph test --conformance testsuite/
```

Use `render --target pdf` for the PDF (the PDF target has no stream). Record
any extra flags and target names exactly.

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

## 7. Retrieval measurement (P3 partners)

For a knowledge/agent partner, the comparison is two arms on the same fixed
question set and the same model: (a) plain Markdown/PDF chunks, (b) the typed
Selagraph graph context. Record per question: ground truth, answer correctness
(yes/no, with the grading rule), citation correctness, answer latency, context
tokens. Publish the question set, grading rule and per-question results (or an
anonymized equivalent). Do not pool results across models or partners.

## 8. Artefact layout

```text
measurements/<date>-<engine>-<corpus>/
  environment.json          engine, commit, OS, CPU, RAM, registry commit
  inputs.sha256
  commands.txt
  runs.csv                  one row per run
  loss-report.txt
  seeded-errors.csv         when applicable
  outputs/                  output files or their hashes
  results.json              the summary that a page quotes
```

`results.json` names the `runs.csv` rows it summarises; every quoted number
appears there.

## 9. Reporting rules

- State engine version, commit, hardware and method with every number.
- Report the comparison baseline with the same care as Selagraph results
  (same hardware, same scope, same units, or explicitly labelled
  partner-reported).
- No cherry-picking; report ranges and outliers; no invented numbers.
- A result is valid only if a reader can re-run the documented commands on the
  recorded inputs and compare the hash.
- Device/OS builds differ; the report records the environment so the reader
  knows the scope.

## 10. Owner decisions

Which baseline to compare, what hardware is the reference, and whether/when a
result is published are the owner's decisions (publication requires owner
approval).

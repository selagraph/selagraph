# Design-partner onboarding kit

**Status: proposal template.** Nothing here has been sent to a partner. Any
contact or shared document requires owner approval and a scope note signed by
the partner and the owner. Companion to [design-partners.md](design-partners.md).

## What the partner gets (proposal)

- A pilot scope: one real document or corpus, one baseline, one measured
  comparison, a twelve-week window, no fee.
- The tooling: engine 0.0.19 (CLI and runtimes), the specification series,
  the sample corpus, the compliance kits, the conformance suite.
- An honest report: a draft case study or anonymized results report the
  partner reviews before any publication; the underlying measurement log and
  scripts are part of the reproducible artefact.
- Findings filed in the owning Selagraph repositories.

## What we ask from the partner

- One named contact, and access to the chosen corpus under a stated licence.
- Baseline information: current workflow, recent timings or a baseline run we
  can observe.
- Participation in two reviews: baseline sign-off (week 2) and draft report
  review (week 9).
- Written consent for publication, or agreement on an anonymization method.

## The twelve-week path

| Week | Step | Output | Gate |
|---|---|---|---|
| 0 | Candidate and scope note: profile (P1/P2/P3), corpus, baseline, metrics, data handling, consent | Scope note | **Owner approval** before contact; partner + owner sign-off |
| 1 | Kickoff call; corpus delivered; licence/NDA confirmed | Corpus manifest | — |
| 2 | Baseline captured: workflow description, baseline worksheet, existing timings | Baseline worksheet | Baseline sign-off |
| 3 | Setup: engine installed, first sample checked and projected | Environment log | — |
| 4 | Authoring/rewrite of the selected scope; assertions added | Draft source + check output | — |
| 5 | Seeded-error set designed and run; validation catches recorded | Seeded-error log | — |
| 6 | Projections run: HTML, PDF, JSON-LD (and adapter targets when available, clearly marked template-only otherwise); loss report captured | Projection report + hashes | — |
| 7 | Repeat runs (5×) for build time and determinism; record hardware | Measurement log (CSV) | — |
| 8 | P3 only: retrieval benchmark (graph vs plain chunks) on the fixed question set | Retrieval log | — |
| 9 | Draft case study / anonymized results report; partner review; owner review | Draft | **Owner approval** of exact text |
| 10 | Revisions, consent record, reproducible artefact assembled | Final draft + artefacts | Owner approval |
| 11 | Publish (only if approved): proof page / docs page; retrospective | Link + retrospective | Owner approval |
| 12 | Feedback filed in repositories; roadmap input | Issue list | — |

## Baseline worksheet

Fill before the pilot; units and scope fixed with the partner.

| Field | Value |
|---|---|
| Partner profile (P1 / P2 / P3) | |
| Corpus / document(s) and size (words, nodes, pages) | |
| Licence / consent for use | |
| Current workflow and tools (version) | |
| Current authoring time (how measured) | |
| Current review cycles / QA approach | |
| Current validation method and error catches | |
| Current build/publish time and outputs | |
| Known pain points / failures | |
| Baseline numbers are (measured / partner-reported / estimated) | |
| Success metric agreed for the pilot | |

## Measurement log format

One CSV row per run, stored in the pilot artefact (never invented; raw values
kept even when they are not flattering):

```text
timestamp,step,target,run,seconds,peak_mem_mb,bytes,sha256,engine_version,commit,hardware,notes
2027-..-..,check,,1,0.00,0,0,sha256:...,0.0.19,<commit>,<cpu/ram>,seed=none
```

For seeded-error runs add `seeded_errors,caught,false_positives`; for the
retrieval benchmark use the P3 question-level format (question id, ground
truth, answer correct, citation correct, latency_ms, tokens).

The protocol is [../showcase/measurement-protocol.md](../showcase/measurement-protocol.md).

## Environment setup checklist

- Engine 0.0.19 binary (or a runtime binding at the same engine tag); record
  the version and commit.
- Specification series and `samples/` (docs repository).
- The compliance kit relevant to the partner (read the status boundaries
  before promising a projection that is template-only).
- `SELAGRAPH_REGISTRY` pointing at the `selagraph-models/registry` checkout
  for models used by name; kit models imported by path.
- A git-ignored output directory for projections and logs.
- Record the hardware (CPU, RAM, OS) once per pilot.

First smoke commands (expected to work on engine 0.0.19):

```sh
selagraph --version
selagraph check samples/rice.sel
selagraph project samples/rice.sel --target html > out/rice.html
selagraph test --conformance testsuite/
```

## Feedback loop

- A finding becomes an issue in the owning repository (`selagraph-rs`,
  `docs`, `testsuite`, `selagraph-models`, `selagraph.github.io`) with the
  reproduction and the expected/actual result.
- No third-party repository is contacted or filed against.
- The monthly partner check-in reviews open issues and the next milestone;
  the quarterly roadmap review takes the partner input.
- The pilot ends with a retrospective note: what worked, what blocked, what
  the roadmap should change.

## Consent and publication checklist

- [ ] Scope note signed by partner and owner (corpus, metrics, timeline).
- [ ] Written consent to publish — or the anonymization method agreed.
- [ ] Partner reviewed the draft case study / results report.
- [ ] Owner approved the exact public text and the proof-page wording.
- [ ] Every number traces to a measurement log row and run artefact.
- [ ] No partner logo, quote or name is used beyond what was approved.
- [ ] For anonymized results: no combination of details re-identifies the
      partner (size class, sector and geography checked with the partner).

## Reproducible demo checklist

- [ ] Engine version, commit and hardware recorded.
- [ ] Corpus (or a licensed slice) present; no private data.
- [ ] Commands listed exactly as run.
- [ ] Output hashes (sha256) recorded and identical across two runs.
- [ ] Loss report captured and every loss explained.
- [ ] A reader can re-run the check/projection and compare the hash.

## Owner approval gates (restated)

1. Before contacting any prospective partner.
2. Before sharing the scope note / onboarding kit with a partner.
3. Before publishing any draft case study or results report.
4. Before any external reference to the programme.

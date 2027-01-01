# Design-partner onboarding kit

**Status: proposal template.** Nothing here has been sent to a partner. Any
contact or shared document requires owner approval recorded in
[decisions/](decisions/README.md) and a scope note signed by the partner and
the owner. Companion to [design-partners.md](design-partners.md).

The full handout package — scope note, baseline worksheet, consent and
publication record, preflight checklist and the sample kit documents — is
[partner-kit/README.md](partner-kit/README.md). The internal readiness
evidence behind it (engine 0.0.21 checks, projections and conformance) is
[readiness-evidence.md](readiness-evidence.md). Track what is prepared vs
owner-approved vs executed in [status-tracker.md](status-tracker.md); no
partner has been identified or contacted.

## What the partner gets (proposal)

- A pilot scope: one real document or corpus, one baseline, one measured
  comparison, a twelve-week window, no fee. Measurement, not endorsement or
  procurement.
- The tooling: engine 0.0.21 (CLI and runtimes), the specification series,
  the sample corpus, the compliance kits, the conformance suite.
- The sample kit documents for the relevant profile — see
  [partner-kit/sample-kit-documents.md](partner-kit/sample-kit-documents.md)
  and [../compliance-kits/README.md](../compliance-kits/README.md) (the three
  kits: Machinery, Battery/DPP, CRA).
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
| 0 | Candidate and scope note: profile (P1/P2/P3), corpus, baseline, metrics, data handling, consent | [scope note](partner-kit/scope-note.md) | **Owner approval** before contact ([owner-approval-checklist.md](owner-approval-checklist.md)); partner + owner sign-off |
| 1 | Kickoff call; corpus delivered; licence/NDA confirmed | Corpus manifest | — |
| 2 | Baseline captured: workflow description, baseline worksheet, existing timings | [baseline worksheet](partner-kit/baseline-worksheet.md) | Baseline sign-off |
| 3 | Setup: engine installed, first sample checked and projected | Environment log | — |
| 4 | Authoring/rewrite of the selected scope; assertions added | Draft source + check output | — |
| 5 | Seeded-error set designed and run; validation catches recorded | Seeded-error log | — |
| 6 | Projections run: HTML, PDF, JSON-LD (and engine 0.0.21 adapter targets, marked with fidelity status); loss report captured | Projection report + hashes | — |
| 7 | Repeat runs (5×) for build time and determinism; record hardware | Measurement log (CSV) | — |
| 8 | P3 only: retrieval benchmark (graph vs plain chunks) on the fixed question set | Retrieval log | — |
| 9 | Draft case study / anonymized results report; partner review; owner review | Draft | **Owner approval** of exact text ([case-study-template.md](../showcase/case-study-template.md)) |
| 10 | Revisions, consent record, reproducible artefact assembled | Final draft + artefacts | Owner approval ([consent record](partner-kit/consent-and-publication.md)) |
| 11 | Publish (only if approved): proof page / docs page; retrospective | Link + retrospective | Owner approval |
| 12 | Feedback filed in repositories; roadmap input | Issue list | — |

## Baseline worksheet and measurement log

Use [partner-kit/baseline-worksheet.md](partner-kit/baseline-worksheet.md)
(fields, sign-off and fixed measurement setup) and
[partner-kit/measurement-log-template.csv](partner-kit/measurement-log-template.csv)
(one CSV row per run, stored in the pilot artefact; never invented; raw values
kept even when they are not flattering). For seeded-error runs record
`seeded_errors,caught,false_positives`; for the P3 retrieval benchmark use the
question-level format in
[../showcase/measurement-protocol.md](../showcase/measurement-protocol.md) §7.

The protocol is [../showcase/measurement-protocol.md](../showcase/measurement-protocol.md).

## Environment setup checklist

- Engine 0.0.21 binary (or a runtime binding at the same engine tag); record
  the version, binary sha256 and commit.
- Specification series and `samples/` (docs repository).
- The compliance kit relevant to the partner (read the status boundaries
  before promising a projection that is template-only).
- `SELAGRAPH_REGISTRY` pointing at the `selagraph-models/registry` checkout
  for models used by name; kit models imported by path.
- A git-ignored output directory for projections and logs.
- Record the hardware (CPU, RAM, OS) once per pilot.

First smoke commands (verified on engine 0.0.21 in the
[readiness evidence](readiness-evidence.md)):

```sh
selagraph --version
selagraph check compliance-kits/<kit>/example.sel
selagraph project compliance-kits/<kit>/example.sel --target html > out/example.html
selagraph test --conformance <testsuite checkout at the release commit>
```

On the released 527-case suite registry, `samples/rice.sel` currently reports
`SG-Model-001` for the `math` model (registry gap); the kit examples import
by path and need no registry.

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

Use the full record in
[partner-kit/consent-and-publication.md](partner-kit/consent-and-publication.md)
and the publication checklist in
[../showcase/case-study-template.md](../showcase/case-study-template.md).

- [ ] Scope note signed by partner and owner (corpus, metrics, timeline).
- [ ] Written consent to publish — or the anonymization method agreed.
- [ ] Partner reviewed the draft case study / results report.
- [ ] Owner approved the exact public text and the proof-page wording
      (decision record in [decisions/](decisions/README.md)).
- [ ] Every number traces to a measurement log row and run artefact.
- [ ] No partner logo, quote or name is used beyond what was approved.
- [ ] For anonymized results: no combination of details re-identifies the
      partner (size class, sector and geography checked with the partner).

## Reproducible demo checklist

The full checklist is in the report template
([../showcase/case-study-template.md](../showcase/case-study-template.md) §6);
the protocol is [../showcase/measurement-protocol.md](../showcase/measurement-protocol.md).

- [ ] Engine version, commit and hardware recorded.
- [ ] Corpus (or a licensed slice) present; no private data.
- [ ] Commands listed exactly as run.
- [ ] Output hashes (sha256) recorded and identical across two runs.
- [ ] Loss report captured and every loss explained.
- [ ] A reader can re-run the check/projection and compare the hash.

## Owner approval gates (restated)

The full checklist by action class is
[owner-approval-checklist.md](owner-approval-checklist.md); the decisions are
recorded in [decisions/](decisions/README.md).

1. Before contacting any prospective partner.
2. Before sharing the scope note / onboarding kit / sample kit documents with
   a partner.
3. Before collecting baseline or corpus data.
4. Before publishing any draft case study or results report.
5. Before any external reference to the programme (post, talk, briefing,
   liaison, registry submission).
